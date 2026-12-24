# API 6/7 媒体与流式服务组合示例

通过 `describe_device` 与目标设备的 `capabilities.json` 查询录音、ASR、相机、图片、文件模块的精确额度与完整 `lua_api` 签名。以下为完整源码，均带目标版本声明，可用于核对请求关联、尾片排空与资源退役。示例仅展示接口编排方式，实际功能需以目标设备的 `capabilities.json` 为准。

## 组合编排规则

涉及资源与流式组合时，遵循以下规则：

- 异步启动返回 ID 后等待结果或 `ready`；`fs` / `http` / `asr` 的 `write` 为整片受理或零受理，不能把 `true` 当作最终落盘或远端成功。实时录音遇到 `would_block` 时停止并取消本次目的会话，给出重试提示，不在 Lua 中累计整段音频。
- 手动结束先 `record.stop`，等 `stopped` 后再 `fs.close` / `http.finish` / `asr.finish`；VAD `final` 或 ASR `error` 后停止录音。ASR 终态待交付导致 `invalid_state` 时停止供数并保留 ASR 关联，不能取消掉排队的有效 `final`。
- 游戏、跟读等低延迟语音交互可在可预知的短准备窗口提前建立 ASR 连接（在 `asr.idle_timeout_ms` 预算内），结合就绪事件与玩法的语音输入窗口，合理安排开口提示及有效作答计时，并验收延迟、取消和跨轮次事件。
- 照片 Blob 一次只交给一个消费者，消费者终态后才执行下一步；先存文件/上传/识图再显示。显示来源照片一直被 `Image` 占用；先提交不含旧图的新帧，旧图退役后 `image.release`，再 `blob.release`。返回 `busy` 时保留引用，后续 `on_tick` 有界重试。
- 设备硬件解码器仅支持 **SOF0（基线）JPEG**，不支持 SOF2（渐进）JPEG；图片用于显示前须核验实际编码（SOF0 `FF C0`），网络图片、TF 文件、Blob 和文生图结果均须遵守。
- TF 物理能力与当前挂载分开。允许为未插卡设备编写使用 `fs` 的应用，但运行前检查 `fs.available()` 并明确提示，同时处理中途拔卡、卡满及 I/O 错误。硬件或 SDK 对象缺失时拒绝相关核心需求。
- 云端 AI 使用设备托管认证，Lua 侧不接触 token；不要向第三方 HTTP 或图片 URL 注入平台凭据。文生图返回临时 HTTPS JPEG URL 后应尽快交给 `image.load`。

## 录音与 ASR

先建立 ASR，收到 `ready` 后启动录音；再次单击正常停止，等 `stopped` 后 `asr.finish`。遇到拥塞取消并提示重试；ASR 终态排队导致 `invalid_state` 时停止供数并保留关联。每片数据不得超过目标单片额度；本例要求 ASR 单片额度至少容纳默认录音分片，较小额度时需按完整采样有界拆片。

```lua
-- @lua_api 6
local asr_id, record_id
local state, transcript = '单击开始识别', ''
local stop_after_start = false

local function draw()
    screen.begin(0x102030)
    screen.text('语音识别', 12, 12, 0xffffff)
    screen.text(state, 12, 48, 0xffffff)
    screen.text(transcript, 12, 88, 0x70e0b0, {width=app.window.width-24})
    screen.text('单击开始或停止', 12, app.window.height-28, 0xffffff)
    screen.present()
end
local function failed(message)
    if record_id then record.cancel(record_id); record_id = nil end
    if asr_id then asr.cancel(asr_id); asr_id = nil end
    state = message or '识别失败，请重试'
    draw()
end
function on_start() draw() end
function on_button_click()
    if not asr_id then
        transcript, state, stop_after_start = '', '正在连接', false
        asr_id = asr.open({interim_results=true, vad=false})
    elseif record_id then
        local ok, err = record.stop(record_id)
        if not ok then failed(err.message); return end
        state = '正在结束录音'
    else
        stop_after_start = true
        state = '等待结束'
    end
    draw()
end
function on_asr_event(id, event)
    if id ~= asr_id then return end
    if event.type == 'ready' then
        if stop_after_start then
            local ok, err = asr.finish(id)
            if not ok then failed(err.message); return end
        else record_id = record.start({chunk_ms=10}) end
    elseif event.type == 'partial' then transcript = event.text
    elseif event.type == 'final' then
        asr_id = nil
        if record_id then record.cancel(record_id); record_id = nil end
        transcript, state = event.text, '识别完成'
    elseif event.type == 'error' then failed(event.error.message); return end
    draw()
end
function on_record_event(id, event)
    if id ~= record_id then return end
    if event.state == 'recording' then state = '正在录音'
    elseif event.state == 'stopped' then
        record_id = nil
        if asr_id then
            local ok, err = asr.finish(asr_id)
            if not ok then failed(err.message); return end
        end
        state = '正在识别'
    elseif event.state == 'failed' then failed(event.error.message); return end
    draw()
end
function on_record_data(id, data, meta)
    if id ~= record_id or not asr_id then return end
    local ok, err = asr.write(asr_id, data)
    if not ok then
        if err.code == 'invalid_state' then
            -- ASR 终态已经排队；停止供数并保留关联，等待 final/error。
            record.cancel(record_id); record_id = nil
            state = '等待识别结果'; draw()
        else failed(err.message) end
    end
end
function on_tick() end
function on_exit()
    if record_id then record.cancel(record_id) end
    if asr_id then asr.cancel(asr_id) end
end
```

