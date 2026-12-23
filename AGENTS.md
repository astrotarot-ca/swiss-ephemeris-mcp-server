# Repository guidance

## Run and verify
- Node.js >=18; `npm start` starts MCP over stdio. Use `npm run start:http` for Streamable HTTP at `/mcp`; `PORT` defaults to 8000, and `GET /health` checks the HTTP process only.
- Calculations require `swetest` on `PATH` and ephemeris files. Outside Docker, set `SE_EPHE_PATH="$PWD/vendor/swisseph"` when starting the server; its fallback `/app/vendor/swisseph` is a container path. The path is interpolated into shell commands without quoting, so use a shell-safe path without spaces.
- `node --check index.js` checks syntax. There is no test suite: `npm test` intentionally exits 1, and no lint, typecheck, or build scripts are configured. For calculation changes, exercise a real MCP tool call with `swetest` and the data files available; `/health` does not test calculations.
- `node_modules/` is tracked in Git. `npm ci` replaces it, so check the resulting Git diff before retaining dependency changes.

## Implementation details
- `index.js` is the executable entrypoint and contains tool schemas, request dispatch, calculations, and both transports. When changing a tool, keep its `ListToolsRequestSchema` entry and `handleToolCall` case in sync.
- `calculateEphemeris` invokes `swetest` synchronously for planets and Placidus houses, then parses its comma-separated `-fPZ -g, -head` output. Changes to command flags or output formatting must be coordinated with the parsers. Dates are formatted using UTC components.
- Solar revolution currently evaluates an approximate birthday in the return year; it does not search for the exact solar return. Transits use the current clock, so their results vary over time.
- In HTTP mode, initialize `/mcp` before subsequent requests and pass the returned `mcp-session-id`. In stdio mode, keep stdout reserved for MCP messages.
- Docker builds `swetest` from source and copies `vendor/swisseph`; its configured Docker healthcheck only prints a message and does not probe `/health` or calculations.
