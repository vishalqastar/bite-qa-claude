---
name: run-chrome-devtools-mcp
description: Run, start, build, test, or verify chrome-devtools-mcp. Use this skill when asked to run the server, check which tools it exposes, smoke-test the MCP server, or confirm a code change works.
---

`chrome-devtools-mcp` is a stdio MCP server that exposes Chrome DevTools capabilities (navigation, screenshots, network inspection, performance tracing, heap snapshots) to AI agents. It has no GUI — you interact with it by sending JSON-RPC 2.0 messages over stdin/stdout. The driver at `.claude/skills/run-chrome-devtools-mcp/driver.mjs` does exactly that: start the server, initialize the MCP session, call `tools/list`, print results, and exit.

## Prerequisites

- Node.js 20.19+ (check: `node --version`)
- Chrome stable installed at `/Applications/Google Chrome.app` (macOS default)
- npm dependencies installed: `npm install --cache /tmp/npm-cache`

The npm cache at `~/.npm` may have root-owned files. If `npm install` fails with EACCES, run:
```
sudo chown -R 501:20 "$HOME/.npm"
```

## Build

```bash
npm run build
```

Compiles TypeScript to `build/`. Takes ~5 s. Output binary: `build/src/bin/chrome-devtools-mcp.js`.

## Run (agent path)

The driver starts the server, negotiates the MCP handshake, and lists all exposed tools without launching Chrome:

```bash
node .claude/skills/run-chrome-devtools-mcp/driver.mjs
```

Expected output (full mode — 29 tools):
```
Server name   : chrome_devtools
MCP version   : 2024-11-05
Tools exposed : 29
Tool names    :
  - click
  - navigate_page
  - take_screenshot
  ... (26 more)
```

Slim mode (3 tools — navigate, evaluate, screenshot only):
```bash
node .claude/skills/run-chrome-devtools-mcp/driver.mjs --slim
```

Any extra args are forwarded to the server binary (e.g. `--headless`, `--channel=canary`).

To verify a specific tool exists after a code change:
```bash
node .claude/skills/run-chrome-devtools-mcp/driver.mjs | grep "my_new_tool"
```

## Run (human path)

```bash
npm start
```

Builds and starts the server, listening on stdin for MCP clients. Connect via your MCP client config (Claude Code, VS Code, Cursor, etc.). Add to Claude Code:

```bash
claude mcp add chrome-devtools --scope user -- node /Users/admin/Desktop/MCP/chrome-devtools-mcp/build/src/bin/chrome-devtools-mcp.js
```

## Test suite

```bash
npm test
```

Requires Chrome. Runs integration tests in `tests/` via `scripts/test.mjs`. Takes 1–3 minutes.

## Gotchas

- **stderr warnings are noise.** The server prints update notices, privacy disclaimers, and "turning off usage statistics" to stderr on every start. The `CI=1` env var suppresses usage-stat collection but not the other banners. The driver passes `--no-usage-statistics` and sets `CI=1`; stderr goes to `inherit` so warnings are visible but don't pollute the JSON-RPC stdout stream.
- **npm install needs alternate cache.** `~/.npm` may be root-owned from a previous `sudo npm install -g`. Use `npm install --cache /tmp/npm-cache` to bypass.
- **Server does not launch Chrome on `initialize`.** Chrome only launches when a tool that needs a browser is actually called (e.g. `navigate_page`). The smoke driver never triggers Chrome launch.
- **tools/list returns 29 tools in full mode, 3 in --slim.** The slim set is `navigate`, `evaluate`, `screenshot` — named differently from their full-mode equivalents (`navigate_page`, `evaluate_script`, `take_screenshot`).
- **MCP messages are newline-delimited JSON on stdout.** Any non-JSON lines (like warnings that leak to stdout) would break a naive parser. This server keeps warnings on stderr only.

## Troubleshooting

**`Error: Cannot find module '.../build/src/bin/chrome-devtools-mcp.js'`**
→ Run `npm run build` first.

**`npm install` fails with EACCES / errno -13**
→ `sudo chown -R 501:20 "$HOME/.npm"` then retry, or use `npm install --cache /tmp/npm-cache`.

**Driver hangs / Timeout waiting for response**
→ The server wrote something non-JSON to stdout (rare). Run with `DEBUG=mcp:*` to see raw traffic: `DEBUG=mcp:* node .claude/skills/run-chrome-devtools-mcp/driver.mjs`.

**`Update available: 1.4.0 -> 1.5.0`** printed to stderr
→ Informational only. Suppress with `CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS=1` env var.
