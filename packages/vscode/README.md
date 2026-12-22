# Visual Regression & E2E Testing · ProofStage

**Visual regression & E2E testing: screenshot diff with changed areas boxed, Playwright tests from plain steps, selector healing for broken locators, and why a test failed from its trace.zip or HAR. 100% local.**

ProofStage does its work on your computer with Node.js >= 24. Screenshots are never uploaded, and there is nothing native to compile.

## Features

- **Screenshot comparison**: Uses pixelmatch, the algorithm behind Playwright's `toHaveScreenshot`. Font smoothing is ignored, changed areas are boxed, and you can leave out areas such as clocks and ads.
- **Playwright tests from plain steps**: A few lines of YAML or JSON become a `.spec.ts` that uses `getByRole`, `getByLabel` and `getByTestId`.
- **Selector repair**: Finds the same element in the new HTML, more accurately when you also give the old HTML. Every suggestion matches exactly one element, and uncertain ones are marked.
- **Why a test failed**: Open Playwright's `trace.zip` or a HAR file to see which request, page error or console error broke which step, and get a PR report plus a brief for your coding agent.

## Commands

- **ProofStage: Open Visual QA & Regression Studio** (`proofstage.openStudio`)
- **ProofStage: Compile Active Journey to Playwright** (`proofstage.compileActiveJourney`)
- **ProofStage: Rate 5 Stars ⭐** (`proofstage.rateExtension`)

## Privacy & Pricing

- 100% local PNG diffing, journey compilation, and trace analysis; screenshots and HTML never leave your computer.
- Free without sign-in: unlimited screenshot comparison and failure analysis, 1 user journey, and selector repair on 1 page. More journeys and pages, and exporting the acceptance report, need Pro, a one-time purchase: ¥19.9 lifetime in mainland China (WeChat Pay) or $5 lifetime elsewhere (card), both with a 7-day full refund.
- Documentation: https://zhiyuanv.com/proofstage.html · Privacy Policy: https://zhiyuanv.com/software.html#proofstage-privacy
