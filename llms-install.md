# Installing the Ertori MCP server

Ertori is a hosted, remote MCP server. There is nothing to download, build or run locally.

- URL: `https://ertori.com/mcp`
- Transport: streamable HTTP
- Auth: OAuth 2.1 in the browser. Never ask the user for API keys or tokens.

## Steps

1. Add a remote server named `ertori` with the URL above to the client's MCP configuration, for example:

   ```json
   {
     "mcpServers": {
       "ertori": {
         "type": "http",
         "url": "https://ertori.com/mcp"
       }
     }
   }
   ```

2. Start the client's sign-in for the server. A browser page on ertori.com asks the user to allow read-only access.
3. If the user has no Ertori account, they create one at https://ertori.com and connect their sources there. The connector needs Ertori Pro.
4. Check it works: call `list_sources`, then `get_overview` with `period: "week"`.

Keys for App Store Connect, Google Play, Google Analytics and the other sources are entered on ertori.com, not in the chat.
