# ArkTS Steering

## When This Applies

Apply this guidance when the workspace contains HarmonyOS or OpenHarmony code,
especially `.ets` files, ArkUI components, DevEco Studio project files, or
ArkTS build metadata.

## Preferred Workflow

1. Identify the project root before editing. HarmonyOS projects usually include
   `build-profile.json5`, `oh-package.json5`, and one or more modules.
2. Use the ArkTS MCP tools for language intelligence instead of guessing from
   TypeScript knowledge alone.
3. Inspect symbols and definitions before changing component APIs, decorators,
   state variables, or lifecycle code.
4. After edits, request diagnostics for the changed files.

## Coding Constraints

- Keep ArkUI decorators and component structure intact.
- Preserve `@Entry`, `@Component`, `@State`, `@Prop`, `@Link`, `@Provide`,
  `@Consume`, `@Builder`, and related ArkUI semantics.
- Avoid browser DOM APIs such as `document`, `window`, and HTML element types
  unless the project explicitly targets a web runtime.
- Avoid Node.js APIs in app-side ArkTS unless the module already uses them.
- Avoid broad `any`, unchecked casts, and dynamic property access unless needed
  to match existing project style.
- Prefer existing project helpers, module boundaries, naming, and formatting.

## Failure Handling

If DevEco Studio or `arkts-lsp-mcp` cannot start, explain the missing
requirement and continue with file-based analysis. Do not claim language-server
diagnostics are clean unless the MCP diagnostics tool actually ran.
