# OpenCode Archive for OpenCode Desktop

npm: [`@liukewen/opencode-archive`](https://www.npmjs.com/package/@liukewen/opencode-archive)

给 OpenCode Desktop（Rune / Psychoscript GUI，契约 `1.22+`）补上**服务端会话归档**能力：

- `/archive`、`/unarchive` 斜杠命令
- 命令面板中的“归档当前会话”“取消归档当前会话”
- 侧栏、标签栏等会话行右键菜单中的“归档”
- 归档成功或失败时的 toast 提示
- 界面文案支持英文、简体中文、繁体中文
- 阻止单独归档子代理会话（子会话），并提示归档其主会话

> 从 Desktop 2.6.4 起，活跃会话菜单里的“归档”入口被“隐藏（Hide）”取代。**隐藏只是本机偏好**（到时间或收到回复后会自动回来），而这个插件调用的是服务端归档接口 `PATCH /api/session/:id`（`{"archived": true}`），会话会在服务端标记为归档。两者互不影响。

## 安装

```sh
opencode plugin add @liukewen/opencode-archive
```

或写进全局 `~/.config/opencode/opencode.jsonc` 的 `plugins` 数组：

```jsonc
{
  "plugins": ["@liukewen/opencode-archive"]
}
```

请放在**全局**配置中，这样 Desktop 的所有窗口都会加载它的 GUI 部分。

首次加载时，OpenCode Desktop 会询问是否启用 **OpenCode Archive**（插件声明了 `server-write` 权限，用于调用归档接口）。在 **Settings → Extensions → Plugins** 中确认/启用即可。授权基于插件文件的哈希，更新插件后可能需要再次确认。

## 使用

打开一个会话后：

- 在输入框输入 `/archive` 归档当前会话，输入 `/unarchive` 取消归档；
- 或打开命令面板，搜索“归档当前会话” / “取消归档当前会话”；
- 或在侧栏、标签栏的会话上右键，选择“归档”。

操作完成后会弹出成功或失败的 toast。对子会话执行归档会提示“子会话不能单独归档，请归档它的主会话”。

已归档会话的查看与恢复入口沿用 Desktop 自带界面；也可以在归档会话中执行 `/unarchive` 或使用命令面板“取消归档当前会话”。

## 要求

- 支持 Psychoscript GUI 插件（契约 `1.22+`）的 OpenCode Desktop，例如 `2.7.0`
- 插件需要 `server-write` 权限（写入服务端会话状态必需）
- 支持本机服务端（`local`）以及 Desktop 已连接的其他服务端

## 工作原理

- `package.json` 的 `exports["./gui-experimental"]` 指向 `gui/plugin.toml`，Desktop 通过它发现 GUI 插件。
- `gui/plugin.toml` 声明 `contract = "1.22"`、`capabilities = ["server-write"]`、`entry = "init.js"`。
- `gui/init.js` 使用 `plugin.defineWindow` 注册：
  - `AddCommand`：`/archive`、`/unarchive` 与命令面板项；
  - `AddMenuItem`：`session.row` 右键菜单项。
- 归档通过 `Server.RequestAsync("PATCH", "/api/session/<id>", { archived: true/false }, { server })` 完成，`server` 取会话所属服务端的 `serverId`。
- `gui/locales/{en,zh,zht}.json` 提供界面文案，由宿主 `I18n` 服务读取。
- 没有运行时依赖，`@opencode/plugin` 由 Desktop 宿主提供。

## 开发

```sh
npm test
npm run pack:check
```

`npm test` 会做语法检查，并运行 `test/plugin.test.cjs` 的 fake-host 测试（清单与语言包、命令注册、归档/取消归档请求、子会话拦截、错误 toast、跨服务端会话菜单项查找等）。

本地调试：

- 用插件目录临时启动：`opencode-desktop --plugin-dir <repo>\gui --plugin-index`，加 `--plugin-hot` 可在文件改动后热重载。
- 也可以通过 **Settings → Extensions → Plugins → Reload** 重新加载。
- 修改 `plugin.toml` 的 `entry` 或 `capabilities` 后需要完全退出并重启 Desktop。

## 卸载

```sh
opencode plugin remove @liukewen/opencode-archive
```

或从 `opencode.json(c)` 的 `plugins` 中删除该项。

## 文件

- `gui/plugin.toml` — GUI 插件清单
- `gui/init.js` — 命令、菜单与归档请求
- `gui/locales/{en,zh,zht}.json` — 界面文案
- `test/plugin.test.cjs` — fake-host 测试（不随 npm 包发布）
- `package.json` — 包元数据与 `./gui-experimental` 导出

## License

MIT
