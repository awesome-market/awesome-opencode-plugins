# oc-pet

OpenCode 原生桌宠插件：**桌面宠物由 Rust + Rune 原生进程实现，不依赖 Electron，也不再依赖 `dsh-pet` npm 包 / standalone daemon。**

- **server 部分（`.`）**：运行在 OpenCode server 中，托管唯一的桌面宠物进程、订阅 OpenCode 事件、提供 AI / 余额 / 碎碎念 / 对话 / RPC。
- **TUI 部分（`./tui`）**：OpenCode 原生 UI 客户端：`/pet*` 命令、系统通知；`/pet-ai` 会请求桌面端弹出原生 AI 设置窗（桌宠未运行时退回 OpenCode 原生对话框）。
- **桌面宠物（`rune-pet/`）**：Rune 原生透明置顶窗（多屏 / DPI / 拖拽甩抛 / 右键菜单 / 待办 / 笔记 / 对话 / 天气 / 配图 / 睡觉 / 动作 / 托盘 / 原生设置窗），与宿主通过 stdin/stdout bridge 协议通信。
- **单实例**：OpenCode server 启动即拉起桌宠进程（TUI 与桌面端共用）；桌宠进程带跨 server 单实例锁；生命周期跟随 OpenCode server / 插件。

## 安装

### 已发布包（普通用户）

npm 包名为 `@wento/oc-pet`。推荐通过 OpenCode CLI 安装：

```sh
opencode plugin add @wento/oc-pet@0.2.0
```

或者写入全局 / 项目 `opencode.json(c)`（`plugins` 数组，OpenCode 会自动安装缺失的包）：

```jsonc
// ~/.config/opencode/opencode.jsonc 或 project/opencode.jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["@wento/oc-pet@0.2.0"]
}
```

服务端（`.`）、TUI（`./tui`）与 RPC（`./rpc`）三个部分会随这一个条目一起加载，不需要再放进 `cli.json`。

### 本地源码目录（开发）

