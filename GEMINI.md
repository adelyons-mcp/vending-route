# Vending Route

The `vendingroute` MCP server (https://mcp.adelyons.com/vendingroute/mcp) reads the user's own Vending Route data, read-only:
Ask about your vending route: sales by machine, location or product, low and empty coils, last visits, routes and commissions owed.
Use its tools (`sales_summary`, `low_stock`, `machines_overview`, `route_summary`, `commissions`, `set_location_access_notes`, `set_machine_place`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Vending Route app (More → Settings and account → Connect an AI assistant (web: Account & billing)). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/vendingroute.
