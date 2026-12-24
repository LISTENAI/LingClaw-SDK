# 模拟器场景与实时预览参考

通过本地 stdio MCP（`lingclaw-sdk mcp`）调用 7 个工具完成设备能力查询、测字、冒烟检查、离线场景回放与桌面 GUI 实时预览联动；完整参数结构以各工具的 `inputSchema` 为准。

## 快速冒烟检查（`check_app`）

适合在编写完初稿或大幅重构后立即执行，只需传入 `source_path`（或内联 `source`）和 `capabilities_path`（或 `capabilities`）：

- 自动校验 UTF-8 编码、源码体积上限、Lua 5.4 语法与 API 版本能力兼容性；
- 运行 `on_start()` 与前 3 帧 `on_tick(20)`，核对有屏应用是否成功提交首帧 `screen.present()`；
- 返回 `ok`、`api_version`、`source_bytes`、`frame_count`、`lua_heap_used`/`lua_heap_max`、`shapes_used`/`shapes_limit`、`texts_used`/`texts_limit`、`touch_regions`、`error` 与 `logs`。

## 离线场景回放（`run_scenario`）

`run_scenario` 在确定性离线环境中执行单个场景，支持通过 `scenario_path` 引用磁盘 JSON 或通过 `scenario` 传内联对象，并可直接返回终帧 PNG 截图（`include_image` 默认 `true`，也可指定 `out_png_path` 落盘）。

### 场景 JSON 格式

```json
{
  "events": [
    { "type": "tick", "ms": 200 },
    { "type": "click", "button_id": "function" },
    { "type": "encoder", "encoder_id": "dial", "delta": 2 },
    { "type": "touch", "event": { "type": "tap", "x": 120, "y": 140 } },
    { "type": "freeze" },
    { "type": "tick", "ms": 100 },
    { "type": "resume" },
    { "type": "tick", "ms": 200 }
  ],
  "http": [
    {
      "match": { "method": "GET", "url": "https://api.example.com/status" },
      "result": { "status": 200, "body": "{\"ok\":true}" }
    }
  ],
  "tts": [
    {
      "match": {},
      "result": { "status": "completed" }
    }
  ],
  "audio": [
    {
      "match": {},
      "result": { "status": "completed" }
    }
  ]
}
```

### 支持的事件与约束

| `events[].type` | 字段说明 |
| --- | --- |
| `tick` | `ms`（单步上限 10,000 ms，按 20 ms 步长推进；整个场景累计上限 **30,000 ms**） |
| `sleep` | `ms`（上限 86,400,000 ms；直接推进虚拟系统时钟而不执行逐帧 `on_tick`，适合验证长倒计时或周期刷新） |
| `clock` | `unix_seconds`（正整数或 `null` 表示未校时）、`utc_offset`（可选秒偏移） |
| `click` / `keydown` / `keyup` | `button_id`（需为目标设备声明的按键 ID） |
| `encoder` | `encoder_id`、`delta`（正负整数步进） |
| `touch` | `event` 对象包含 `type`（`tap`/`down`/`move`/`up`/`cancel`）、`x`、`y`（也可平铺 `action`/`x`/`y`） |
| `freeze` / `resume` | 模拟宿主冻结（中断异步请求、暂停常规输入）与恢复前台 |

- **离线 Mock Fixture**：可选的 `http` / `tts` / `audio` 数组按顺序消费；`match` 采用字段子集相等匹配（`{}` 匹配任意请求），返回字段置于 `result` 中。
- **返回诊断**：检查 `ok == true` 且 `fault == null`，关注 `lua_heap_used`、`shapes_used`、`texts_used` 是否接近上限，结合 `touch_regions`、`leds`、`logs` 与终帧 PNG 排查视觉或状态问题。
- **资源故障排查**：区分 Lua 堆 OOM（`not enough memory`）、原生资源（`no_memory`）、HTTP `response_too_large` 和 JSON `too_large`，严禁通过放宽 `capabilities.json` 额度绕过问题。

## 桌面 GUI 实时联动（`preview_load` + `preview_interact` + `preview_snapshot`）

离线场景回放适合快速复现核心路径，真机手感、视觉观感与真实联网表现仍需人眼与亲手交互确认：

1. **热加载与主动弹出（`preview_load`）**：
   - 传入 `source_path` 与可选 `capabilities_path`，将应用热加载到桌面模拟器窗口；若桌面窗口尚未打开，MCP 会自动在独立进程组中拉起窗口（断开 MCP 连接也不会关闭窗口）。
   - `focus` 默认 `false`（窗口已打开时不打断用户在编辑器/终端输入）；准备好交棒给用户亲手体验时可设 `focus: true` 置前窗口。
   - `network_mode` 默认 `"real"`（使用本机真实网络调试真实接口）；需要离线复现超时、异常码或固定响应时，可设为 `"mock"` 并传入 `mock_scenario_path`（**须先将该 JSON 文件写入磁盘后再调用 `preview_load`**）。
   - MCP 跑过的真实设备 `capabilities.json` 会自动按设备指纹去重留档到模拟器设备列表中，用户后续手动打开模拟器也能直接切换体验。
2. **实时可视化操作演示（`preview_interact`）**：
   - 传入 `events`（`click`/`keydown`/`keyup`/`encoder`/`touch`/`wait`/`freeze`/`resume`）与可选 `step_delay_ms`（默认 240 ms），在桌面窗口中按真实节奏逐步演示交互（带触摸光圈与控件高亮），执行结束后返回最新画面 PNG、状态与日志。
   - **时间事件区分**：`preview_interact` 的 `wait`（兼容别名 `tick`）按真实墙钟时间等待 `ms`（单步上限 10,000 ms，单次调用总时长上限 30,000 ms）；确定性离线快进或长倒计时验证请用 `run_scenario` 的 `tick` / `sleep`。
   - **验证节奏**：先用 **2–4 个 `run_scenario`** 覆盖首屏、核心交互与边界状态，通过后再用 1 次 `preview_load` + 最多 1–2 次简短 `preview_interact` 演示并交棒给用户，避免无限轮次微调空转。
3. **现场抓取诊断（`preview_snapshot`）**：
   - 当开发者反馈界面错位、热区点不中或运行异常时，调用 `preview_snapshot` 抓取当前桌面窗口的 PNG 画面（默认内联返回，也可传 `save_png_path` 保存）、活跃 `touch_regions`、待处理 TTS、内存/图元占用、异常信息与近期控制台日志。
   - 定位修复源码后，先用 `run_scenario` 复测，再调用 `preview_load` 刷新桌面窗口。

## 配合云端 MCP 提交验收计划（`dev_submit_app`）

当同时接入设备级云端 MCP 时，提交 `dev_submit_app` 除最终 `miniapp.lua` 外，还需按云端工具的 `inputSchema` 附带一份验收 `plan` JSON（用于云端基础可用性校验：源码与能力合规、无运行时/OOM/超时故障、有屏首帧非空白、显式断言通过）：

- 用例覆盖正常启动首屏与核心交互路径（含 1-based 循环回绕一整圈）；
- 联网应用为云端离线可用性检查提供对应的 `http` Mock Fixture；
- 严禁在源码中为测试写死随机序列或绕过正式业务与清理逻辑。

## 验证边界

- 离线场景回放与桌面预览均不能完全等同真机：上传真机后仍应核对物理按键/旋钮手感、触控边界、真实网络 TLS 证书、音频响度与实际硬件算力。
