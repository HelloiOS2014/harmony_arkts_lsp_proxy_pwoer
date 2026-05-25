# ArkTS LSP Kiro Power

Kiro Power for HarmonyOS ArkTS projects. It gives Kiro access to DevEco
Studio's ArkTS language intelligence through the `arkts-lsp-proxy` MCP adapter.

## Requirements

- Kiro IDE 0.7 or newer.
- DevEco Studio installed.
- Node.js available on `PATH` for `npx`.
- Optional: set `DEVECO_HOME` if DevEco Studio is not installed in a default
  location.

## Install

In Kiro:

1. Open the Powers panel.
2. Choose **Add power from GitHub**.
3. Enter:

```text
https://github.com/HelloiOS2014/harmony_arkts_lsp_proxy_power
```

4. Install the power.

Kiro will read `POWER.md`, register the MCP server from `mcp.json`, and load the
ArkTS steering guidance when the conversation touches HarmonyOS, ArkTS, ArkUI,
DevEco, or `.ets` files.

## What It Runs

The power starts the MCP server from the published npm package:

```bash
npx -y --package arkts-lsp-proxy@latest arkts-lsp-mcp
```

The MCP server exposes project info, document symbols, workspace symbols,
hover/type info, definitions, references, signature help, and diagnostics for
ArkTS files.

## Repository Layout

```text
POWER.md
mcp.json
steering/
  arkts.md
```

## Upstream

The MCP implementation lives in:

https://github.com/HelloiOS2014/harmony_arkts_lsp_proxy
