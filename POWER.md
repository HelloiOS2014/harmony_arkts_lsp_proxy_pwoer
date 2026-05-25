---
name: "arkts-lsp"
displayName: "ArkTS LSP"
description: "HarmonyOS ArkTS language intelligence for Kiro, powered by DevEco Studio ace-server through MCP."
keywords:
  - "arkts"
  - "ets"
  - "harmonyos"
  - "arkui"
  - "deveco"
  - "openharmony"
author: "HelloiOS2014"
---

# ArkTS LSP

Use this power when working in HarmonyOS projects, especially when reading or
editing `.ets` files, ArkTS code, ArkUI components, `build-profile.json5`,
`module.json5`, or DevEco Studio project structure.

## Onboarding

Before relying on the tools, confirm the local environment can run them:

1. DevEco Studio is installed.
2. Node.js and `npx` are available.
3. If DevEco Studio is not in a default install location, `DEVECO_HOME` points
   to the DevEco Studio application directory.

The MCP server is configured in `mcp.json` under the server name `arkts-lsp`.
Kiro installs it with the power and starts it through:

```bash
npx -y --package arkts-lsp-proxy@latest arkts-lsp-mcp
```

## Tool Use

Prefer the `arkts-lsp` MCP tools before making semantic edits to ArkTS:

- Use project info to verify the HarmonyOS project root, module names, and
  target device metadata.
- Use document symbols and workspace symbols to orient yourself before broad
  edits.
- Use hover/type info, definition, references, and signature help when changing
  APIs, decorators, state variables, or component parameters.
- Use diagnostics after edits to catch ArkTS and DevEco language-server issues.

If the MCP server is unavailable, state that limitation and fall back to reading
project files directly.

## ArkTS Guardrails

Do not treat ArkTS as browser TypeScript. Avoid introducing browser DOM APIs,
Node-only APIs, broad `any` casts, or dynamic property access unless the project
already uses that pattern. Preserve ArkUI decorators, component lifecycle
patterns, state ownership, and module boundaries.

For additional workflow guidance, load `steering/arkts.md`.
