# MCP Weather Sandbox

Minimal MCP (Model Context Protocol) weather server quickstart in TypeScript. Contains a small MCP server that fetches forecasts and alerts from the NWS API.

Quick setup & run (recommended)

1) Clone this repository.

   Replace <repo-url> with the URL of this repository (or your fork).

```bash
git clone <repo-url> mcp-weather-sandbox
cd mcp-weather-sandbox
```

2) Install the included MCP configuration so VS Code (or other tools that read `.vscode/mcp.json`) can start the local MCP server. This repository includes a ready-to-use `mcp.json` that points to the local, built server binary. Create the `.vscode` directory and install the file with the exact contents shown below:

```bash
mkdir -p .vscode
cat > .vscode/mcp.json <<'JSON'
{
  "servers": {
    "weather-server": {
      "type": "stdio",
      "command": "node",
      "args": ["/home/yogisotho/dev/mcp-weather-sandbox/weather-server-typescript/build/index.js"]
    }
  },
  "inputs": []
}
JSON
```

Note: the `args` path uses an absolute path recorded for the developer's environment. If you cloned the repository to a different location, update the path to point to the `build/index.js` file in your clone (for example: `$(pwd)/weather-server-typescript/build/index.js`).

3) Build and run the TypeScript MCP server:

```bash
cd weather-server-typescript
npm ci
npm run build
node build/index.js
```

Or use the repository helper script from the repo root (if present):

```bash
./run-weather-server.sh
```

Notes:

- This repo intentionally includes TypeScript source in `weather-server-typescript/src` and the compiled output in `weather-server-typescript/build` for easy running.
- If you prefer not to commit build output, remove `weather-server-typescript/build` from the repo and add it to `.gitignore`.
