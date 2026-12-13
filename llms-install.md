# Installing the M for Business MCP server (for AI agents such as Cline)

Nothing to clone, build or install: this is a hosted remote MCP server.

1. Add a remote MCP server:
   - name: `m-for-business`
   - URL: `https://socialevents.cz/api/mcp`
   - transport: Streamable HTTP (`"type": "streamableHttp"` in Cline, `"type": "http"` in most other clients)

   ```json
   {
     "mcpServers": {
       "m-for-business": { "type": "streamableHttp", "url": "https://socialevents.cz/api/mcp" }
     }
   }
   ```

2. Connect. The server answers `401` with `WWW-Authenticate: Bearer … resource_metadata=…`, so the client starts an
   OAuth 2.1 sign-in (dynamic client registration and PKCE, nothing to configure). The user signs in with their M account
   in the browser, picks the organizer to connect and presses **Allow**. Only an organizer's owner or admin can connect.
   Ask the user to do the sign-in; never ask them to paste a password into the chat.

3. Alternative without OAuth: an organizer API key (`mev_…`, from socialevents.cz/business → Dashboard → API keys) as
   the header `Authorization: Bearer <key>`. The user adds the key to the client's config themselves.

4. Check: `tools/list` returns 76 tools (`events_list`, `events_create`, `stats_overview`, …). Start with `whoami`.

No environment variables, no local process, no dependencies.
