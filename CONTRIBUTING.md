# Working on the Content Snare MCP server

## Build

```bash
npm install
npm run build      # type-check, then bundle src/index.ts into dist/index.js
npm run typecheck  # type-check only
```

`dist/index.js` is committed and must be rebuilt before every commit that changes `src/`. It's a single esbuild bundle with every dependency inlined, so the Claude Code plugin, `npx github:...` and a plain `git clone` all run it with no `npm install`. That's also why everything is in `devDependencies`.

## Claude Desktop extension

```bash
npm run build:mcpb   # rebuilds dist/, then packs build/content-snare.mcpb
```

`scripts/build-mcpb.mjs` takes `mcpb/manifest.base.json`, sets the version from `package.json`, fills the tool list by asking the built server, adds `mcpb/icon.png`, validates and packs. `build/` is gitignored. The manifest sets `CONTENTSNARE_MCP_HOST=claude-desktop` so the server's setup steps point at Claude Desktop's extension settings.

## Releasing

1. Bump the version in `package.json`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json` and `VERSION` in `src/index.ts`.
2. `npm run build:mcpb`, then commit and push, including `dist/index.js`.
3. `gh release create vX.Y.Z build/content-snare.mcpb --title vX.Y.Z --notes "..."`. Keep the asset name `content-snare.mcpb`, because the README links to `releases/latest/download/content-snare.mcpb`.

## Layout

```
.claude-plugin/
  plugin.json        Claude Code plugin: MCP server definition and the masked api_token prompt
  marketplace.json   Makes this repo installable with /plugin marketplace add
mcpb/                Claude Desktop extension: base manifest and icon
scripts/             build-mcpb.mjs
src/index.ts         The whole server: token handling, setup command, API client, tools
dist/index.js        Bundled output (committed)
docs/                Partner API reference for create_request_with_fields
```

## How authentication works

The server uses a Content Snare personal access token (prefix `cs_pat_`), sent as `Authorization: Bearer <token>` to `https://api.contentsnare.com/partner_api/v1`.

It looks for the token on every tool call, in this order:

1. `CONTENTSNARE_API_TOKEN`. The Claude Code plugin and the Claude Desktop extension fill this from their sensitive `api_token` option. An unfilled `${user_config.api_token}` or `${VAR}` placeholder counts as unset. A value starting `__encrypted__` (a Claude Desktop bug on Windows) gets its own error message.
2. `~/.contentsnare/config.json`, written by `contentsnare-mcp setup`.

Reading it on every call means a token saved with `setup` works without restarting the server.

With no token the server still starts, and every tool returns setup steps for the AI client to walk the user through. The text never asks the user to paste the token into the chat.

For everyone except Claude Desktop extension users (who are sent to Settings > Extensions), the main step is a **connect page**. The server starts a one-off HTTP listener on `127.0.0.1` at a random port and a random 24-byte path, opens it in the browser once per run, and puts the link in the tool result. The user pastes the token there, the page checks it with `/me` and saves it to `~/.contentsnare/config.json`. The listener answers only to `127.0.0.1`/`localhost` Host headers, refuses cross-origin POSTs, sends a strict CSP, and closes after a successful save or 30 minutes. `setup` stays as the fallback for remote sessions, where the user's browser can't reach the server's `127.0.0.1`.

Set `CONTENTSNARE_NO_BROWSER=1` in tests so the server doesn't open browser tabs.

API errors are turned into instructions: 401 sends the user to rotate the token, 403 names the missing permission using the labels from the Personal Access Tokens page, and "Partner API is disabled" points to support.

## Testing against another environment

Set `CONTENTSNARE_API_URL` (for example `https://staging-api.example.com`) to send requests somewhere other than production. You need a token from that environment.

## Content Snare API notes

- Rate limits: 50 reads and 20 writes per 10 seconds. A 429 includes `Retry-After`.
- IDs are prefixed strings (`req_`, `acc_`, `pag_`, `sec_`, `fld_`).
- Pages are called tabs inside the API code, and pages in the API paths and the product.
- `pages_data` on `POST /requests` isn't in the OpenAPI spec. The schema lives in the API's `RequestPagesDataSchema`, and conditions are built per page by `Requests::FieldLogicCreator`. That's where the same-page and exact-option rules come from. `checkPagesData` in `src/index.ts` checks them before sending.
- Webhook event names come from the production OpenAPI spec (`swagger/v1/swagger.json` in the API repo).
