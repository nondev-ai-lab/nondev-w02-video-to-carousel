# Screenshot sources and privacy edits

Originals stay untouched in `downloads/2026-12-25-n8n-w04-w02/`.
Only the crops / masks below were made for this GitHub package (2026-12-25).

| File here | Original (`downloads/2026-12-25-n8n-w04-w02/`) | Edit |
|---|---|---|
| `01-n8n-execution-succeeded.png` | `w02-02-run1-exec18-succeeded-2026-12-25.png` | (1) Bottom UI bar cropped: height 945 → 920 (rows 920–944 removed). (2) The "Started by <avatar><name>" part of the status row (x 886–1260, y 136–206) filled with white – the source blur left the first letter of the account name visible. The trial-banner and account areas at the top-left / top-right were already blurred in the source image and stay blurred. |
| `02-google-doc-body.png` | `w02-03-run1-google-doc-body-2026-12-25.png` | The Google account avatar in the top-right corner (x 1860–1912, y 6–56) masked with the toolbar background colour (#F8FAFD). No email address appears anywhere in the image. The document text is the synthetic test transcript's output (no real client data). |

## What was re-checked before copying

- **Trial banner / account name:** on the n8n screenshot the trial strip and account area at the top-left and top-right are blurred. The bottom account row of the source screenshot is outside the kept crop.
- **"Started by":** the source image had a blur that started one letter too late (`H…` was readable); the whole name area is now a uniform white block.
- **Email addresses:** none visible in either kept screenshot.
- **Other test data visible:** the Google Doc title (`Carousel — Why AI invoice reminders got our clients to pay four days earlier`) and slide text come from the synthetic test transcript used for run #18, not from a real customer.

## Not used for the public repo

- `w02-01-executions-id18-19-succeeded-2026-12-25.png` – same leftover name letter as 01 and a duplicate view of the execution.
- `w02-04-fixture-content-queue-tab-header-2026-12-25.png` – empty-tab header screenshot (after the run) – the sheet rows are kept in the private evidence folder only.
