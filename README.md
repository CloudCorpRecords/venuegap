# venuegap

Venue profiles, live appointment and table availability, and booking links, rebuilt. venuegap is a local forwarding client for the hosted MCP service at gaplessly.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back. The start tools return short-lived links to the venue's own booking page; nothing is booked, reserved, or held through the tool, and any hold or booking happens only when the guest opens the link and completes it on the venue's page.

## The tools

- **`get_venue`** — Read a venue's public booking profile: what it is, where it is, what can be booked, and what time it is THERE right now. Required: `venue`.
- **`find_appointment_times`** — Free appointment times at one venue for one service, over up to two weeks. Required: `venue`, `serviceId`.
- **`find_table_times`** — Free table times at one restaurant or venue for one party size, over up to two weeks. Required: `venue`, `partySize`.
- **`start_appointment_booking`** — Turn a time from find_appointment_times into a link the guest taps to finish booking. Required: `venue`, `slotToken`, `serviceId`.
- **`start_table_booking`** — Turn a time from find_table_times into a link the guest taps to finish booking. Required: `venue`, `slotToken`, `partySize`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/venuegap mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "venuegap": {
      "command": "npx",
      "args": ["-y", "@reneturcios/venuegap", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/venuegap
docker run --rm ghcr.io/cloudcorprecords/venuegap get_venue '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
venuegap get_venue '{"venue":"test venue"}'
venuegap find_appointment_times '{"venue":"test venue","serviceId":"test serviceId"}'
venuegap --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `VENUEGAP_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://gaplessly.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so venuegap sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `venuegap error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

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
