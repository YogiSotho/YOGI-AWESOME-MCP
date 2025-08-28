# Running the MCP Weather Server (TypeScript)

This folder contains a minimal MCP (Model Context Protocol) server that communicates over stdio.

Quick steps to build and run locally:

1. Install Node.js 18+ (or Node 20/22) and npm.
2. Install dependencies:

```bash
npm ci
```

3. Build the project:

```bash
npm run build
```

4. Run the server (it speaks MCP over stdio):

```bash
node build/index.js
```

You should see the message `Weather MCP Server running on stdio` printed to stderr when it starts.

Notes:
- This server expects to be launched by an MCP host or bridge that speaks the MCP protocol over stdin/stdout. Running it directly will start the process but won't exercise tool calls unless connected to an MCP client.
- The package `bin` is configured as `weather -> ./build/index.js` for installing globally with npm if desired.

If you want, I can create a small test harness to send a single MCP request over stdio to call `get-forecast` or `get-alerts` for a quick functional test. Tell me which you'd prefer.
