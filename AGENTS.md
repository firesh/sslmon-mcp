# Repository Guidelines

MCP server for SSL certificate checks and domain registration lookup.
GitHub: https://github.com/firesh/sslmon-mcp · npm: https://www.npmjs.com/package/sslmon-mcp

Tools: `get_domain_info` (RDAP first, WHOIS as fallback) and `get_ssl_cert_info` (`port` defaults to 443).

## Project Structure & Module Organization
- `src/index.ts`: MCP server (stdio + HTTP) and tools.
- `src/run.ts`: CLI entry (`--protocol http|stdio`, `--port 3000`).
- `src/tests/*.test.ts`: Node test files (compiled to `dist/tests`).
- `dist/`: TypeScript build output. Do not edit.
- Keep folders singular (e.g., `test`, `tool`, `service` if added).

## Build, Test, and Development Commands
- `npm run dev`: Start MCP server via tsx (stdio).
- `npm run build`: Compile TypeScript to `dist/` via `tsc`.
- `npm start`: Run built server from `dist/index.js` (stdio).
- `npm run test:dev`: Run tests from TS sources with tsx.
- `npm test`: Run compiled tests from `dist/tests/*.test.js`.
- HTTP mode (stateless): `node dist/run.js --protocol http --port 3000`.

## Coding Style & Naming Conventions
- TypeScript, ES modules, Node >= 18.
- Indentation: 2 spaces; keep lines focused and readable.
- JSON property names: lower camelCase (e.g., `validFrom`, `daysUntilExpiry`).
- Use singular names for directories and database tables (if applicable).
- No eslint/prettier config in repo—match existing style in `src/`.

## Testing Guidelines
- Framework: Node’s built-in `node:test` with `assert`.
- Location: `src/tests/`, name files `*.test.ts`.
- Run fast unit tests with `npm run test:dev`; use `npm test` after build.
- Prefer deterministic tests; skip network-dependent paths when flaky.

## Commit & Pull Request Guidelines
- Commits: one concise sentence; multiple changes separated by `; `.
  - Example: `add http mode in run.ts; update README usage`.
- PRs: clear description, linked issues, reproduction steps, and test notes.
- Include screenshots only if UI-related (not typical here).

## Security & Configuration Tips
- Network I/O: RDAP/WHOIS/HTTPS calls—handle timeouts and errors defensively.
- Do not commit secrets; environment variables are not required by default.
- When adding Go parts (if ever), prefer `gorm.io/gorm` and `github.com/labstack/echo/v4`.
