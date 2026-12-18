# QA Bug Report Portfolio

A collection of bug reports I wrote while testing web and mobile applications. Each report follows one consistent template so that a developer can reproduce the problem without asking me a single question.

## What this repository shows

- Clear, specific bug titles (`[Area] what breaks + under what condition`)
- Steps to reproduce that a stranger can follow
- Honest severity, priority and reproducibility ratings
- Evidence (screenshots, videos) attached to every report
- Facts only: what I saw, not who is to blame

## Repository structure

```
qa-bug-report-portfolio/
├── README.md                 <- this file
└── reports/
    ├── Bug Template.md       <- template and quick guide, copy it for each bug
    ├── BUG-LOG.md            <- index of all reports
    ├── BUG-001.md            <- individual reports (added as I write them)
    └── evidence/             <- screenshots and videos, named BUG-001-screenshot.png etc.
```

## How I write a bug report

1. **Reproduce first.** I retry the bug several times so the *Reproducibility* field is honest (for example "3 of 5 attempts").
2. **One bug per report.** Related bugs are linked, not merged.
3. **Fill in the template.** Environment, preconditions, numbered steps, expected vs. actual result.
4. **Attach evidence** and link it from the report.
5. **Rate it.** Severity measures impact; priority is the business decision on how soon to fix it.

## Severity levels

| Severity | Meaning |
|----------|---------|
| Critical | Crash, data loss, or a core flow is completely blocked |
| Major | A main feature fails, but a workaround exists |
| Minor | A small functional or UI issue that does not block the user |
| Trivial | Cosmetic (typo, 1px misalignment) |

## Reports

See [`reports/BUG-LOG.md`](reports/BUG-LOG.md) for the full list.

## Using the template

Copy [`reports/Bug Template.md`](reports/Bug%20Template.md) to `reports/BUG-00X.md`, fill it in, and add a row to the bug log.
