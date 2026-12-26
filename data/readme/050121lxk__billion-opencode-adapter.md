# Billion Context for OpenCode · 1.1.3

**上游原项目：[billion-context](https://github.com/ranxianglei/billion-context)，作者 ranxianglei。** 本项目是面向 OpenCode 的社区非官方适配器，使用上游及其 [acp-kernel](https://github.com/ranxianglei/acp-kernel)，精确锁定 npm 版 **v0.1.219**，为长会话和并发子代理调整压缩策略。

**Windows 10/11 x64 · 推荐 OpenCode 2.6.4 · [下载 Windows 安装包](https://github.com/050121lxk/billion-opencode-adapter/releases/latest)**

保留 OpenCode 2.6.0 兼容入口，装机测试默认优先查找 2.6.4 CLI；仅使用命令行时没有桌面提醒。安装包不含 OpenCode、模型或账号。

## 与上游原生方案的区别

以下只比较**未打补丁的 npm `billion-context@0.1.219` 原生 OpenCode 方案**（默认配置、未启用外部自动摘要），不代表其他上游版本或自定义配置。

| 场景 | 上游原生方案 | 本适配器 1.1.3 |
| --- | --- | --- |
| 历史压缩与恢复 | 已有压缩内核、历史恢复及 `/acp` 等工具 | 沿用上游能力，调整何时压缩、优先处理哪些历史 |
| 长会话 | 默认路径下，会话已有压缩提交或预检记录时，可能跳过后续常规预压缩 | 主会话和各子代理独立估算，达到 15 万 token 可反复触发；普通增长时力争将总输入压到 8 万 token 以下 |
| 历史摘要积累 | 已有分层摘要与窗口恢复机制 | 各层生效摘要合计超过 4 万 token 时，同轮尝试合并旧摘要，目标约 3 万 token |
| 子代理报告回流 | 使用通用消息保护规则 | 首发保护识别到的新报告、相关派发记录及按调用 ID 配对的工具调用与结果；余量充足时减少首发前的连续摘要请求 |
| 桌面提醒 | 上游已有 ACP 用量与状态工具 | 另按当前会话用量弹出提醒，阈值独立于预压缩 |
| Windows 安装 | 使用上游插件及其运行环境 | 提供离线 EXE、独立 Node.js、配置备份、修复与卸载，无需另装系统 Node.js |

一次隔离回环模拟中，适配器调整首发策略后，同一报告首次发给模型前的摘要请求从 **5 次降到 1 次**。该对照仅比较适配器调整前后，未直接测试未打补丁的上游版本；实际时间和费用取决于模型与请求内容。

## 从 Releases 安装（推荐）

1. 在 [Releases](https://github.com/050121lxk/billion-opencode-adapter/releases) 的 **1.1.3** 版本下载 `Billion-OpenCode-Setup-x64.exe` 和同名 `.exe.sha256` 文件，放在同一目录。请勿将 GitHub 自动生成的源码压缩包当作安装包。
2. 在下载目录打开 PowerShell，先核对 SHA-256：

   ```powershell
   $exe = 'Billion-OpenCode-Setup-x64.exe'
   $expected = ((Get-Content -LiteralPath "$exe.sha256" -Raw).Trim() -split '\s+')[0]
   $actual = (Get-FileHash -LiteralPath $exe -Algorithm SHA256).Hash
   if ($actual -ne $expected) { throw '校验不符，请勿运行' }
   $actual
   ```

   请确认输出的 SHA-256 与同版 `.exe.sha256` 文件和 [Releases](https://github.com/050121lxk/billion-opencode-adapter/releases) 对应版本发布说明中的值一致。**EXE 未签名**，校验相同不等于已验证发布者身份。请确认下载来源；来源不明或校验不符时不要运行，也不要关闭系统防护。
3. 使用运行 OpenCode 的 Windows 账号双击 EXE。安装过程可离线完成，无需管理员权限或系统 Node.js，使用 Windows 的 .NET Framework 4.x 和包内 Node.js 22.23.2 x64。安装时不要同时编辑配置。
4. 打开 OpenCode，核对插件来源后按提示授权。若插件未刷新，执行 `/reload`。用已配置的模型发送一条非敏感消息，再输入 `/acp` 查看状态。

## 压缩何时发生

- **桌面用量提醒。** 当前会话最近一次输入（含读写缓存）达到 10 万 token 时提醒一次，降至 9 万以下后重新启用提醒。提醒本身不会触发压缩。
- **发送前预检。** 主会话和每个 OpenCode 内置子代理分别估算各自下一次请求，不合并计数。估算达到 **15 万 token** 时尝试压缩可用的旧历史。因对话正常增长触发预压缩时，目标是让本次请求的估算总输入**低于 8 万 token**。
- **旧摘要再合并。** 同一次预检会统计各层仍生效的历史摘要，包括本轮新生成的摘要。这部分已计入总输入，目标约 **3 万 token**，可接受范围为 **2 万至 4 万 token**，本来较少时不补足。合计严格超过 4 万时，就在本次检查中尝试合并旧摘要，不等下次请求；恰好 4 万不因这条规则触发。在安全预算内可合并多组，每组只合并彼此相邻、层级相同的摘要，不跨过受保护的原文。对话正常增长时，预检会在提交合并前按实际生成的新摘要核算总量：若合并后生效摘要合计不足 2 万 token，就放弃这次合并并保留原摘要，因此总量可能暂时仍高于 4 万 token；这不影响达到模型硬性上限时的安全处理。合并后可从保留的历史恢复。
- **新报告首发。** 对识别到但尚未交付的子代理报告，优先保留原文。满足用量依据可靠、模型窗口余量充足等条件时，首发快速路径可减少连续摘要请求，优先把报告发给模型。对于 Responses 请求，还会限制随请求重发的旧加密推理内容，不改写 OpenCode 保存的原始记录。
- **窗口限制优先。** 模型实际上下文窗口和输入上限独立检查，可能在 15 万 token 之前就需要压缩。窗口紧张时，必要时可连续压缩多段。受原文保护、窗口余量不足、缺少可安全压缩或合并的历史、摘要失败、快速路径或处理次数上限等影响，以上目标不保证每次达到，请求也不一定能放进窗口。失败后会暂缓重试。

**已知限制：** 摘要可能遗漏细节，重要结论请对照原文。长会话偶尔会出现存储校验告警；部分合并记录的导出结果与旧存档中的不透明标识符可能不同，不能据此保证逐字节一致。请保留重要原始记录，遇到告警先备份再核对。

### 手动 `/compact` 与插件预压缩的区别

从 1.1.3 起，手动执行内置命令 `/compact` 时，原生摘要请求由 OpenCode 直接处理。适配器不替换这次请求的历史、不做预压缩检查，也不裁剪旧推理内容（reasoning）。下一次普通对话仍按原配置使用插件。

OpenCode 会按自己的摘要策略，把它选取的完整活动历史发给配置的模型。与插件预压缩后的请求相比，这次输入可能更长、费用更高，也可能超出模型的上下文窗口。

`compaction.auto` 控制 OpenCode 是否自动触发原生压缩。插件按自己的预检规则独立判断何时压缩。手动执行 `/compact` 会保留当前的自动压缩设置。要查看插件的压缩状态，请使用 `/acp`。

## 数据、成本与配置

本机代理处理未排除的普通对话请求，默认使用回环地址，端口基准为 `18787`。请勿将代理或管理接口暴露到公网。**离线安装不代表离线使用**：请求和用于摘要的内容会按配置发送给模型服务，摘要可能增加等待和费用。安装器关闭上游常规自动更新，但安全公告和版本检查仍可能联网。

- 安装目录：`%LOCALAPPDATA%\OpenCode-Billion`。配置备份位于其 `backups` 子目录，可能包含敏感信息。历史原文和摘要也可能保存在本机的 Billion Context 会话目录（可由 `BILI_SESSIONS_DIR` 指定）。不要公开配置、备份、历史或未经脱敏的日志。
- 默认配置根目录为 `%USERPROFILE%\.config`，可用绝对路径 `XDG_CONFIG_HOME` 覆盖。安装器修改 `opencode\opencode.json` 或 `opencode\opencode.jsonc`，以及 `billion-context\billion-context.json`（可用 `BILI_CONFIG_FILE` 指定绝对文件路径）。后者可能与其他客户端共用。
- **安装器默认排除 `ccode_dj`**，并合并已有的服务商排除列表。被排除的服务商不走本适配器的代理处理和桌面提醒。安装器保留 OpenCode 原生压缩选项，并移除旧窗口覆盖值。若两个 OpenCode 全局配置文件同时存在，或已开启 `externalSummary.autoFold`，请先核对并解决冲突。详见[随包使用说明](installer/使用说明.txt)。

## 修复、升级与卸载

再次双击安装包，回车修复，输入 `U` 后回车卸载；也可使用 `--repair` 或 `--uninstall`。升级不会强停正在运行的代理。若仍复用旧进程，请等任务结束、代理空闲后退出旧实例，再重启 OpenCode。

卸载会还原安装前的插件配置，尽量保留安装后的其他修改；若之前有旧版入口，可能会恢复该入口。备份、对话及压缩历史不会随之删除。

## 从源码使用与测试

源码方式和 EXE 安装二选一。准备 Node.js 22.23.2 x64、npm 和锁文件所需的依赖来源或本地缓存，在仓库根目录运行：

```powershell
npm ci
npm test
(Get-Location).Path.Replace('\', '/')
```

`npm ci` 会重建当前目录的 `node_modules`，由 `postinstall` 运行 [patch-proxy.js](patch-proxy.js)。补丁只适用于固定版本；校验失败时请停止，不要跳过脚本或手工改哈希。

将最后一条命令输出的绝对路径作为 `package`，把下列**单个条目**合并到 OpenCode 配置的 `plugins` 数组中，不要覆盖其他插件或重复加载上游。示例路径须替换：

```json
{ "package": "<适配器目录的绝对路径>", "options": { "excludeProviders": [] } }
```

源码方式需让 OpenCode 能找到 Node.js；它不会自动写入安装器的排除列表、配置策略或备份。按需设置 `excludeProviders`，保持代理模式（`opencode.inline: false`），避免开启外部自动摘要。配置差异见 [installer/config.mjs](installer/config.mjs)。重新加载后用 `/acp` 检查。手动卸载时移除该条目并还原自己修改的设置。

### 构建和验收 Windows 安装包

在 Windows x64 上另需 Python 3（`python` 命令）和 .NET Framework 4.x 的 64 位 `csc.exe`。构建脚本校验官方 Node.js 22.23.2 x64 二进制哈希，并要求其目录包含 `LICENSE` 和 `node_modules/npm/bin/npm-cli.js`。

```powershell
npm run build:windows
npm run test:windows
```

构建在临时目录按锁文件安装干净依赖并打补丁，输出到 `release/`。装机测试使用隔离目录、包内 Node 和本地模拟模型，检查安装、二次合并边界、冷恢复、报告保护、修复和卸载。测试会优先使用 `OPENCODE_TEST_CLI` 指定的可执行文件，否则在 `%APPDATA%\rune-opencode.stable\cli` 下依次查找 2.6.4、2.6.0。

装机测试还会检查内置 `/compact` 的普通手动摘要流程。复现时请使用真实的 OpenCode 2.6.4 CLI。测试在隔离的临时用户环境中设置 `compaction.auto=false`，通过本地模拟模型分别检查 Chat 和 Responses 两种协议。8 个场景全部通过且无跳过时，脚本会打印 `packaged native /compact checks passed`。这项检查不覆盖服务商的加密检查点（checkpoint）、桌面端按键或线上模型。

要同时验证真实 CLI 调度两个子代理，请在测试前将 `OPENCODE_TEST_STUDIO` 设为已构建的 Subagent Studio 插件目录的绝对路径（内含 `package.json`）。未设置时该项会明确跳过；完整验收应看到 `packaged concurrent children check passed`。

## 第三方授权

参见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，包括上游额外署名条款、第三方许可来源和随包文件位置。第三方许可证仅适用于相应组件。
