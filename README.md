<p align="center">
  <img src="./logo.png" alt="popdesk" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🔔 Trigger Windows desktop notifications from anywhere via webhooks 🌐</strong>
  <!-- repo-tagline:end -->
</p>

PopDesk turns a webhook into a Windows desktop notification. A script or CI job can tell you when a build finishes without needing an open browser.

## Send a test notification

Use Windows with PowerShell, Python 3.10 or later, uv and an ngrok account. The built-in tunnel exposes the server publicly. Keep both tokens private.

```powershell
git clone https://github.com/tsilva/popdesk.git
cd popdesk
uv sync --config-file uv.toml --frozen --all-groups
Copy-Item .env.example .env
```

Set `WEBHOOK_AUTH_TOKEN` and `NGROK_AUTH_TOKEN` in the local `.env` before starting. Existing environment values take precedence. You can also set `WEBHOOK_PORT` and `NGROK_DOMAIN`.

```powershell
uv run python main.py
```

Check the printed local URL with `GET /`. The health check requires no token. To display a notification, use the printed example to send an authenticated `POST /` with a JSON `title` and `message`. Supply the bearer token privately. A Windows toast should appear.

[Payload defaults, separate tunnels and development checks](docs/guide.md)

## License

[MIT](LICENSE)
