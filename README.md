# Crow Browser

Browser automation bundle for [Crow](https://github.com/kh0pp/crow) — stealth browsing, form filling, and web scraping via Chrome DevTools Protocol with VNC viewing.

## Quick Start

```bash
# 1. Configure
cp .env.example .env
# Edit .env — set VNC password

# 2. Start the container
docker compose up -d

# 3. Watch in your browser
open http://localhost:6080/vnc.html
```

## MCP Tools

| Tool | Description |
|------|-------------|
| `crow_browser_launch` | Connect to browser via CDP |
| `crow_browser_status` | Health check |
| `crow_browser_navigate` | Go to URL with stealth |
| `crow_browser_screenshot` | Capture page or element |
| `crow_browser_fill_form` | Human-like form filling |
| `crow_browser_click` | Click with position randomization |
| `crow_browser_evaluate` | Run JavaScript in page |
| `crow_browser_wait_for_user` | Pause for human intervention |
| `crow_browser_save_session` | Persist cookies + storage |
| `crow_browser_load_session` | Restore saved session |
| `crow_browser_discover_selectors` | Find interactive elements |

## Architecture

- **Docker container**: Ubuntu 22.04 + Xvfb + x11vnc + noVNC + Playwright Chromium
- **MCP server**: Node.js, connects to container via CDP on port 9222
- **Stealth**: Masks automation fingerprints, human-like input simulation
- **VNC**: Web viewer on port 6080 (password required, localhost only)

## Security

- CDP (9222) and VNC (6080) bind to `127.0.0.1` only
- VNC password is required (set `CROW_BROWSER_VNC_PASSWORD`)
- Access from other machines requires SSH tunnel: `ssh -L 6080:127.0.0.1:6080 yourserver`

## License

MIT
