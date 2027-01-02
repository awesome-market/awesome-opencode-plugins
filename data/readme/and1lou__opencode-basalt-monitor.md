# opencode-basalt-monitor

OpenCode Desktop 右侧边栏插件：实时显示本机 Basalt 大模型推理服务的运行状态。

Basalt 服务默认地址 `http://127.0.0.1:8686`，插件每 2 秒请求一次 `GET /metrics`。

## 功能

- 模型与状态：模型名、运行状态（空闲 / 预填充 / 生成中）、版本、量化方式、KV、运行时长
- 速度：解码速度（tok/s）、预填充速度，带 30 点迷你趋势线
- 硬件：显存与 GPU 占用、上下文窗口占用
- 累计统计：请求数、token 数、平均速度
- 最近一次请求明细与最近请求列表
- 服务连不上时显示「Basalt 离线」并停止自动重试；点面板右上角「刷新」或在设置里改动后重连
- 设置页 **Settings › Basalt**：配置服务地址（IP:端口 或完整 URL）与 API Key；API Key 保存在系统凭据管理器

## 安装

发布到 npm 后：

```sh
opencode plugin add opencode-basalt-monitor
```

或在 `opencode.json(c)` 的 `plugins` 数组中加入 `"opencode-basalt-monitor"`，重启 OpenCode Desktop，并在弹窗中允许插件启用。插件申请的能力：

- `network`：请求 Basalt 的 `/metrics`
- `secrets`：通过系统凭据管理器读写 API Key

## 使用

1. 在右侧边栏打开 **Basalt** 面板，或用命令 `/basalt` 切换显示
2. 打开 **Settings › Basalt**（或点面板右上角的设置图标）
3. **服务地址**：默认 `http://127.0.0.1:8686`，可写 `192.168.1.5:8686` 这类简写，自动补 `http://`
4. **API Key**：Basalt 的 Bearer Key，回车或失焦后保存并立即生效

## 环境要求

- OpenCode Desktop 2.6+（GUI plugin contract 1.22）
- Basalt 服务提供 `GET /metrics`，鉴权方式为 `Authorization: Bearer <key>`

## 开发

本地目录加载（`opencode.json(c)`）：

```jsonc
{
  "plugins": ["file:///F:/OpenCodeProject/opencode-basalt-monitor"]
}
```

- `gui/plugin.toml`：GUI 清单（`contract = "1.22"`，`capabilities = ["network", "secrets"]`）
- `gui/init.js`：CommonJS 窗口半入口（`plugin.defineWindow`）

## License

MIT
