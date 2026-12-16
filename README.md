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
- **Try before you subscribe**: the built-in example in the Studio runs without Pro and without signing in, so you see the full visual diff, compiled Playwright spec, healed selectors and proof report first. Running it on your own screenshots, journeys and pages, and downloading, copying or saving results, need Pro.
- **Pro subscription with a 7-day free trial**: `compare`, `compile`, `heal` and `proof` (and the same tools through MCP, the Studio or an editor) need Pro. A first-time subscriber signs in, signs the WeChat Pay auto-renewal contract (or enters a card), and is not charged until the 7-day free trial ends; cancelling during the trial costs nothing. Cancel any time; access lasts to the end of the paid period. There is no trial without an account and no one-time purchase; earlier one-time purchases remain valid forever.
- **Price by edition**: ¥3.9 / month in the Chinese edition (WeChat Pay, renews monthly), $19.9 / year in the international edition (card, renews yearly). The edition, and so the language and the one price the Studio shows, follows the computer's time zone and system language; set `PROOFSTAGE_LOCALE=zh` or `en` to choose.

## Links

- Homepage: https://zhiyuanv.com/proofstage.html
- Pricing & All Products: https://zhiyuanv.com/software.html#proofstage
- Issues & Support: https://github.com/gifts1912/ProofStage/issues
- Privacy Policy: https://zhiyuanv.com/software.html#proofstage-privacy

---

## More Local-First Tools by Zhiyuan Vision

- **[AI Notes, Memo & Second Brain · NoteRecall](https://www.zhiyuanv.com/en/noterecall.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/NoteRecall)) — Native macOS, Windows & Linux desktop app + local `stdio` MCP server. Keep plain-text Markdown notes in `~/NoteRecall` and your own LLM API keys strictly in `~/.noterecall` (zero cloud upload, GDPR / UK-GDPR / PIPEDA / PDPA friendly), with confirm-before-filing capture, per-item TODO progress, and character-verified date-cited Q&A (`brew install --cask gifts1912/tap/noterecall`).
- **[Inkmap](https://www.zhiyuanv.com/en/inkmap.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/InkMap)) — Two-way editable Markdown mind map, logic chart & Mermaid visual canvas.
- **[ClaimDiff](https://www.zhiyuanv.com/en/claimdiff.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/ClaimDiff)) — Feature-grouped AI git diff verification & split-commit studio.
- **[WarmPass](https://www.zhiyuanv.com/en/warmpass.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/WarmPass)) — Cross-agent (<1,500-token) live coding session handoff across Cursor, Claude Code, Codex & Antigravity.

