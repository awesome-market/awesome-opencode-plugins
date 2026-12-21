# @andao007/opencode-composer-directory

OpenCode Desktop 的工作目录显示插件：在输入框区域显示当前会话的工作目录（`📁 C:\Users\you\project`），支持**输入框上方**和**工具栏同行**两种显示位置，可在设置中随时切换。

- **包名**：`@andao007/opencode-composer-directory`
- **仓库**：[github.com/andao/opencode-composer-directory](https://github.com/andao/opencode-composer-directory)
- **插件 id**：`composer-directory`
- **支持版本**：**OpenCode Desktop ≥ 2.6.6**（Rune 架构，依赖 contract 1.22 的 `composer.before` / `composer.toolbar` 槽位）。2.6.3 及更早版本、旧 Electron 桌面端、TUI、Web 均不支持。
- **平台**：Windows / macOS / Linux 桌面端通用（与 OpenCode Desktop 一致）
- **许可**：MIT

## 功能

| 显示位置 | 效果 |
|---|---|
| **输入框上方**（默认） | 输入框正上方独立一行：📁 + 完整工作目录，弱色等宽字体，左对齐输入框；路径过长自动省略，鼠标悬停显示完整路径 |
| **工具栏同行** | 与模型选择器同一行的工具栏内：📁 + 截断路径（最大宽度约 240px，超出省略号，悬停显示完整路径）；窗口宽度小于 640px 时只显示 📁 图标，悬停看完整路径 |

两种模式的行为一致：

- 数据来自当前输入框所属会话（或新会话草稿）的工作目录；切换会话、执行 `/cd <目录>`、切换工作区、打开新会话草稿时自动同步。
- 没有工作目录的界面（如主页）不显示、不占位。
- 纯展示、只读：不读写文件、不联网、不修改任何会话状态，也不申请任何特权 `capabilities`。
- 路径按从左到右（LTR）方向渲染，RTL 界面语言下顺序也不会乱。

| 输入框上方 | 工具栏同行 |
|---|---|
| ![输入框上方](docs/screenshots/above.png) | ![工具栏同行](docs/screenshots/toolbar.png) |

## 安装

> 前提：已安装 **OpenCode Desktop ≥ 2.6.6**。桌面端只读取**全局** `opencode.json(c)`（如 `~/.config/opencode/opencode.jsonc`）中 `plugins` 里的 GUI 插件，项目级配置不生效。

### 方式一：通过 CLI 安装（推荐）

```sh
opencode plugin add @andao007/opencode-composer-directory
```

该命令会从 npm 安装插件并写入全局 `opencode.json(c)` 的 `plugins`。安装后**完全退出并重新打开 OpenCode Desktop**（包括系统托盘图标），首次加载会弹出启用确认，点「启用」即可。

> `opencode` CLI 需为 2.6.6 及以上；如果本机 `opencode` 版本较旧或找不到命令，请用方式二。

### 方式二：手动编辑全局配置

在全局 `opencode.json(c)`（Windows：`C:\Users\<你的用户名>\.config\opencode\opencode.jsonc`）中加入：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "@andao007/opencode-composer-directory"
  ]
}
```

保存后**完全退出并重新打开 OpenCode Desktop**（含托盘），首次加载在启用确认弹窗中点击「启用」。

> 首次启用时会按当前插件文件的 SHA-256 记住信任；以后插件文件发生变化，会要求重新确认一次。

### 方式三：离线 / 免 npm 安装

把本仓库 `gui/` 目录下的两个文件复制到桌面端数据目录的插件目录：

```text
# Windows 稳定版（实测）
%APPDATA%\rune-opencode.stable\plugins\composer-directory\
  plugin.toml
  init.js
