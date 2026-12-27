# OpenCode Prompt Optimizer

OpenCode 输入框提示词优化插件。Desktop 端通过 GUI 插件契约（`AddComposerPill` + `AddCommand`）在输入框上方提供优化按钮；Web 端与 TUI 端通过服务端插件注册的 `/optimize` 命令调用。两者共用同一套提示词组装、上下文收集与模型配置逻辑，把用户草稿改写为包含目标、约束、交付内容、验收标准的结构化提示词。

## 版本

当前版本：**1.1.0**（语义化版本，遵循 MAJOR.MINOR.PATCH）

仓库：https://github.com/sterraMind/opencode-prompt-optimize

## 功能

- Desktop：输入框上方优化按钮，一键触发提示词改写
- Web / TUI：`/optimize <草稿>` 命令，结果写回当前会话且不自动启动 Agent
- 结构化输出：目标、约束、交付内容、验收标准、待确认项
- 原草稿逐字保留，一次撤销可精确恢复
- 项目上下文最小化收集（`AGENTS.md`、`README*`、顶层目录、`doc/`、`docs/`、已授权 `@` 提及文件）
- 复用 OpenCode 宿主已配置模型，不读取或保存密钥；支持自定义优化模型
- 界面中英文双语（跟随 Desktop 界面语言，`gui/locales/en.json` 与 `gui/locales/zh.json`）

## 使用

```bash
# Desktop：点击输入框上方的 Optimize Prompt（优化提示词）按钮

# Web / TUI：在输入框输入
/optimize 请制作一只鹈鹕骑自行车的 SVG 动画
```

## 目录结构

```
gui/          插件源码（plugin.toml、init.ts、index.ts、src/、locales/、icons/、test/）
scripts/      安装脚本与 locales 生成脚本
doc/          公开文档（安装、配置、竞品分析）
openspec/     OpenSpec 变更管理与规格
.notes/       内部调研、设计决策、测试报告（不发布）
```

## 开发

```bash
pnpm test               # 运行单元测试（node --test，144 个用例）
pnpm run typecheck      # TypeScript 类型检查
pnpm run build          # 用 esbuild 打包 gui/init.ts 生成 gui/init.js
node scripts/gen-locales.mjs   # 由 gui/src/i18n.ts 重新生成 gui/locales/*.json
```

## 安装

### 从 npm 安装（推荐，一次装上三端）

在 `~/.config/opencode/opencode.json`（或项目的 `.opencode/opencode.json`）的 `plugins` 数组里加入包名：

```json
{
  "plugins": ["@sterra-mind/opencode-prompt-optimizer"]
}
```

OpenCode 会自动拉取并加载全部入口：Desktop 第一次加载时会弹确认框，确认后在 Settings → Extensions → Plugins 里可以看到「OpenCode Prompt Optimizer」；Web 与 TUI 直接使用 `/optimize <草稿>`。想固定版本可以写成 `"@sterra-mind/opencode-prompt-optimizer@1.1.0"`。

### 从源码安装（开发调试）

```bash
git clone https://github.com/sterraMind/opencode-prompt-optimize.git
cd opencode-prompt-optimize
pnpm install
pnpm build
node scripts/install-plugin.mjs   # Desktop 界面插件：安装到 Desktop 数据目录的 plugins/<id>/
```

不走 npm 包名、只用源码目录时，Web 与 TUI 端需要把 `gui` 目录绝对路径登记到 `opencode.json` 的 `plugins` 数组。完整步骤、手动安装位置与故障排查见 [doc/installation.md](doc/installation.md)。

## 许可

MIT（见 [LICENSE](LICENSE)）
