# Claude Desktop DeepSeek Gateway

A tiny local Anthropic-compatible gateway for using DeepSeek V4 Pro / Flash from Claude Desktop Third-Party Provider setup.

It solves three practical compatibility issues:

- Claude Desktop expects Claude-like model IDs, such as `claude-sonnet-4-5`.
- DeepSeek expects native model IDs, such as `deepseek-v4-pro`.
- Some Claude Desktop requests include `system` messages or `thinking` fields in shapes that DeepSeek's Anthropic-compatible endpoint may reject.

## How It Works

```text
Claude Desktop
  -> http://127.0.0.1:8787/v1/messages
  -> model: claude-sonnet-4-5

Local gateway
  -> rewrites model to deepseek-v4-pro
  -> normalizes system/thinking fields
  -> forwards to https://api.deepseek.com/anthropic/v1/messages
```

Default model mapping:

| Claude Desktop model ID | DeepSeek model |
| --- | --- |
| `claude-sonnet-4-5` | `deepseek-v4-pro` |
| `claude-opus-4-5` | `deepseek-v4-pro` |
| `claude-haiku-4-5` | `deepseek-v4-flash` |

## Requirements

- Node.js 18 or newer
- A DeepSeek API key
- Claude Desktop with Third-Party Provider / Gateway setup

## Tested Environment

- OS: Windows
- Claude Desktop: Claude for Windows `1.9659.2 (390d6c)`
- Node.js: `v24.16.0`
- DeepSeek endpoint: `https://api.deepseek.com/anthropic`
- Date tested: 2026-05-29

## Start The Gateway

PowerShell:

```powershell
cd C:\path\to\claude-desktop-deepseek-gateway
$env:DEEPSEEK_API_KEY="sk-your-deepseek-key"
node .\deepseek-anthropic-gateway.js
```

Optional environment variables:

```powershell
$env:PORT="8787"
```

Only set `DEEPSEEK_MODEL` if you want to force every request to the same DeepSeek model:

```powershell
$env:DEEPSEEK_MODEL="deepseek-v4-flash"
```

`DEEPSEEK_MODEL` overrides all model mapping. For normal use, leave it unset so you can switch between Pro and Flash from Claude Desktop.

## Claude Desktop Setup

Open:

```text
Developer -> Configure Third-Party Inference...
```

In the Connection section, set:

```text
Connection: Gateway
Credential kind: Static API key
Gateway base URL: http://127.0.0.1:8787
Gateway API key: sk-local
Gateway auth scheme: bearer
```

The local `Gateway API key` value can be any non-empty placeholder because the gateway reads your real DeepSeek key from `DEEPSEEK_API_KEY`.

In the Models section, enable:

```text
Model discovery: enabled
```

If model discovery does not populate the list, add these manually:

```text
Model ID: claude-sonnet-4-5
Display name: deepseek-v4-pro
Offer 1M-context variant: off
```

```text
Model ID: claude-haiku-4-5
Display name: deepseek-v4-flash
Offer 1M-context variant: off
```

## Notes

- Keep the terminal running while using Claude Desktop. The gateway listens only on `127.0.0.1`, so it is local to your machine.
- Do not commit your real API key.
- If requests fail after changing the script, restart both the gateway and Claude Desktop.
- For a clean test, start a new Claude Desktop conversation instead of retrying an old failed one.

## Troubleshooting

If DeepSeek bills `deepseek-v4-pro` while you expected Flash, check the gateway logs. You should see lines like:

```text
2026-05-29T12:00:00.000Z 200 claude-haiku-4-5 -> deepseek-v4-flash
```

If all models route to the same DeepSeek model, make sure `DEEPSEEK_MODEL` is not set:

```powershell
Remove-Item Env:\DEEPSEEK_MODEL -ErrorAction SilentlyContinue
```

## License

MIT
