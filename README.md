# Visual Regression & E2E Testing · ProofStage

[![gifts1912/ProofStage MCP server](https://glama.ai/mcp/servers/gifts1912/ProofStage/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/ProofStage)

> **Local visual regression diffing (pure-TS PNG perceptual YIQ + bounding boxes), Playwright user-journey compilation, DOM selector healing, and failure trace root-cause PR proofs — 100% locally.**

![ProofStage Demo](assets/demo-proofstage-en.gif)

## Features

When AI coding agents ship UI and full-stack changes, three QA gaps slow down PRs: unquantified visual regressions across screenshots, brittle CSS/positional E2E selectors that break on every refactor, and backend `5xx` HTTP errors misdiagnosed as flaky UI locators.

ProofStage runs 100% locally on Node.js >= 24 with zero cloud screenshot uploads, zero LLM calls, and zero native C++ addons:

- **Perceptual PNG YIQ Visual Diff (`proofstage_compare_visual`)**: Pure-TypeScript PNG encoder/decoder (`node:zlib` + all 5 scanline unfilter modes), NTSC YIQ perceptual delta with anti-aliasing tolerance, BFS connected-component bounding-box clustering (`regions[]`), and diff heatmap PNG generation.
- **Journey-to-Playwright Compiler (`proofstage_compile_journey`)**: Compiles declarative YAML/JSON user journeys into resilient Playwright `.spec.ts` tests preferring `getByRole`, `getByLabel`, `getByPlaceholder`, and `getByTestId`.
- **DOM Selector Healer (`proofstage_heal_selectors`)**: Matches broken CSS/test selectors against updated HTML DOM snippets using weighted role/label/text/`data-testid`/`id`/token similarity scoring.
- **Trace Root-Cause & PR Proof (`proofstage_generate_proof`)**: Correlates failing step timelines with `console.error`, uncaught page errors, and `4xx/5xx` network events to emit `.proofstage/proof.md` and `<proofstage_ticket>`.
- **Local Visual QA Studio (`proofstage_open`)**: Opens a `127.0.0.1` Studio with side-by-side screenshot diff overlays, 1-click zero-setup demo (`?demo=1`), and `<proofstage_ticket>` export.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-proofstage
```

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y proofstage-mcp@latest install --hosts claude-code
npx -y proofstage-mcp@latest install --hosts codex
npx -y proofstage-mcp@latest install --hosts cursor
npx -y proofstage-mcp@latest install --hosts antigravity
```

### VS Code / Cursor / Windsurf / TRAE

Install **Visual Regression & E2E Testing · ProofStage** (`inkmap.proofstage-vscode`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.proofstage-vscode) or [Open VSX](https://open-vsx.org/extension/inkmap/proofstage-vscode).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download [`proofstage-chatgpt-plugin.zip`](https://github.com/gifts1912/ProofStage/releases/latest/download/proofstage-chatgpt-plugin.zip) and upload it via **Add → Upload plugin archive**.
- **Codex CLI & GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/ProofStage
```

## Example

Compare screenshots, compile a YAML journey into Playwright, heal broken selectors against updated HTML, and generate a PR acceptance proof from the CLI:

```bash
npx -y proofstage-mcp@latest compare --baseline before.png --candidate after.png --json
npx -y proofstage-mcp@latest compile --journey journey.yaml
npx -y proofstage-mcp@latest heal --html new.html --selectors "#submit-btn,.btn-pay-old"
npx -y proofstage-mcp@latest proof --repo . --write   # uses shots/before.png + shots/after.png if present, or pass --baseline / --candidate
npx -y proofstage-mcp@latest serve --open
```

## Configuration

Add ProofStage directly to any MCP client (`mcp.json` / `.cursor/mcp.json` / `.mcp.json`):

```json
{
  "mcpServers": {
    "proofstage": {
      "command": "npx",
      "args": ["-y", "proofstage-mcp@latest", "mcp"]
    }
  }
}
```

Optional environment variables:

- `PROOFSTAGE_HOME`: Overrides local state directory (default `~/.proofstage`).
- `PROOFSTAGE_LOCALE`: Forces Studio and report language (`zh` or `en`).
- `PROOFSTAGE_NO_BROWSER=1`: Disables auto-opening the browser when `proofstage serve` starts.

## Pricing & Privacy

- **100% Local**: Zero screenshot uploads, zero cloud telemetry on test artifacts, zero native C++ addons.
- **Free for your first 5 projects**: no sign-in needed. Comparing, compiling, healing and reporting in the same project within two hours are one use. The built-in example in the Studio never counts and stays free.
- **Pro**: once the free uses are used up, new work needs Pro. ¥19.9 one-time lifetime in mainland China (WeChat Pay; the payment code is shown at once and Pro unlocks on payment) or $5 one-time lifetime elsewhere (card), both with a 7-day self-service full refund. Earlier purchases remain valid forever.
- **Price by edition**: ¥19.9 one-time lifetime (7-day full refund) in the Chinese edition (WeChat Pay), $5 one-time lifetime (7-day full refund) in the international edition (card). The edition, and so the language and the one price the Studio shows, follows the computer's time zone and system language; set `PROOFSTAGE_LOCALE=zh` or `en` to choose.

## Links

- Homepage: https://zhiyuanv.com/proofstage.html
- Pricing & All Products: https://zhiyuanv.com/software.html#proofstage
- Issues & Support: https://github.com/gifts1912/ProofStage/issues
- Privacy Policy: https://zhiyuanv.com/software.html#proofstage-privacy
