# Vending Route: Gemini CLI extension

Ask about your vending route: sales by machine, location or product, low and empty coils, last visits, routes and commissions owed.

Ask Gemini CLI about your own [Vending Route](https://mcp.adelyons.com/vendingroute) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/vending-route
```

## Connect

1. In the Vending Route app, open **More → Settings and account → Connect an AI assistant (web: Account & billing)** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth vendingroute`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `sales_summary`, `low_stock`, `machines_overview`, `route_summary`, `commissions`, `set_location_access_notes`, `set_machine_place`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/vendingroute/mcp`.
Step-by-step setup: https://mcp.adelyons.com/vendingroute#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
