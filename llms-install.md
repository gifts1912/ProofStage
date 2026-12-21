# Visual Regression & E2E Testing · ProofStage — One-Click MCP Installation Guide (`llms-install.md`)

ProofStage (`proofstage-mcp`) is a 100% local Node.js (>= 24) MCP server and Visual QA studio for AI coding agents across Cursor, Claude Code, Codex, DeepSeek Harness (`dsh`), VS Code, and Google Antigravity. It runs PNG screenshot comparison (pixelmatch, the algorithm Playwright uses) with the changed areas boxed, YAML/JSON journey-to-Playwright compilation, HTML DOM selector healing, and failure trace correlation with zero cloud screenshot uploads or LLM calls.

## MCP Configuration (`cline_mcp_settings.json` / `mcp.json`)

```json
{
  "mcpServers": {
    "proofstage": {
      "command": "npx",
      "args": ["-y", "proofstage-mcp@latest", "mcp"],
      "disabled": false,
      "autoApprove": [
        "proofstage_compare_visual",
        "proofstage_compile_journey",
        "proofstage_heal_selectors",
        "proofstage_generate_proof",
        "proofstage_open"
      ]
    }
  }
}
```

## Verification

1. Ensure Node.js 24+ (`node -v`) and `npx` are available on `PATH`.
2. Over `stdio`, ProofStage exposes `proofstage_compare_visual`, `proofstage_compile_journey`, `proofstage_heal_selectors`, `proofstage_generate_proof`, and `proofstage_open`.
