# opencode-context-panel

A read-only context details panel for the OpenCode TUI. Run `/context` to inspect current context window usage, cache stats, fixed prompt overhead, and historical composition / top tools estimates.

OpenCode TUI 的只读上下文详情面板。输入 `/context` 查看当前会话的上下文占用、缓存、提示词固定开销，以及按历史内容估算的构成与 Top 工具。

- 只读：不修改消息、不触发压缩、不写数据库、不访问网络。
- 纯本地：没有遥测，不显示工具原始输出、文件内容或密钥。
- TUI only：桌面端和 Web 端不显示该面板。

> npm 上已有同名的非官方包 `opencode-context-panel`（作者 Steammax）。本插件发布在个人作用域 `@meijie/opencode-context-panel` 下，两者不是同一个项目。

## 环境要求

- OpenCode `2.6.6`（使用其实验性 `context usage` 接口；后续版本字段可能变化）
- 终端 TUI（`opencode`），不是 Desktop / Web
- 从源码开发时需要 Bun

## 安装

### 从 npm 安装

```bash
opencode plugin add @meijie/opencode-context-panel
```

或备份全局配置后，手动在 `~/.config/opencode/opencode.json` 的 `plugins` 数组中加入包名：

```bash
cp ~/.config/opencode/opencode.json ~/.config/opencode/opencode.json.bak-context-panel
```

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "@meijie/opencode-context-panel"
  ]
}
```

需要配置时使用对象形式：

```jsonc
{
  "plugins": [
    {
      "package": "@meijie/opencode-context-panel",
      "options": {
        "warnAt": 0.7,
        "dangerAt": 0.9,
        "maxTopTools": 5,
        "showToolBreakdown": true
      }
    }
  ]
}
```

配置会热加载。安装后在 TUI 中运行 `/context`，或从命令面板打开“上下文详情面板”。用 `opencode plugin list` 或 `/api/plugin` 确认插件为 active。

### 从源码安装

```bash
git clone https://github.com/meijie9412/opencode-context-panel.git
cd opencode-context-panel
bun install
bun test
bunx tsc --noEmit
```

然后在 `~/.config/opencode/opencode.json` 的 `plugins` 数组中填入该目录的**绝对路径**（或 `file://` URL）：

```jsonc
{
  "plugins": ["/absolute/path/opencode-context-panel"]
}
```

也可以使用对象形式，并将 `package` 设为该绝对路径，同时传入上面的 `options`。

## 使用

| 操作 | 说明 |
|---|---|
| `/context` | 打开当前会话的上下文详情面板；无活动会话时显示提示 |
| `r` | 重新读取当前会话的 context usage |
| `↑` / `↓`、`PgUp` / `PgDn` | 在面板内滚动内容 |
| `h` | 展开或折叠“历史累计（诊断）”区块（默认折叠） |
| `q` / `Esc` | 关闭面板 |
| `f` | 切换宿主提供的全屏/侧栏展示（终端空间不足时可能无效） |

面板包含：

1. **概览**：模型、上下文上限、已用/剩余 tokens、占用百分比、进度条、警告阈值、压缩触发阈值、距触发余量、预留量，以及压缩状态/次数。
2. **最近一次请求**：本次请求总 tokens（新增输入 + 缓存读 + 缓存写）、输出、推理、缓存命中率与未命中次数。
3. **当前提示词固定开销**：系统提示与工具定义占用的 tokens（标明来源：实时或估算）。
4. **历史累计（诊断）**：默认折叠，按 `h` 展开；按 bucket 汇总整个 active epoch 的历史内容估算、Top 工具和最近 3 步增长。包含已被压缩或隐藏的部分，不是当前窗口占用。

### 数据口径（重要）

- **当前窗口占用**来自 `window.measured / window.limit`，这是概览、百分比、剩余量与告警状态的唯一依据。
- **最近请求**的 `cache.last.input` 是未缓存的新增输入，不是请求总量；本次请求总量 = `input + cacheRead + cacheWrite`。
- `buckets[].tokens` 的总和是 `estimatedTotal`，它是**整个 active epoch 的历史估算**，可能远大于当前窗口占用，包含已被 DCP 压缩或隐藏的内容。面板明确标注“历史累计（诊断）”和“占历史”，不要把它当作当前上下文构成。
- `lastOutput` / `lastReasoning` 是最近一次请求的 token；`cache.last` 是最近一次请求的缓存统计。
- 模型上限未知时显示“上限未知”，不计算百分比、不告警、不伪造数字。
- 最近增长中的 `delta` 是 API 计算的窗口增量，压缩后可能为负。
- 刷新失败时保留上一次成功快照，并在顶部提示“数据可能已过期”与重试方式；仅首次加载失败才显示完整错误页。

### 隐私

面板请求 `includeText: false`，且只保留统计字段。工具排行只保留工具名、tokens、字符数、调用次数；不会渲染工具输出、文件内容、命令参数、推理文本或通知文本。

## 配置

| 选项 | 默认值 | 说明 |
|---|---|---|
| `warnAt` | `0.7` | 占用比例达到该值时显示“警告”；范围 `0..1` |
| `dangerAt` | `0.9` | 占用比例达到该值时显示“危险”；范围 `0..1`，且不能小于 `warnAt` |
| `maxTopTools` | `5` | Top 工具显示数量；整数 `1..50` |
| `showToolBreakdown` | `true` | 是否显示 Top 工具区块；`false` 时不请求工具条目 |

非法值会回退默认值，并在插件加载时向日志写入一次警告。

## 已知限制

- 使用实验性接口 `client.experimental.session.contextUsage`。OpenCode 升级后若字段变化，插件可能需要同步更新。
- 面板只做 TUI；Desktop / Web 无此面板。
- 不做精确 tokenizer；历史构成完全依赖 API 的估算字段。
- 工具排行依赖 API 每个 bucket 返回的 Top 条目（请求 `topItems=50`），不是全部历史工具调用的完整清单。
- 压缩记录只展示 API 的 `compacted` / `compactionCount`，不解析摘要内容。

## 开发

```bash
bun install
bun test
bunx tsc --noEmit
```

结构：

```text
src/
├── index.ts     # 最小 server part
├── tui.tsx      # TUI 命令、slot、事件订阅、面板生命周期
├── context.ts   # 纯函数：选项校验、context usage -> 视图模型
├── format.ts    # tokens/百分比/进度条/宽度处理
├── view.tsx     # 面板 JSX
└── types.ts     # 选项与视图模型
test/
├── context.test.ts
└── format.test.ts
```

## 卸载

1. 执行 `opencode plugin remove @meijie/opencode-context-panel`，或从 `~/.config/opencode/opencode.json` 的 `plugins` 中移除对应条目（源码安装则是移除本地绝对路径）。
2. 执行 `/reload`，或重启 OpenCode 服务。
3. 确认 `opencode plugin list` 不再显示该插件。

源码目录加载不会产生 npm 缓存；如需删除源码目录，先确认没有其他项目引用它。

## License

MIT
