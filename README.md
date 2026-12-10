# VPS Provider MCP server

Remote MCP server for [VPS Provider](https://vpsprovider.io): rent dedicated AMD and Intel servers and custom-sized VPS from your AI agent. Read the price list, size a server, create an order link and manage your servers. Billed by the month, 3 or 6 months, no setup fee, 14 datacenters worldwide.

- **Endpoint:** `https://vpsprovider.io/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration. Your client opens the VPS Provider login the first time; API tokens from the Console also work as `Authorization: Bearer vpsp_…`.
- **Registry:** `io.vpsprovider/vpsprovider` on the [official MCP Registry](https://registry.modelcontextprotocol.io)

This repository holds the connection files for Claude, Cursor, VS Code, Gemini CLI and other clients. The server itself runs on Cloudflare Workers.

## Connect

| Client | How |
|---|---|
| Claude (web, desktop) | Settings → Connectors → Add custom connector → `https://vpsprovider.io/mcp` |
| Claude Code | `claude mcp add --transport http vpsprovider https://vpsprovider.io/mcp` |
| Cursor | Install this repository as a plugin, or add `mcp.json` to `~/.cursor/mcp.json` |
| VS Code | Command palette → MCP: Add Server → HTTP → `https://vpsprovider.io/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/manuelsegnana-00/vpsprovider-mcp` |
| Codex, Windsurf, others | Any client that supports remote Streamable HTTP servers with OAuth |

Step-by-step guides with one-click buttons: <https://vpsprovider.io/render>

## Tools

The server uses **Code Mode**, the pattern described by Cloudflare in [Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp/). Instead of one tool per action, the agent gets a typed TypeScript API and writes a short function that calls it. Nine tools, about 1,800 tokens of definitions instead of about 3,900 for the 25 separate tools of the previous version.

| Tool | What it does | Annotation |
|---|---|---|
| `list_servers` | Every dedicated server for sale with specs and prices for 1, 3 and 6 months, locations, Linux images | read-only |
| `recommend_server` | Sizes a server for automated video rendering (FFmpeg, Remotion) or other CPU work | read-only |
| `create_order` | A link to the configurator with the server chosen. The user pays there; nothing is charged by the tool | read-only |
| `search` | TypeScript declarations of the `vps` API, filtered by keywords | read-only |
| `execute` | Runs an async JavaScript function that calls `vps.<method>()`, in a sandbox | write |
| `rebuild_server` | Wipes a server and installs a clean Linux | destructive |
| `set_firewall_rules` | Replaces all inbound firewall rules of a server | destructive |
| `cancel_server` | Stops the renewal of a server | destructive |
| `delete_ssh_key` | Removes a saved SSH key | destructive |

The `vps` API inside `execute` covers the account's servers and orders, power on/off, reboot, rescue, root password reset, reverse DNS, reading firewall rules, upgrade requests, renaming, the list of requests to the team, SSH keys and the free trial.

Example, in one `execute` call:

```js
async () => {
  const { servers } = await vps.listMyServers();
  const running = servers.filter((s) => s.status === "running");
  for (const s of running) await vps.rebootServer({ server_id: s.id });
  return running.map((s) => s.name ?? s.id);
}
```

### How the sandbox works

- The code runs in a fresh [Dynamic Worker](https://developers.cloudflare.com/dynamic-workers/) isolate with no network access (`globalOutbound: null`), no environment variables and no credentials.
- Its only way out is an RPC stub that receives the user and the token's permissions from the host. The generated code never sees the token.
- Limits per run: 2 seconds of CPU, 30 seconds in total, 50 API calls, 20,000 characters of code.
- Read-only API tokens cannot call write methods.
- Actions that cannot be undone (reinstall, cancel, firewall changes, SSH key deletion) are not reachable from code. They stay separate tools with `destructiveHint`, so the client asks the user to confirm first.

## What to expect

- Server actions (power, reboot, rescue, password, reinstall, reverse DNS, firewall, upgrade) are requests carried out by the VPS Provider team, not instant API calls. The account owner gets an email when each one is done.
- Passwords are never returned through MCP. They are shown only in the Console.
- No tool buys anything or charges a card. Orders and purchases happen on the VPS Provider payment page, by the user.

## Links

- Website: <https://vpsprovider.io>
- MCP setup page: <https://vpsprovider.io/render>
- Pricing: <https://vpsprovider.io/pricing>
- Privacy policy: <https://vpsprovider.io/privacy>
- Terms of service: <https://vpsprovider.io/terms>
- Support: support@vpsprovider.io

## License

The files in this repository are released under the MIT License. The VPS Provider service is subject to its [terms of service](https://vpsprovider.io/terms).

## Try it on Glama

[![VPS Provider MCP connector](https://glama.ai/mcp/connectors/io.vpsprovider/vpsprovider/badges/score.svg)](https://glama.ai/mcp/connectors/io.vpsprovider/vpsprovider)

The [Glama listing](https://glama.ai/mcp/connectors/io.vpsprovider/vpsprovider) shows the server's tools with their quality score and lets you test the endpoint online with the MCP Inspector before adding it to your client.