本包同时有 server 与 TUI 两部分，本地开发也可以把目录加入 `opencode.json(c)` 的 `plugins`：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["./path/to/oc-pet"] // 也支持相对/绝对目录、file://
}
```

> ⚠️ 不要只放在 `cli.json` 的 `plugins` 里：`cli.json` 只加载 TUI-only 包，不会加载本插件的 server 端。

可选插件选项：

```jsonc
{
  "plugins": [{ "package": "@wento/oc-pet@0.2.0", "options": { "autoStartDesktop": true } }]
}
```

`autoStartDesktop: false` 可只加载逻辑/命令、不自动拉起桌面窗（之后可用 `/pet` 显示）。

### 运行前提与首次启动

- Node.js `>= 22.12.0`。
- 当前 Rune 桌面端仅支持 **Windows x64**；其他平台会给出明确提示并跳过桌面宠物。
- npm 包不携带几百 MB 的 Rune 可执行文件与动画素材；首次启动桌宠时，宿主会从 GitHub Release 下载 `runtime.json` 指向的运行时压缩包（`rune-pet.exe` + `assets/rune-anim` + `assets/sound`）到：
  - `<数据目录>/runtime/<version>/`（默认 `%USERPROFILE%\.config\opencode\oc-pet\runtime\<version>\`）
  - 下载后校验 SHA-256，再原子解压；后续启动直接复用缓存。
- 网络受限或需要离线预置时可用环境变量覆盖：
  - `OC_PET_RUNTIME_DIR`：缓存根目录（可指向预置好的离线 `runtime/<version>/`）
  - `OC_PET_RUNTIME_URL`：完整替代下载 URL
  - `OC_PET_RUNTIME_MIRROR`：镜像基地址（解析为 `<mirror>/<asset 文件名>`）
  - `OC_PET_RUNTIME_SHA256`：覆盖清单校验值（本地测试/自建包用）
  - `OC_PET_RUNE_PATH` / `OC_PET_RUNE_ASSETS`：跳过下载，直接指定 `rune-pet.exe` 与动画素材目录
- **从源码开发**时，也可以在 `rune-pet/` 下构建（见下）；宿主会优先使用本地构建产物。仓库提交 `assets/webm/` 源素材，Rune 播放所需的 `assets/rune-anim/*.webp` 是可再生产物，不提交到 git：

  ```sh
  npm run build:rune-anim   # 需要 PATH 中有带 libvpx-vp9 与 libwebp_anim 的 ffmpeg
  ```

## 构建 Rune 桌宠

```sh
cd rune-pet
cargo build --release
```

- 需要 Rust `>= 1.99`（见 `rune-pet/Cargo.toml` 的 `rust-version`）。
- `rune` / `rune-notify` 依赖固定在上游 `anomalyco/rune` 的提交 `46d482a99c575cacd11a435662526dd2b35d618f`（Cargo git 依赖，无需额外克隆）。
- 标准 Windows / CI 环境（MSVC 工具链）直接 `cargo build --release`，产物在 `rune-pet/target/release/rune-pet.exe`。
- 模块结构、开发检查（fmt / clippy / test）、无 MSVC 环境的 windows-gnu 兜底见 [`rune-pet/README.md`](rune-pet/README.md)。

## 数据目录与迁移

不再使用 `$DSH_HOME/dsh-pet` 作为主目录，改为：

- Windows: `%USERPROFILE%\.config\opencode\oc-pet`（遵循 `XDG_CONFIG_HOME`）
- 可用环境变量 `OC_PET_DATA_DIR` 覆盖

首次启动会自动从旧 `~/.dsh/dsh-pet`（或 `$DSH_HOME/dsh-pet`）**复制** `main-config.jsonc`、`memory.json`、`todos.json`、`notes.json` 到新目录（不删除旧文件）。

- 配置文件：`<数据目录>/main-config.jsonc`
- AI 设置：`<数据目录>/ai-settings.json`
- 宿主日志：`<数据目录>/logs.txt`；TUI 适配层日志：`<数据目录>/opencode-adapter.log`

## 命令

| 命令 | 作用 |
| --- | --- |
| `/pet` | 显示 / 隐藏桌宠（修改 `display` 并重启桌宠进程；`/pet-stop` 后用它重新拉起） |
| `/pet-status` | 当前档位、任务、会话数、模型 |
| `/pet-balance` | 查询并展示余额（档位动画 + 气泡） |
| `/pet-whisper` | 立即碎碎念一句（说话动画 + 气泡） |
| `/pet-chat <一句话>` | 与桌宠对话（记忆持久化在 `<数据目录>/memory.json`） |
| `/pet-ai` | 打开**桌面原生 AI 设置弹窗**（桌宠未运行时退回 OpenCode 原生对话框） |
| `/pet-stop` | 停止桌面宠物进程（server 仍在跑，输入 `/pet` 可重新显示） |

## 原生设置窗

桌面右键菜单「打开 AI 设置」或 `/pet-ai` 会在宠物所在屏幕、紧邻宠物的位置弹出无边框设置窗（自绘可拖动标题栏、自定义最小化/关闭，跟随系统深色/浅色主题），不再是浏览器页面或 TUI 对话框。侧栏按分组分页，**每页单独保存**：

- **AI 设置**：
  - **AI 来源**：跟随 OpenCode（默认，使用当前会话 / 默认模型与 OpenCode 凭证，包括官方订阅 OAuth）或自定义服务商（自定义 / DeepSeek 官方 / opencode Go / commandcode + OpenAI 兼容 / Anthropic 协议 + Base URL + 模型 + 分服务商密钥）。选择自定义后自动进入连接页；跟随 OpenCode 时隐藏连接表单。
  - **模型连接**：接口协议、Base URL、模型（可向端点拉取模型列表并搜索选择）、API 密钥（只写不回显、可删除）、测试连接、查询余额。
  - **碎碎念**：自动碎碎念开关、间隔、最大输出 Token、超时时间。
- **桌宠配置**（每页独立保存，始终提交完整 `pets`）：宠物与位置、行为与开关、外观与字体、拖拽与手感、动作频率、对话与记忆、余额与环境、高级（落盘位置与恢复默认）。

窗口数据经 bridge 调用宿主路由（`/config`、`/ai/settings`、`/ai/settings/test`、`/ai/settings/models`、`/ai/settings/balance` 等）；AI 设置保存在 `<数据目录>/ai-settings.json`（0600 权限）；RPC 不向客户端回传明文 key。

## 桌面右键菜单

打开 AI 设置、查询天气、待办事项、笔记、碎碎念、对话、动作（按配置分类）、睡觉 / 起来、重载配置、回到初始位置、隐藏桌宠、退出桌宠。

## 工作状态 / 模型跟随

- server 端订阅 OpenCode 事件，映射为 6 档状态（`thinking / working / result / waiting / success / error`），通过宿主 `/work-status` 驱动桌宠动画与气泡文案。
- 宠物 AI 默认跟随最近活跃会话的模型（`session.step.started` / `session.model.selected`），无活跃会话时回落到 OpenCode 默认模型。
- 余额查询：优先使用 OpenCode auth（`opencode auth export` / `auth.json` / 环境变量），复用本仓库移植的 commandcode / opencode-go / deepseek-official provider 解析。

## 目录

- `src/server.ts` —— OpenCode server 插件入口（生命周期 / 事件 / AI / RPC / 动作 / 单实例选主）
- `src/rpc.ts`、`rpc.ts` —— RPC 契约（`oc-pet` 的 state/settings/saveSettings/testAi/action）
- `src/plugin-tui.ts`、`tui.ts` —— TUI 插件（命令 / 通知 / 桌宠未运行时兜底原生对话框）
- `src/ai-settings.ts`、`src/pet-ai.ts` —— AI 设置存储与生成（跟随 OpenCode / 自定义 HTTP）
- `src/host-bootstrap.ts` —— 把桌宠宿主（配置/状态/路由/Rune 进程/轮询）接到 OpenCode server
- `src/dsh/` —— 从 dsh-pet 0.4.14 移植的 host/shared 逻辑（MIT，见 `THIRD_PARTY_NOTICES.md`），已移除 Electron helper
- `rune-pet/` —— Rune 原生桌面端（Rust，见 `rune-pet/README.md`）
- `scripts/build-rune-anim.mjs` —— 由 `assets/webm` 生成 `assets/rune-anim` 的转换脚本
- `src/rune-runtime.ts`、`runtime.json` —— 发布运行时下载、SHA-256 校验、解压与缓存；清单在发布工作流中写入真实校验值
- `assets/` —— 动画 webm 源素材、字体、表情包、图标、音效与默认配置（来自 dsh-pet，MIT）；`assets/rune-anim/` 为本地生成物（已 gitignore）
- `src/opencode.ts` —— 只读 OpenCode auth/config 解析（余额/自定义 AI 回退用）

## 开发

```sh
npm install
npm run typecheck
npm run test:unit
npm run build:rune-anim   # 可选：生成 Rune 动画素材（需要 ffmpeg）

cd rune-pet
cargo fmt --all -- --check
cargo clippy --all-targets --no-deps -- -D warnings
cargo test
```

CI（`.github/workflows/ci.yml`）在 `windows-latest` 上跑 Rust fmt / clippy / test，在 `ubuntu-latest` 上跑 Node typecheck / unit test。

## 发布（维护者）

发布工作流 `.github/workflows/release.yml` 由 `v*` tag 触发，步骤：

1. 校验 tag `v<version>` 与 `package.json` 的 `version` 一致；
2. 运行 Node typecheck/unit test，构建 Windows MSVC `rune-pet.exe`；
3. 用 ffmpeg 生成 `assets/rune-anim`（默认 `--quality 75`）；
4. 打包 `rune-pet-win32-x64-<version>.zip`，计算 SHA-256，写入 `runtime.json`，上传 GitHub Release；
5. 若仓库已配置 Actions secret `NPM_TOKEN`（npm granular access token，具备发布权限），执行 `npm publish --access public --provenance`。

首次发布前需要：

- 在 [npmjs.com](https://www.npmjs.com/signup) 注册账号并验证邮箱、开启 2FA；
- 确保 npm 账号用户名对应 `@wento` scope（当前已按用户名 `wento` 配置；若换 scope，改 `package.json` 的 `name` 与 README 安装示例）；
- 在 GitHub 仓库 `Settings → Secrets and variables → Actions` 添加 `NPM_TOKEN`；
- 本地检查打包内容（不发布）：

```sh
npm pack --dry-run
git tag v0.2.0
git push origin v0.2.0
```

未配置 `NPM_TOKEN` 时工作流仍会完成 GitHub Release 资产上传，只跳过 npm 发布；补充 secret 后重跑该工作流即可补发 npm 包。

## 已知边界

- 语音合成 / 识别（TTS / ASR）当前未接入（原配置默认 `voiceEnabled=false`）。
- 远程 OpenCode server 场景下，桌宠进程运行在 server 所在机器（与 server 同机假设）。
- 全局单实例锁保证多个 OpenCode server 也只显示一只桌宠；后启动的 server 若被单实例锁拒绝，其命令只会更新本 server 状态。
