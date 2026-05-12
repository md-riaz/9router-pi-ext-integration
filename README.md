# 9router Pi Extension

A seamless [Pi Coding Agent](https://github.com/earendil-works/pi/tree/main/packages/coding-agent) extension that brings [9router](https://github.com/decolua/9router) — the ultimate AI gateway — directly into your editor environment.

Connect to your local or remote 9router server, browse models, manage combos, check quotas, and intelligently route your Pi queries across 44+ LLM providers.

## Features

- 🔮 **Wizard-Based Setup**: Just run `/9router setup` inside Pi. No manual JSON editing needed.
- ⚡ **Pure HTTP Client**: Works securely and seamlessly whether your 9router server is running locally on `localhost:20128` or hosted on a remote VPS.
- 📊 **Real-time Routing Feedback**: Status bar dynamically shows which model *actually* served each response.
- 🔄 **Combo & Model Sync**: Instantly push all 9router combos and available models into Pi’s `Ctrl+P` model picker.
- 🛠️ **Diagnostics & Health**: Spot expired tokens, connection failures, or disconnected providers right when Pi starts.
- 📉 **Quota Management**: Live usage tracking mapped directly to 9router's global quota endpoints.

## Installation

```bash
pi install git:github.com/md-riaz/9router-pi-ext-integration
```

## Getting Started

1. **Start Pi:**
   ```bash
   pi
   ```
2. **Run Setup:** Once Pi starts, open the command palette and run:
   ```bash
   /9router setup
   ```
3. **Enter Credentials:** Enter your 9router Server URL and your API Key when prompted.
4. **Sync Models:** Run `/9router sync` to populate the `Ctrl+P` list with all your provider models and combos.

## Commands Reference

| Command | Description |
|---------|-------------|
| `/9router setup` | Launch interactive wizard to link Pi with your 9router gateway |
| `/9router` | Dashboard showing server health, active connections, and combos |
| `/9router combos` | View and edit your routing combos directly from Pi |
| `/9router providers` | Browse active providers, connection statuses, and node lists |
| `/9router health` | Run an automated diagnostic check for token expiry and broken models |
| `/9router limits` | View server-side API quotas and rate limit usage |
| `/9router sync` | Sync your Pi model picker with all healthy 9router instances |
| `/9router dashboard` | Get the direct link to your 9router web interface |

## Requirements

- [Pi Coding Agent](https://github.com/earendil-works/pi/tree/main/packages/coding-agent) v0.60.0+
- [9router](https://github.com/decolua/9router) v2.9.0+

## License

MIT
