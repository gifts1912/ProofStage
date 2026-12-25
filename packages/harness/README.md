# Visual Regression & E2E Testing · ProofStage (`dsh-proofstage`)

Check UI changes inside DeepSeek Harness: compare screenshots, get Playwright tests from plain steps, repair broken selectors, and find out why a test failed. Everything runs on your computer.

- **Compare screenshots**: changed areas are boxed, font smoothing is ignored, and clocks or ads can be left out. The comparison is the one Playwright's `toHaveScreenshot` uses
- **Write tests**: a few lines of YAML become a Playwright test that finds buttons and fields by role, label and text
- **Repair selectors**: give the new page (and the old one if you have it); each suggestion matches exactly one element, and uncertain ones are marked
- **Find the cause**: open Playwright's `trace.zip` or a HAR file to see which request or page error broke which step
- **Report**: an acceptance report for reviewers and a fix brief for your coding agent
- Free without sign-in: unlimited screenshot comparison and failure analysis, 1 user journey, and selector repair on 1 page. More journeys and pages, and exporting the acceptance report, need Pro: ¥19.9 lifetime (7-day full refund) in mainland China or $5 lifetime (7-day full refund) elsewhere

Homepage: https://zhiyuanv.com/proofstage.html

To open it without a file, click “+” in the right sidebar and pick the **ProofStage** card.
