# OpenCodePPTCreator

OpenCode V2 插件：用结构化的 `deck.json` 创建、编辑和评审原生可编辑的 PowerPoint（`.pptx`）。模型通过插件工具批量建稿改稿并截取单页 PNG 做视觉检查；开发者在本地评审页点选元素或子目标写批注，模型读取后批量落实并重新生成输出。

npm：[`@zephyr.m/opencode-ppt-creator`](https://www.npmjs.com/package/@zephyr.m/opencode-ppt-creator) · GitHub：[gozhuimeng/opencodePPTCreator](https://github.com/gozhuimeng/opencodePPTCreator)

## 功能

- 原生可编辑 PPTX：文本、矩形、表格、图表、图片均为 PowerPoint 原生对象
- 批量编辑：一次调用提交多条操作，原子校验并自动重建输出
- 可视化标注：评审页支持元素级、图表数据点/图例、表格单元格级批注
- 模型闭环：批注写入 `annotations.json`，模型读取、批量修改并标记解决
- 单页快照：`ppt_snapshot` 输出 PNG 供多模态检查
- 预览与导出对齐：配色、标签、字号、文本间距与数值轴统一生成，并通过 revision 同步校验

## 环境要求

- OpenCode `>=2.0.20 <3.0.0`（已在 `2.6.7` 验证）
- Node.js `>=20`
- 安装依赖时不要使用 `--omit=optional`（`@resvg/resvg-js` 需要平台预编译二进制）
- 可选：`soffice` / `libreoffice`，用于导出 PDF

## 快速开始

### 1. 在 OpenCode 中启用插件

在 OpenCode 项目的 `opencode.json(c)` 中加入：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["@zephyr.m/opencode-ppt-creator"]
}
```

### 2. 启动评审页

```bash
npx -y -p @zephyr.m/opencode-ppt-creator opencode-ppt review --base <项目目录> --deck main
```

浏览器打开终端输出的地址（默认 `http://127.0.0.1:4173/`）。

### 3. 开始使用

在 OpenCode 中使用 `ppt` 命名空间下的工具创建和修改演示文稿；模型会生成 `decks/<deck>/deck.json`、`out/deck.pptx`、`out/review.html` 等文件。详细说明见下方文档。

## 文档

| 文档 | 内容 |
|---|---|
| [使用指南](docs/guide.md) | 工作流程、6 个工具、`ppt_apply` ops、Deck Spec 字段、截图与一致性说明 |
| [评审页与批注](docs/review.md) | 评审页交互、静态页、批注动作与子目标 `part` |
| [CLI](docs/cli.md) | `opencode-ppt` 命令与参数 |
| [开发](docs/development.md) | 构建、测试与本地开发加载 |

## 开发

```bash
npm install
npm run build
npm test
```

## 许可

[MIT](./LICENSE)
