# Claude Desktop DeepSeek 本地网关

这是一个很小的本地 Anthropic 兼容网关，用来让 Claude Desktop 的 Third-Party Provider / Gateway 接入 DeepSeek V4 Pro / Flash。

它主要解决三个兼容问题：

- Claude Desktop 要求模型 ID 看起来像 Claude 模型，例如 `claude-sonnet-4-5`。
- DeepSeek 实际需要原生模型 ID，例如 `deepseek-v4-pro`。
- Claude Desktop 的部分请求会带 `system` 消息或 `thinking` 字段，DeepSeek 的 Anthropic 兼容接口可能会拒绝这些格式。

## 工作原理

```text
Claude Desktop
  -> http://127.0.0.1:8787/v1/messages
  -> model: claude-sonnet-4-5

本地网关
  -> 把 model 改成 deepseek-v4-pro
  -> 清理 system/thinking 兼容问题
  -> 转发到 https://api.deepseek.com/anthropic/v1/messages
```

默认模型映射：

| Claude Desktop 模型 ID | DeepSeek 模型 |
| --- | --- |
| `claude-sonnet-4-5` | `deepseek-v4-pro` |
| `claude-opus-4-5` | `deepseek-v4-pro` |
| `claude-haiku-4-5` | `deepseek-v4-flash` |

## 环境要求

- Node.js 18 或更新版本
- DeepSeek API Key
- 已支持 Third-Party Provider / Gateway 的 Claude Desktop

## 测试环境

- 系统：Windows
- Claude Desktop：Claude for Windows `1.9659.2 (390d6c)`
- Node.js：`v24.16.0`
- DeepSeek endpoint：`https://api.deepseek.com/anthropic`
- 测试日期：2026-05-29

## 启动网关

PowerShell：

```powershell
cd C:\path\to\claude-desktop-deepseek-gateway
$env:DEEPSEEK_API_KEY="sk-你的DeepSeekKey"
node .\deepseek-anthropic-gateway.js
```

可选环境变量：

```powershell
$env:PORT="8787"
```

只有在你想强制所有请求都走同一个 DeepSeek 模型时，才需要设置 `DEEPSEEK_MODEL`：

```powershell
$env:DEEPSEEK_MODEL="deepseek-v4-flash"
```

注意：`DEEPSEEK_MODEL` 会覆盖所有模型映射。普通使用时不要设置它，这样才能在 Claude Desktop 里自由切换 Pro / Flash。

## Claude Desktop 配置

打开：

```text
Developer -> Configure Third-Party Inference...
```

在 Connection 区域填写：

```text
Connection: Gateway
Credential kind: Static API key
Gateway base URL: http://127.0.0.1:8787
Gateway API key: sk-local
Gateway auth scheme: bearer
```

这里的 `Gateway API key` 可以填任意非空占位值，例如 `sk-local`，因为真正的 DeepSeek Key 是网关从 `DEEPSEEK_API_KEY` 环境变量读取的。

在 Models 区域开启：

```text
Model discovery: 开启
```

如果自动发现模型失败，可以手动添加：

```text
Model ID: claude-sonnet-4-5
Display name: deepseek-v4-pro
Offer 1M-context variant: 关闭
```

```text
Model ID: claude-haiku-4-5
Display name: deepseek-v4-flash
Offer 1M-context variant: 关闭
```

## 注意事项

- 使用 Claude Desktop 时需要保持运行网关的 PowerShell 窗口不要关闭。
- 网关只监听 `127.0.0.1`，默认只有本机可以访问。
- 不要把真实 API Key 提交到 GitHub。
- 修改脚本后，建议同时重启网关和 Claude Desktop。
- 测试时建议新建一个 Claude Desktop 会话，不要在旧的失败会话里反复 Retry。

## 排查问题

如果你以为自己选了 Flash，但 DeepSeek 控制台仍然显示 Pro 计费，先看 PowerShell 里的网关日志：

```text
2026-05-29T12:00:00.000Z 200 claude-haiku-4-5 -> deepseek-v4-flash
```

如果所有模型都被路由到了同一个 DeepSeek 模型，检查是否设置了 `DEEPSEEK_MODEL`：

```powershell
Remove-Item Env:\DEEPSEEK_MODEL -ErrorAction SilentlyContinue
```

## 许可证

MIT