## 拍照、保存、识图与显示

顺序消费同一 Blob，避免显示资源长期占用照片导致保存/识图返回 `busy`。未插卡明确提示并继续允许的识图显示流程；若保存为核心功能，应等待插卡后重试。单击撤下图片，`Image` 释放后再释放 `Blob`，下一次单击才拍照。运行器退出时兜底清理。

```lua
-- @lua_api 6
local capture_id, photo_blob, save_id, vision_id, load_id, display_image
local retiring_image = false
local state, description = '单击拍照', ''
local function draw()
    screen.begin(0x102030)
    screen.text('拍照与识图', 10, 8, 0xffffff)
    screen.text(state, 10, 36, 0xffffff)
    if display_image and not retiring_image then
        screen.image(display_image, 10, 68, app.window.width-20, 90, {fit='fit'})
    end
    screen.text(description, 10, 168, 0x70e0b0, {width=app.window.width-20})
    screen.present()
end
local function release_photo()
    if photo_blob then
        local ok = blob.release(photo_blob)
        if ok then photo_blob = nil end
    end
end
local function prepare_image()
    state = '正在加载照片'
    load_id = image.load(photo_blob)
    draw()
end
function on_start() draw() end
function on_button_click()
    if capture_id or save_id or vision_id or load_id or retiring_image then return end
    if display_image then
        retiring_image = true
        state = '正在释放照片'; draw()
        return
    end
    if photo_blob then release_photo(); if photo_blob then return end end
    capture_id = camera.capture({mode='manual'})
    description, state = '', '请确认拍照'; draw()
end
function on_camera_result(id, result)
    if id ~= capture_id then return end
    capture_id = nil
    if result.error then state = result.error.message; draw(); return end
    photo_blob = result.blob
    if fs.available() then
        state = '正在保存照片'
        save_id = fs.write_file('photo.jpg', photo_blob)
    else
        state = '未插 TF 卡，不保存'
        vision_id = vision.describe(photo_blob)
    end
    draw()
end
function on_fs_result(id, result)
    if id ~= save_id then return end
    save_id = nil
    if result.error then state = '保存失败，继续识图' else state = '照片已保存' end
    vision_id = vision.describe(photo_blob)
    draw()
end
function on_vision_result(id, result)
    if id ~= vision_id then return end
    vision_id = nil
    description = result.error and '识图失败，可重试' or result.text
    prepare_image()
end
function on_image_result(id, result)
    if id ~= load_id then return end
    load_id = nil
    if result.error then state = result.error.message; release_photo()
    else display_image = result.image; state = '单击释放后可再拍' end
    draw()
end
function on_tick()
    if retiring_image and display_image then
        local ok, err = image.release(display_image)
        if ok then
            display_image, retiring_image = nil, false
            release_photo(); state = '单击拍照'; description = ''; draw()
        elseif err.code ~= 'busy' then
            state = err.message; draw()
        end
    end
end
function on_exit()
    if capture_id then camera.cancel(capture_id) end
    if load_id then image.cancel(load_id) end
    if vision_id then vision.cancel(vision_id) end
    -- 普通 fs 请求由运行器退出收尾；画面和资源也由运行器兜底回收。
end
```

## 文生图与显示

文生图只产生 URL；`image.load` 成功产生 `Image` 后才能绘制。示例不写死云服务 endpoint，认证由设备处理。卸下旧图后在 `on_tick` 重试 `image.release`，不能在 `busy` 时丢弃资源 ID。

```lua
-- @lua_api 6
local generation_id, load_id, display_image
local retiring = false
local state = '单击生成图片'
local function draw()
    screen.begin(0x102030)
    screen.text('文生图', 10, 8, 0xffffff)
    screen.text(state, 10, 36, 0xffffff)
    if display_image and not retiring then
        screen.image(display_image, 10, 68, app.window.width-20, app.window.height-80, {fit='crop'})
    end
    screen.present()
end
function on_start() draw() end
function on_button_click()
    if generation_id or load_id or retiring then return end
    if display_image then retiring = true; state = '正在释放图片'; draw(); return end
    generation_id = imagegen.generate('月光下的小猫，简洁插画')
    state = '正在生成图片'; draw()
end
function on_imagegen_result(id, result)
    if id ~= generation_id then return end
    generation_id = nil
    if result.error then state = result.error.message
    else load_id = image.load(result.url); state = '正在加载图片' end
    draw()
end
function on_image_result(id, result)
    if id ~= load_id then return end
    load_id = nil
    if result.error then state = result.error.message
    else display_image = result.image; state = '单击释放后可重试' end
    draw()
end
function on_tick()
    if retiring then
        local ok, err = image.release(display_image)
        if ok then display_image, retiring = nil, false; state = '单击生成图片'; draw()
        elseif err.code ~= 'busy' then state = err.message; draw() end
    end
end
function on_exit()
    if generation_id then imagegen.cancel(generation_id) end
    if load_id then image.cancel(load_id) end
end
```

开发具体应用时仅保留需求相关模块，核对真实服务、能力输入和错误提示；模拟器中的固定响应仅用于可重复测试，不能作为正式业务数据。
