# Visual Regression & E2E Testing · ProofStage

**Visual regression & E2E testing: screenshot diff two PNGs with changed regions boxed, compile user journeys into Playwright test code, run selector healing on broken locators, and tie 4xx/5xx errors to steps in a PR report. 100% local.**

ProofStage runs 100% locally on Node.js >= 24 with zero cloud screenshot uploads or native C++ image dependencies.

## Features

- **Pure-TS PNG YIQ Visual Diff**: Decodes baseline & candidate PNGs (all 5 PNG scanline filters), computes NTSC YIQ perceptual pixel deltas with anti-aliasing tolerance, clusters regression regions into bounding boxes via BFS, and generates diff heatmaps.
- **Playwright Journey Compiler**: Compiles declarative YAML/JSON user journeys into resilient `.spec.ts` files preferring `getByRole`, `getByLabel`, and `getByTestId`.
- **DOM Selector Healer**: Scores broken CSS/test selectors against updated HTML snippets using role, label, text, `data-testid`, `id`, and token similarity.
- **Trace Root-Cause & PR Proof**: Correlates step timelines with `console.error`, `pageerror`, and `4xx/5xx` HTTP failures into `.proofstage/proof.md` and `<proofstage_ticket>`.

## Commands

- **ProofStage: Open Visual QA & Regression Studio** (`proofstage.openStudio`)
- **ProofStage: Compile Active Journey to Playwright** (`proofstage.compileActiveJourney`)
- **ProofStage: Rate 5 Stars ⭐** (`proofstage.rateExtension`)

## Privacy & Pricing

- 100% local PNG diffing, journey compilation, and trace analysis; screenshots and HTML never leave your computer.
- Pro is a subscription: ¥3.9 / month in mainland China (WeChat Pay auto-renewal) or $19.9 / year elsewhere (card). New subscribers get a 7-day free trial: sign in, sign the WeChat contract or enter a card, and nothing is charged until day 7. Cancel any time; access lasts to the end of the paid period. There is no one-time purchase; earlier one-time purchases remain valid forever.
- Documentation: https://zhiyuanv.com/proofstage.html · Privacy Policy: https://zhiyuanv.com/software.html#proofstage-privacy