```

其他平台/通道放到对应桌面端数据目录的 `plugins/composer-directory/` 下（稳定版目录名带 `.stable` 后缀）。如该目录不存在就新建，然后重新打开桌面端并启用。

也可以把本仓库克隆到本地，在全局 `opencode.json(c)` 的 `plugins` 里填写该目录的绝对路径（目录内含 `package.json` 与 `exports`，按本地包加载）。

## 使用说明

### 切换显示位置

1. 打开 OpenCode Desktop，进入 **设置**（快捷键 `Ctrl+,`，macOS 为 `Cmd+,`）。
2. 左侧选择 **扩展**，切到 **插件** 标签页。
3. 在 **Composer directory** 分组下找到 **工作目录显示位置**，用分段按钮二选一：
   - **输入框上方**
   - **工具栏同行**
4. 切换后**立即生效，无需重启**；选择保存在插件全局 Store（`placement`）中，所有窗口共用，桌面端重启后保持。

设置页也支持通过设置搜索查找「工作目录」或「目录」。

![设置界面](docs/screenshots/settings.png)

*示意图：扩展 › 插件页中的插件条目与「工作目录显示位置」分段按钮（截图为开发模式加载）。*

### 各模式细节

**输入框上方（`above`）**

- 显示在会话输入框和新会话草稿输入框的正上方，一行高度。
- 显示完整路径；宽度不足时尾部省略号截断，鼠标悬停通过提示框显示完整路径。
- 没有目录时整行不渲染，输入框位置不上移。

**工具栏同行（`toolbar`）**

- 在模型选择器所在工具栏内、弹性占位（spacer）之前插入：正常窗口宽度下紧跟在模型选择器右侧。
- 图标 + 路径文本，文本最大宽度 240px，超出省略号截断，悬停显示完整路径。
- 窗口宽度小于 640px 时退化为仅显示 📁 图标（悬停看完整路径），避免挤压发送按钮。
- 极窄布局下由宿主工具栏自行排布，图标可能靠右显示在发送按钮左侧。

### 何时会更新

- 切换到另一个会话（包括不同工作区的会话）。
- 在会话中执行 `/cd <路径>` 后，会话工作目录变化。
- 切换工作区或 worktree。
- 新会话草稿页选择/切换项目目录。
- 在设置里切换显示位置。

### 常见问题

**Q：输入框上方 / 工具栏里没有显示目录？**
1. 确认 OpenCode Desktop 版本 ≥ 2.6.6（设置 › 关于，或 `opencode --version` 仅供参考，桌面端菜单里的版本为准）。
2. 确认插件已启用：设置 › 扩展 › 插件 中 **Composer directory** 的开关为打开状态（首次安装需要点一次「启用」）。
3. 确认没有停留在主页等没有工作目录的界面，进入任意会话或新会话草稿页再看。
4. 通过 npm 安装时，确认包名已写入**全局** `opencode.json(c)` 的 `plugins`，修改后已完全退出并重启桌面端（含托盘）。

**Q：设置里找不到「工作目录显示位置」？**
- 只有插件已加载并启用后，该设置行才会出现在 设置 › 扩展 › 插件 的 Composer directory 分组下；也可在设置搜索中搜「工作目录」。

**Q：工具提示（悬停完整路径）什么时候出现？**
- 输入框上方模式和工具栏模式（包括仅图标的窄窗形态）都带有完整路径提示，鼠标悬停片刻即可看到。

**Q：更新插件后为什么又弹出启用确认？**
- 桌面端按插件文件的 SHA-256 记住信任，文件更新后需要重新确认一次；在 设置 › 扩展 › 插件 点击「重新加载」或重启桌面端后确认即可。

**Q：会让 OpenCode 变慢或读取我的文件吗？**
- 不会。插件只渲染宿主传入的 `directory` 字符串，每个槽位输出都做了 `view.Memo` 缓存，不发起请求、不访问磁盘、不声明任何 `capabilities`。

## 更新与卸载

```sh
# 查看是否有新版本
opencode plugin check

# 更新到最新版本（更新后需重新启用一次）
opencode plugin update

# 卸载（从全局配置移除）
opencode plugin remove @andao007/opencode-composer-directory
```

也可以在 设置 › 扩展 › 插件 里直接关闭插件开关；手动安装（方式三）则删除 `plugins/composer-directory/` 目录并重启桌面端。

## 兼容性

| 环境 | 支持情况 |
|---|---|
| OpenCode Desktop 2.6.6 及以上（Rune，contract 1.22） | ✅ 支持（`composer.before`、`composer.toolbar`） |
| OpenCode Desktop ≤ 2.6.5 / 旧 Electron 桌面端 | ❌ 不支持（无这两个槽位） |
| OpenCode TUI | ❌ 不加载 GUI 插件 |
| OpenCode Web | ❌ 不加载 GUI 插件 |

说明：2.6.6 的 `composer.toolbar` 槽位把 `narrow.sm()`（窗口宽度 ≥ 640px 时为 `true`）作为 `compact` 属性传入，本插件按该实际语义处理：≥ 640px 显示路径文本，< 640px 只显示图标。

## 开发

插件是零构建的纯 CommonJS Psychoscript，源码只有 `gui/plugin.toml` 和 `gui/init.js`。

```sh
npm install
npm run check   # node --check gui/init.js + tsc --noEmit（使用 @opencode/plugin@2.6.6 类型声明）
npm pack --dry-run
```

目录结构：

```text
gui/
  plugin.toml   # 插件清单：id = "composer-directory"、contract = "1.22"、[[stores]] placement
  init.js       # defineWindow：AddSetting + composer.before / composer.toolbar 两个 AddSlot
docs/screenshots/  # README 截图
package.json    # exports["./gui-experimental"] = "./gui/plugin.toml"
tsconfig.json   # 针对 gui/*.js 的 checkJs 类型检查
```

本地调试（不影响已安装的正式插件，建议配合隔离数据目录 `RUNE_DIRS_ROOT`）：

```sh
opencode-desktop --plugin-dir "<仓库路径>\gui"
```

实现要点：

- 两个槽位常驻注册，渲染时读取 `placement` Store：值不匹配或无 `directory` 时返回 `null`。
- 设置行、两个槽位共用同一个 `Store.Value("placement", "above")`，切换后立即重绘。
- 只读取槽位 props 的 `directory`，不调用任何服务或特权 API。

## License

MIT © 2026 andao
