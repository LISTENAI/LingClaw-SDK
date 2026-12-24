---
name: lingclaw-dev
description: 开发与迭代 LingClaw 设备小应用（API 2–7）：默认通过云端 MCP（cloud_dev_submit / cloud_dev_status）平台开发；仅在用户明确要求本地开发或修改本地源码时配合 lingclaw-sdk mcp 与 dev_submit_app 自行开发。
---

# LingClaw 小应用开发指南

设备能力严格以目标设备的真实 `capabilities.json` 为准，严禁凭型号猜测、跨目录翻找宿主机文件，或让用户口述硬件规格。

## 1. 先过门禁，再选路径

- **云端 MCP 未连上先停下**：用户为设备新建或修改小应用且未明确说纯本地离线调试时，若云端 MCP（`device_get_capabilities` / `cloud_dev_submit`）未配置、未登录或启动失败，**必须停下提示用户先登录连接**，**严禁静默切本地写代码**。
- **拿不到设备能力时直接停下，严禁反问硬件参数**：当 `device_get_capabilities` 失败或未返回有效 `capabilities`（如设备不在线、暂未上报能力或固件暂不支持能力查询）时，**绝对不要让用户选择“触屏还是按键”或口述屏幕尺寸/外设信息**（用户无法穷举完整设备契约）。应直接说明原因并给出下一步：设备不在线则请先开机联网上线后重试；设备/固件暂不支持则提示核对固件或绑定的设备。
- **严禁跨目录翻找**：严禁搜索 `~`、`~/Library`、`~/Documents`、`~/Downloads`、其他工作区或本机 SDK 源码。

**路由决策（按顺序命中第一条）：**
1. **路径 B（本地自行开发）**：仅当 ① 用户明确说**用本地 Agent / 自己写代码 / 本地修改**，或 ② 当前目录已有对应 `miniapp.lua` 且为修改诉求，或 ③ 纯本地离线调试。→ **不调 `cloud_dev_submit`**，先读 [本地开发参考](references/local-dev.md) 再执行。
2. **路径 A（云端平台开发，默认）**：其余所有情况（含新建应用、空目录改设备应用）。→ **不要写本地 `miniapp.lua`，不要调 `lingclaw-sdk` 工具**，直接按第 3 节执行。

## 2. 需求梳理（拿到能力后再问 1 轮）

先调 `device_get_capabilities` 拿到真实设备能力（修改时先调 `device_list_apps` 确定目标）。**只有在已拿到真实 `capabilities` 后**，再明确 **新建/修改、做什么、怎么用**：
- **复杂/开放需求先问 1 轮**：如小游戏、互动故事、多页应用等，即使宿主处于默认执行模式，也先用 **1 轮极简提问**给出 2–3 个选项（标明默认推荐）确认核心玩法与该设备真实支持的交互偏好，再提交任务或编码。
- **简单应用直接推进**：需求已明确全部核心细节，或一句话说清的简单工具（计时器、时钟、计数器）直接继续。

## 3. 路径 A：云端平台开发（默认）

**全程只用云端 MCP，严禁自己写 Lua、把云端产物拉回本地复验，或调用 `lingclaw-sdk` 工具：**

1. **查能力与门禁**：调 `device_get_capabilities`（失败则按第 1 节停下，不追问硬件参数）；修改已有应用（含此前经本地 `dev_submit_app` 提交的私有版本）时，先调 `device_list_apps` / `device_get_app` 核对目标 `app_id` 与最新 `base_version`；完成第 2 节 1 轮确认并过 [能力门禁](references/capability-gate.md)。
2. **提交委托（`cloud_dev_submit`）**：新建传 `prompt` 与可选 `app_name`；修改已有应用（含本地转云端继续迭代）**必须传入原 `app_id`、最新 `base_version` 与修改要求**，严禁省略 `app_id` 导致新建同名应用（无需读源码）。拿到 `task_id` 和 `app_id` 后告知用户已提交平台开发。
3. **查进度与结果（`cloud_dev_status`）**：轮询 `cloud_dev_status`（单次最长等 25 秒），同步排队/生成/仿真状态；失败时原样转述报错并协商调整。返回 `succeeded` 即代表云端已完成构建与仿真验证（归档 `pending` 时用 `device_get_app` 复查）。**云端并非每次都会返回预览截图，未返回属正常情况，不影响验证结果——有图就附带展示，无图直接略过；严禁因此把代码拉回本地、调本地 `lingclaw-sdk` 补截图或复验、弹出本地模拟器窗口，也不要向用户强调 `SIMULATOR_UNAVAILABLE` 等内部字段。**
4. **询问是否推送到设备（`device_push_app`）**：`cloud_dev_submit` **不自动安装**。直接展示应用玩法与操作说明（有云端预览图时一并展示），并明确询问用户「是否推送到设备安装体验」（想调整也可直接提）；**等用户确认后**再调 `device_push_app`。

## 4. 路径 B：本地自行开发

命中路径 B 时先读 [本地开发参考](references/local-dev.md)（含同步远端最新源码、`lingclaw-sdk` 7 工具、编码规范、`dev_submit_app` 与按需 Git 授权 `app_get_repository` / `app_authorize_git`），**不调 `cloud_dev_submit`**。**即使当前目录已有 `miniapp.lua`，只要关联了云端应用，每次本地修改前都必须先核对并拉取远端最新源码与 `base_version`**，避免云端与本地交替修改时覆盖云端改动。

## 5. 开发后引导与推送反馈

不要假设用户熟悉开发与发布流程，按所属路径给出清晰下一步：

- **路径 A（云端制作）**：云端完成后直接展示玩法与操作说明（有预览图一并展示，无图无需提及），**询问是否推送到设备**；确认后再调用 `device_push_app`。
- **路径 B（本地制作）**：本地改完并自测通过后，**先询问并引导用户在本地桌面模拟器体验**（列出 2–3 步可直接上手验证的操作；想调整则继续改并刷新模拟器），待用户确认满意后再**询问是否提交并推送到设备**（`dev_submit_app` + `device_push_app`）。
- **推送后如实汇报设备状态**，并给出真机上的简明入口与退出方式：
  - **设备在线**：告知已安装/更新成功（或如实汇报设备报错），说明在设备上怎么打开、试玩重点和怎么退出；
  - **设备离线**：告知「新版本已进入设备应用列表，设备上线后会自动拉取」，**严禁说已推送成功**。

## 按需参考

- [本地开发参考](references/local-dev.md)（路径 B 必读）
- [能力门禁](references/capability-gate.md) | [UI 布局原则](references/ui-layout.md) | [模拟器与验收计划](references/simulator.md) | [API 6/7 组合示例](references/service-examples.md)
