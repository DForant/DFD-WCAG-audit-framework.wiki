# Welcome to the DFD-WCAG-ADA-audit-framework wiki!

## Architecture & Execution Flow
```
Plaintext
[ Issue Labeled / Opened: "ai-task" ]
               │
               ▼
[ Step 1: Checkout Codebase & Install Dependencies ]
               │
               ▼
[ Step 2: Run agent-runner.mjs via Google AI Studio ]
    • Extracts Issue Title, Body & Repo Context
    • Prompts Gemini 1.5 Pro / Flash
    • Receives file diffs or updated files
    • Writes modifications directly to disk
               │
               ▼
[ Step 3: Run Local Validation Tests (npm test) ]
         │               │
      (Passes)        (Fails)
         │               ▼
         │        [ Post Failure Comment to Issue & Abort ]
         ▼
[ Step 4: Create Branch & Submit Pull Request ]
    • Uses peter-evans/create-pull-request
    • Links PR directly to Issue ("Closes #<id>")
```

## Roadmap

[Day 1: Engine Initialization] ──► [Day 2: Dogfooding & Tuning] ──► [Day 3: Reporting & Packaging]

### Day 1: Scaffolding & Engine Run
- [ ] Initialize project repo accessibility-audit-engine.   
- [ ] Install playwright and @axe-core/playwright.   
- [ ] Implement scanner.js with deterministic tag filtering (wcag2a, wcag2aa, wcag21a, wcag21aa).   
- [ ] Acceptance Criterion: Script executes headless against [https://example.com](https://example.com) and outputs valid audit-results.json.   

### Day 2: Dogfooding Client Zero (deanforantdesigns.com)
- [ ] Run scanner against deanforantdesigns.com.   
- [ ] Complete the 15-minute manual keyboard & contrast verification protocol:   
   - Keyboard navigation and focus order (no traps, visible :focus outlines).   
   - Contextual image alt text validation.   
   - Reflow and layout testing at 200% zoom.   
- [ ] Document all discovered issues and remediate the code directly in the portfolio repository.   
- [ ] Acceptance Criterion: Verify zero critical or serious automated violations remaining on deanforantdesigns.com.   

### Day 3: Automated Report Generation & Case Study Packaging
- [ ] Build the Markdown transformer script reporter.js.   
- [ ] Establish the LLM remediation synthesis prompt (root cause, user impact, before/after code).   
- [ ] Package the dogfooding audit results into a styled commercial case study deliverable.   
- [ ] Acceptance Criterion: Automated generation of REMEDIATION_REPORT.md containing an Executive Scorecard, Engineering Remediation Guide, and official Footer Accessibility Statement ready for commercial client delivery.   