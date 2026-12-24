# LingClaw SDK

为你的 LingClaw 设备打造专属小应用：桌面时钟、番茄钟、小游戏、天气与信息看板，或任何适合你日常使用的小工具。

你可以让 **AI 编程助手**（Codex、Claude Code、Cursor、WorkBuddy 等）帮你编写并在电脑上现场演示，也可以自己用 Lua 动手写，在桌面模拟器里亲手点按体验，满意后再发到设备。

## 1. 下载桌面模拟器

前往 [Releases](https://github.com/LISTENAI/LingClaw-SDK/releases) 下载对应系统的压缩包，解压即可使用：

| 系统 | 架构 | 文件名后缀 |
| --- | --- | --- |
| macOS | Apple Silicon | `macos-arm64.zip` |
| Windows | x64 | `windows-x64.zip` |
| Windows | ARM64 | `windows-arm64.zip` |
| Linux | x64 | `linux-x64.tar.gz` |
| Linux | ARM64 | `linux-arm64.tar.gz` |

解压后运行 `LingClaw Simulator.app`（macOS）、`lingclaw-sdk.exe`（Windows）或 `./lingclaw-sdk`（Linux）。压缩包内已附带示例应用与完整 API 文档，开箱即用。

Linux（Ubuntu 24.04 及兼容发行版）需图形桌面会话、Vulkan 驱动及以下运行依赖：

```sh
sudo apt-get install libfontconfig1 libxkbcommon0 libxkbcommon-x11-0 \
  libwayland-client0 libvulkan1 libxcb1 libxcb-shape0 libxcb-xfixes0 \
  libasound2t64 libudev1 libssl3t64
```

## 2. 配合 AI 助手开发（推荐）

只需两步配置，就能让 AI 帮你在本地编写小应用、自动弹出桌面模拟器演示操作，并随时按你的意见修改：

**① 安装开发指南（Skill）**

```sh
npx skills add LISTENAI/LingClaw-SDK
```

**② 把本地模拟器接入你的 AI 助手（MCP）**

以 Claude Code / Cursor / WorkBuddy 为例（将 `command` 替换为解压后的程序路径；macOS 应用包内路径为 `LingClaw Simulator.app/Contents/MacOS/lingclaw-sdk`）：

```json
{
  "mcpServers": {
    "lingclaw-sdk": {
      "command": "lingclaw-sdk",
      "args": ["mcp"]
    }
  }
}
```

Codex（`~/.codex/config.toml`）：

```toml
[mcp_servers.lingclaw-sdk]
command = "lingclaw-sdk"
args = ["mcp"]
```

配置完成后，直接对 AI 说你想做什么（例如“帮我在本地做一个 25 分钟番茄钟，并在模拟器里演示给我看”）。如果同时在小聆 AI App 中接入了设备 MCP，AI 还可以自动读取你的设备能力，并在你确认满意后直接把应用发到设备上。

## 3. 自己动手编写与调试

如果你习惯直接写 Lua：

1. 在模拟器中点击 **打开**，选择压缩包自带的 `examples/counter.lua`，点击按钮或按空格键体验交互；
2. 用 VS Code 等编辑器修改脚本，保存后模拟器会自动重载；
3. 需要匹配不同设备时，可在模拟器右下角 **切换设备** 中选择预设、复制修改或导入 `capabilities.json`；需要排查日志、触控热区或网络请求时，点击右下角 **调试** 展开面板。

下面是一个最简单的计数器示例：

```lua
local count = 0

local function draw()
    screen.begin(0x152230)
    screen.text("Count: " .. count, 16, 16, 0xFFFFFF)
    screen.present()
end

function on_start() draw() end
function on_tick(dt_ms) end
function on_button_click(button_id)
    if button_id == "function" then
        count = count + 1
        draw()
    end
end
```

## 4. 发到设备上运行

- **通过设备 MCP**：在 AI 助手中确认预览效果后，直接让 AI 发送到你的设备。
- **通过 USB（ADB 调试）**：安装 [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) 并连接设备后运行：

```sh
adb push counter.lua /miniapp/counter.lua
```

上传后设备会立即运行新应用。想基于设备上正在运行的应用继续修改，也可以先拉取脚本到本地调试（Mini 固件 3.0.2 及以上支持）：

```sh
adb pull /miniapp/miniapp.lua ./device-app.lua
```

## 反馈

使用中遇到问题欢迎提交 [Issues](https://github.com/LISTENAI/LingClaw-SDK/issues)，附上复现脚本、系统版本和操作步骤即可。
