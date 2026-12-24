# 路径 B：本地自行开发与编码参考

仅当用户明确要求**本地 Agent 开发/修改**、当前工作区已有对应 `miniapp.lua` 且为修改诉求，或进行纯本地离线调试时使用本指南。**全程严禁调用 `cloud_dev_submit`。**

---

## 1. 本地模拟器 MCP 工具（`lingclaw-sdk mcp`，7 个工具）

若环境中尚未配置本地 `lingclaw-sdk` MCP，先提示用户安装 [LingClaw SDK](https://github.com/LISTENAI/LingClaw-SDK/releases) 并配置 `lingclaw-sdk mcp`，或询问是否改走路径 A（云端平台开发）。完整参数以各工具 `inputSchema` 为准：

- **设备查询与测字**：
  - `describe_device`：解析 Schema v2 `capabilities.json`（兼容直接传入 `device_get_capabilities` 返回的包装对象或其中的 `capabilities` 对象），返回屏幕、字号白名单、输入外设、资源额度以及按目标版本裁剪后的 **完整 Lua API 签名与回调清单（`lua_api`）**；
  - `measure_text`：按内置字体与目标字号批量测量 UI 文案像素宽高、自动换行行数与缺失字形；
- **冒烟与离线场景验证**：
  - `check_app`：快速校验 UTF-8、源码体积、Lua 5.4 语法、API 能力兼容性、`on_start`、前几帧 `on_tick` 与首帧 `screen.present`，返回内存/图元占用与日志；
  - `run_scenario`：离线执行单个交互场景（`tick`/`sleep`/`clock`/`click`/`keydown`/`keyup`/`encoder`/`touch`/`freeze`/`resume` 及可选 `http`/`tts`/`audio` Mock Fixture），返回状态、资源占用、活跃 `touch_regions`、日志及终帧 PNG；
- **桌面 GUI 实时联动**：
  - `preview_load`：热加载 `miniapp.lua`（与可选 `capabilities.json`）到桌面模拟器窗口（窗口未打开时自动弹出；交棒给用户亲手试玩时传 `focus: true`；支持 `real` 真实网络或 `mock` 离线模式）；
  - `preview_interact`：在桌面窗口中按真实节奏逐步演示交互（带可见触摸光圈与控件高亮），返回最新画面 PNG 与状态；
  - `preview_snapshot`：抓取桌面窗口当前画面 PNG、活跃 `touch_regions`、待处理 TTS、内存/图元占用与控制台日志。

---

## 2. 本地开发闭环

1. **准备真实 `capabilities.json` 与源码**：
   - **能力文件**：已接入云端 MCP 时调 `device_get_capabilities`，将其中的 `capabilities` 对象**原样保存**为当前工作区的 `./capabilities.json`（不要手写删减字段，更不要跨目录去翻宿主机缓存）。纯本地离线调试仅使用当前工作区已有或用户显式提供/从模拟器导出的 `capabilities.json`。
   - **获取 API 契约与过门禁**：调用 `describe_device` 获取裁剪后的 `lua_api` 清单，并对照 [能力门禁](capability-gate.md) 与 [UI 布局原则](ui-layout.md)。**无需也不得搜寻宿主机其他目录或阅读本地 SDK 源码**。
   - **拉取/准备源码（默认脱离 Git 仓库）**：
     - 新建：直接在当前工作区创建 `./miniapp.lua`；
     - 修改已有应用（**即使当前目录已有 `./miniapp.lua` 且此前推送过**）：开始编辑前**必须先调 `device_list_apps` / `device_get_app` 核对目标应用的 `app_id`、最新 `base_version` 与远端最新源码**，防止用户交替在云端与本地修改导致本地源码落后：
       - 若本地尚无源码，或远端版本更新且本地无未提交改动：先拉取远端最新源码写入 `./miniapp.lua` 并记录最新 `base_version`，再开始修改；
       - 若本地同时存在未提交改动且与远端最新版本内容不一致：先说明差异并向用户确认基线或合并方式，严禁静默覆盖未提交改动，也严禁用旧源码覆盖云端新版本；
       - 若使用 Git 仓库，修改前同样先从远端拉取最新提交（纯 ADB 调试可用 `adb pull /miniapp/miniapp.lua ./miniapp.lua`）；
     - **仅当用户明确要求使用 Git 仓库**（拉取/推送/开发仓库）时，先调 `app_get_repository` 查看状态，再调 `app_authorize_git` 授权（仅提交本应用专属或复用的 Ed25519 `.pub` 公钥，**严禁读取或发送私钥**；使用 `git_url` 仅快进写 `dev` 分支，Git push 仅作版本基线，不会自动发布或安装）。
2. **编写/修改 `miniapp.lua` 与冒烟检查**：
   - API 6/7 应用须在源码第 1 行写 `-- @lua_api 6` 或 `-- @lua_api 7`（宿主 ≥ 6 时省略会回退到 API 5）。
   - 联网应用先核实真实接口的响应结构与编码；拿不准长文案、多字号或圆屏排布时，用 `measure_text` 批量测量候选文案并排查缺失字形。
   - 写完或改完后立即调用 `check_app` 排查语法、体积上限、越权调用与首屏渲染问题。
3. **离线场景验证（`run_scenario`，注意收敛）**：
   - 聚焦 **2–4 个关键场景**（首屏、核心交互或本次修改点验证、边界/结束态、必要时的联网/TTS Mock 与冻结恢复），核对 `ok == true`、无 `fault`、内存与图元预算留有余量，并查看终帧 PNG 与 `touch_regions`（单次累计 `tick` 上限 30,000 ms）。
   - **收敛止损**：核心功能与画面达标后立即转入桌面预览，不要为了细微装饰反复空转十几轮。
4. **桌面 GUI 实时演示与交棒体验（`preview_load` + `preview_interact` + `preview_snapshot`）**：
   - 调用 `preview_load`（交棒试玩时传 `focus: true`）弹出或刷新与设备尺寸比例一致的桌面窗口；若使用 `network_mode: "mock"` 并传 `mock_scenario_path`，须先将 JSON 文件落盘再调用。
   - 需要现场展示核心交互或修改效果时，调用 1 次简短 `preview_interact` 按可见节奏演示，随后停在可玩界面，按两步引导用户：
     1. **先询问并引导本地模拟器体验**：说明桌面模拟器窗口已就绪，列出 2–3 个可直接上手点击/操作的验证步骤（重点验证刚改好的效果）；若手感或画面想微调，直接反馈继续改；
     2. **体验满意后再询问是否推送到设备**：待用户确认后，再执行 `dev_submit_app` 与 `device_push_app` 安装到真机体验。
   - 若用户指出界面或交互问题，用 `preview_snapshot` 抓当前画面、活跃 `touch_regions` 与日志，定位修复后复跑对应 `run_scenario` 并 `preview_load` 刷新。

---

## 3. 编码、布局与验证核心方法论

- **时间与调度**：动画/游戏物理推进用 `on_tick(dt_ms)` 的 `dt_ms`；现实时间时钟、倒计时与周期刷新必须用 `clock.now()` 建立绝对截止时间（`end_at = clock.now() + sec`），**严禁与 `dt_ms` 混算**。必须处理 `clock.now() == nil`（未校时）显示等待态；暂停时保存剩余秒数。周期联网刷新记录最近一次已受理请求的 `clock.now()`，成功响应不覆盖请求时间，失败不永久停止后续调度。
- **启动预算与延迟加载（防真机启动超时）**：**Lua 执行顶层 chunk 时会实际构造源码中所有嵌套静态表字面量**。模块顶层与 `on_start()` 只初始化首屏必需的最小数据；图鉴、词库、曲谱、关卡表等大静态数据**严禁平铺在顶层或一股脑塞进 `on_start()` / 首帧 `on_tick()`**，必须包入按需加载函数懒创建并缓存复用，控制首帧 Lua 堆与耗时。有屏应用先提交最小首帧再发起异步请求。
- **数据与异步健壮性**：
  - `json.decode` 解析出的数字在 Lua 5.4 中均为浮点型（如 `2.0`），用于 `screen.*` 坐标、数组下标或 `string.format` 精度前须 `math.floor()` 取整；判断解码失败须用 `val == nil` 而非 `not val`。
  - `screen.*` 的 `opacity` 须为 `[0, 255]` 整数，坐标与尺寸须落在画布边界 `[0, W] × [0, H]` 内（越界会直接报错）。
  - 严禁在顶层 chunk、`on_start()`、首帧 `on_tick()` 或 `on_exit()` 中调用 `tts.speak()`。
  - `screen.set_fullscreen(enabled)`、`app.capture_button(id)` 与 `app.capture_encoder(id)` 只能在 `on_start()` 且首次 `screen.present()` 前调用。
  - 异步请求均须保存当前活跃 ID 防过期响应串台；API 6 多模块组合按需查阅 [组合示例](service-examples.md)。
- **视觉与交互**：核心内容占据主视觉区，不为了塞内容擅自 `set_fullscreen(true)`；所有 `screen.*` 坐标均为画布相对坐标，不手动加减状态栏偏移；API 7 `font_size` 必须命中 `font_sizes_px` 白名单；按钮优先用 `interaction.region`（换页及时清理并 `present`），轨迹用 `on_touch`；使用 dirty flag 合并高频重绘，静态/暂停/结束页停止 `present`。
- **1-based 循环回绕必须测满一整圈**：Lua 数组下标从 `1` 开始，方向转向、分页/分类切换必须用 `(i % N) + 1`（而非 `(i + 1) % N`）；场景必须完整测满一整圈回绕回起点，防止下标归 `0` 崩溃。严禁在源码中为测试写死随机序列或绕过正式清理逻辑。

---

## 4. 确认后提交与推送到设备

经用户在桌面模拟器亲手体验并确认后，再执行提交与推送：

- **已接入设备级云端 MCP**：
  1. 调用 `dev_submit_app` 提交最终版本（新建传 `name` 与 `source`；更新已有应用传 `app_id`、`base_version` 与 `source`，或使用 Git 时传 `dev` 分支的完整 `git_commit`；源码模式可按工具 `inputSchema` 附带 `readme` 与基础验收 `plan`，详见 [模拟器与验收计划参考](simulator.md)）。
  2. 若云端校验返回失败，**原样展示失败原因且绝不推送**，修复本地代码并复测后再提交。
  3. 提交通过且用户确认安装时，再调用 `device_push_app` 推送到设备，按主文档第 5 节如实汇报设备在线/离线状态，并给出真机上的打开方式、试玩重点与退出方式，完成「先模拟器、后真机」的完整体验闭环。
- **纯本地 ADB 调试**：提供 `adb push ./miniapp.lua /miniapp/<id>.lua` 命令与简明操作及退出说明（API ≥ 4 可通过语音说「退出当前小应用」退出，API 2/3 无此语音退出）。
