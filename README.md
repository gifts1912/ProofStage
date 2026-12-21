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

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & Agent Task Manager · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — 程序员AI笔记与Agent任务管理·NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 31 plugins · 全部 31 个插件</summary>

- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[AIGC Check & AI Detector · AigcCheck](https://github.com/gifts1912/aigc-check-ai-detector-aigccheck)** — 论文AI率自查与论文改写 · AigcCheck
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg

</details>
<!-- related-plugins:end -->
