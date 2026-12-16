---
name: proofstage
description: Structure visual regression checks, resilient Playwright user journeys (getByRole / getByLabel / getByTestId), DOM selector healing proposals, and failure trace root-cause reports for PR acceptance.
---

# Visual Regression & E2E Testing · ProofStage

ProofStage guides AI coding agents to verify UI changes systematically through perceptual visual regression checks, resilient Playwright user-journey specs, semantic selector repairs, and trace-correlated PR acceptance briefs.

## 1. Visual Regression Discipline

- Compare baseline and candidate screenshots using perceptual YIQ difference thresholds with anti-aliasing tolerance so sub-pixel font smoothing does not cause false positives.
- Cluster regression pixels into bounding boxes (`x, y, width, height`) and classify severity (`minor`, `moderate`, `critical`) before proposing layout or CSS fixes.

## 2. Resilient Playwright Journeys & Selector Healing

- Prefer user-facing semantic locators in Playwright specs: `page.getByRole(...)`, `page.getByLabel(...)`, `page.getByPlaceholder(...)`, and `page.getByTestId(...)` instead of brittle positional CSS chains (`nth-child`, deep `div > div`).
- When a UI refactor breaks a selector, inspect the updated DOM's `role`, `aria-label`, visible text, `placeholder`, `data-testid`, and `id` tokens before replacing it.

## 3. Trace Root-Cause & PR Acceptance Brief

- Correlate failing step time windows against `4xx/5xx` HTTP requests, `console.error` messages, and uncaught page errors so backend failures are never misdiagnosed as flaky selectors.
- Summarize verification results in `.proofstage/proof.md` and a concise `<proofstage_ticket>` remediation block.

## Documentation & Local Studio

Full documentation, interactive visual diff Studio, and IDE integrations: https://zhiyuanv.com/proofstage.html and https://github.com/gifts1912/ProofStage.
