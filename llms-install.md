# CoreHu GPU Cloud — Cline installation

CoreHu is a hosted remote MCP server. Do not clone a server implementation, run an installer, or create local secrets. This repository contains public client configuration only.

## Recommended account connection

1. In Cline, open **MCP Servers → Remote Servers**.
2. Set **Server Name** to `corehu`.
3. Set **Server URL** to `https://corehu.com/api/mcp/account`.
4. Select **Streamable HTTP** and click **Add Server**.
5. When Cline offers OAuth authorization, complete the CoreHu sign-in in the browser. CoreHu supports OAuth 2.1 with PKCE and dynamic client registration; no API token belongs in the settings file.
6. Confirm that CoreHu's tools are available. A safe first request is: `What are the current CoreHu GPU prices?`

For manual settings, merge the contents of `examples/cline-mcp-settings.json` into Cline's MCP settings. The Cline CLI also provides `cline mcp` for adding the remote server and authorizing OAuth.

## Read-only catalog without sign-in

Use `https://corehu.com/api/mcp` with the same `streamableHttp` transport. This endpoint exposes public prices, availability, offers, recommendations, cost estimates and setup recipes without an account. It does not expose account, rental or machine-management tools.

## Safety

Keep `autoApprove` empty. Review every tool call. Renting and terminating machines require explicit two-step confirmation. CoreHu cannot add funds, make payments or read private SSH keys through MCP.

Documentation: https://corehu.com/developers/mcp
Support: info@corehu.com
