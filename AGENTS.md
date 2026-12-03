# AGENTS.md

## Project
- Single-package TypeScript Cloudflare Worker; use Bun (`bun.lock`). Entrypoint: `src/index.ts` (`wrangler.jsonc` `main`).
- MCP server uses Durable Objects: `BanrepcoMCP` extends `McpAgent` and is bound as `MCP_OBJECT`.
- Preserve these exact MCP routes: `/mcp` is Streamable HTTP; `/sse` is legacy SSE; `/sse/message` is the SDK callback. No trailing slash or tool-specific URL.
- Tool registration is in `BanrepcoMCP.init()` in `src/index.ts`. Tools extend `BaseTool` (`src/tools/tool.interface.ts`); `start()` invokes `initTools()`.

## Troubleshooting MCPJam 404s
- A plain HTTP routing 404 usually means the requested path is wrong; use one of the exact MCP routes above.
- JSON-RPC `Session not found` means the session is stale; reinitialize the MCP connection.
- `Failed to fetch data: HTTP 404` inside a tool result means the MCP route worked, but the upstream request failed. Check `BAN_REP_CO_API_URL` and its literal `/inflation` or `/trm` path. Tool discovery does not call the upstream API.

## Configuration
- `BAN_REP_CO_API_URL` is required at runtime and passed to `HttpClient` in `src/index.ts`.
- For local Wrangler, use `.dev.vars`; `.env` is a fallback, and `.dev.vars` takes precedence when both exist. For production, set `wrangler secret put BAN_REP_CO_API_URL`.
- After changing Worker bindings or environment declarations in `wrangler.jsonc`, run `bun run cf-typegen` to update `worker-configuration.d.ts`.

## Commands and verification
- `bun run dev` (or `bun run start`), `bun run deploy`, `bun run type-check`, `bun run format`, `bun run lint:fix`, `bun run cf-typegen`.
- Functional MCP check: start the Worker, run `npx @mcpjam/inspector@latest`, then connect MCPJam to the Worker’s `/mcp` Streamable HTTP endpoint (or `/sse` for legacy SSE).
- There is no test suite or CI workflow. `bunx biome check src` currently reports existing issues; avoid unrelated formatting churn. Biome covers `src/**/*`, not generated `worker-configuration.d.ts`.

## Code map
- `src/tools/*.ts`: MCP tools; `src/schemas/*.ts`: shared Zod schemas.
- `src/utils/http-client.ts`: upstream API wrapper.
- `src/utils/progress.ts`: `sendProgress(extra, progress, total?, message?)`; safely no-ops without a progress token. Send via `extra.sendNotification`.
- `src/types.ts`: inferred inflation response types.
- Load the `durable-objects` skill for Durable Object or `src/index.ts` changes; use `wrangler` for Wrangler commands and `zod` when editing schemas. Check `bunx autoskills --help` for repo skill management.
