---
name: proofstage
description: Structure visual regression checks, resilient Playwright user journeys (getByRole / getByLabel / getByTestId), DOM selector healing proposals, and failure trace root-cause reports for PR acceptance.
---

# Visual Regression & E2E Testing · ProofStage

ProofStage guides AI coding agents to verify UI changes systematically through perceptual visual regression checks, resilient Playwright user-journey specs, semantic selector repairs, and trace-correlated PR acceptance briefs.

## 1. Visual Regression Discipline

- Compare baseline and candidate screenshots with an anti-aliasing-aware comparison (what Playwright's `toHaveScreenshot` does) so font smoothing does not cause false positives; leave out clocks, ads and avatars instead of raising the threshold.
- Cluster regression pixels into bounding boxes (`x, y, width, height`) and classify severity (`minor`, `moderate`, `critical`) before proposing layout or CSS fixes.

## 2. Resilient Playwright Journeys & Selector Healing

- Prefer user-facing semantic locators in Playwright specs: `page.getByRole(...)`, `page.getByLabel(...)`, `page.getByPlaceholder(...)`, and `page.getByTestId(...)` instead of brittle positional CSS chains (`nth-child`, deep `div > div`).
- When a UI refactor breaks a selector, inspect the updated DOM's `role`, `aria-label`, visible text, `placeholder`, `data-testid`, and `id` tokens before replacing it. Compare with the old DOM when it is available, and check that the new locator matches exactly one element.
- First check that the old selector really is broken: if it still matches one element, the test failed for another reason.

## 3. Trace Root-Cause & PR Acceptance Brief

- Correlate failing step time windows against `4xx/5xx` HTTP requests, `console.error` messages, and uncaught page errors so backend failures are never misdiagnosed as flaky selectors. A timed-out assertion usually has its cause in an earlier step: look back in Playwright's `trace.zip` for the last failed request or page error.
- Summarize verification results in `.proofstage/proof.md` and a concise `<proofstage_ticket>` remediation block.

## Documentation & Local Studio

Full documentation, interactive visual diff Studio, and IDE integrations: https://zhiyuanv.com/proofstage.html and https://github.com/gifts1912/ProofStage.
