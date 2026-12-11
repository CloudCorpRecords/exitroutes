# exitroutes

Senior-care referral exit routes, deadlines and unfilled request templates, rebuilt. exitroutes is a local forwarding client for the hosted MCP service at geezerkeeper.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_info`** — Return canonical public business identity, contact, pricing range, and privacy-boundary information (PUBLICMCP v0.3).
- **`get_services`** — Return the current free, $19 consumer, and $59 professional self-serve options.
- **`get_location`** — Return online delivery and U.S.
- **`lookup_duplicate_referral_deadline`** — Return source-maintained public duplicate-referral deadline and reporting-route facts for Caring.com or A Place for Mom, plus the current professional tracking fit.
- **`lookup_exit_route`** — Return a maintained stop-contact and privacy route for one supported senior-care referral network. Required: `sourceId`.
- **`get_unfilled_request_template`** — Return an unfilled template for a referral network or an identifiable provider. Required: `sourceId`, `recipientType`.
- **`choose_private_workflow`** — Choose the free, $19 consumer, or $59 professional option using only recipient count and intended use. Required: `recipientCount`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/exitroutes mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "exitroutes": {
      "command": "npx",
      "args": ["-y", "@reneturcios/exitroutes", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/exitroutes
docker run --rm ghcr.io/cloudcorprecords/exitroutes get_info '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
exitroutes get_info '{}'
exitroutes get_services '{}'
exitroutes --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `EXITROUTES_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://geezerkeeper.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so exitroutes sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `exitroutes error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
