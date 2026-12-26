# n8n Video to Carousel — One Transcript → 7-Slide Social Carousel in Google Docs with Gemini

**A free n8n workflow template.** Paste one video transcript (2–15 minutes of speech), click Execute, and Google Gemini (`models/gemini-3.5-flash-lite`) writes a **7-slide carousel** for Instagram, LinkedIn and Threads: slide 1 is a hook, slides 2–6 make one point each (headline, body, visual), slide 7 is the call to action — plus a caption and up to eight hashtags. Before any AI call the workflow checks your input and the Content queue, so a placeholder, a very short transcript or a title that is already queued stops with a clear message and creates nothing. The workflow then creates a review **Google Doc** in your Drive and adds a row to a **Content queue** Google Sheet with `Status: NEEDS REVIEW` (or `NEEDS FIX` when warnings were found). A failed call or an unparseable reply is logged as a `FAILED — CHECK REPLY` row instead of stopping silently. Nothing is posted anywhere.

No API keys or credentials are included — you connect your own Google Gemini, Google Docs and Google Sheets accounts.

> **Optional free starter pack ($0+):** The free MIT-licensed workflow works on its own. Optional free starter pack / templates bundle: [Free starter pack on Gumroad](https://nondevlab.gumroad.com/l/gkedam?utm_source=github_w02&utm_medium=readme&utm_campaign=jan2027) — W01 preview, the Approval Rule and a sample sheet.

| At a glance | |
|---|---|
| **Workflow file** | `W02-video-to-7-slide-carousel-free-v1.1.json` (n8n, v1.1) |
| **Trigger** | Manual — fill in the transcript and click Execute |
| **Apps** | Google Gemini · Google Docs · Google Sheets |
| **AI model** | `models/gemini-3.5-flash-lite` (Google Gemini API) |
| **Nodes** | 14 workflow nodes + 9 sticky notes on the canvas |
| **Setup time** | about 3 minutes (estimate — not timed) |
| **Validation** | Re-imported and live-run in n8n Cloud on 2026-12-27 (v1.1): **3 runs Succeeded · $0 · 429 not force-tested (retry 3×3s configured)** |
| **License** | MIT (see `LICENSE`) |

## The 7 slides it writes

| Slide | What it is |
|---|---|
| 1 | Hook — max 8 words, built on the most surprising concrete fact in the transcript |
| 2–6 | One point each: headline (≤ 8 words), body (≤ 25 words), visual note (what image or screenshot goes here) |
| 7 | Call to action (the one you gave it, or a question) |
| + | Caption (2–4 sentences, first person) and up to 8 hashtags |

The prompt tells the model to use only facts, numbers, names and quotes that appear in the transcript, to write short sentences in the language you set in the `language` field (default `English`), and to avoid hype words (unlock, unleash, game-changer, supercharge, revolutionize, seamless, elevate, empower, 10x, passive income…). It returns JSON: `slides[]`, `caption`, `hashtags`.

## How it works

```
When you click Execute → Paste transcript here → Load content queue → Check input and duplicates → Transcript ready and new?
  proceed          → Write the 7 slides → Format slides → Slides parsed?
                       yes → Create review doc → Write slides into doc
                             Log to content queue
                       no  → Prepare failure row → Log failure to content queue
  missing/duplicate → Stop — nothing created
  error (Gemini)    → Prepare failure row → Log failure to content queue
```

| Node | Type | What it does |
|---|---|---|
| `When you click Execute` | Manual Trigger (manualTrigger 1) | Runs the workflow when you click **Execute workflow**. Swap it for a Sheets trigger if you want to run from a queue. |
| `Paste transcript here` | Set (set 3.4) | Five text fields: `video_title`, `audience`, `cta`, `transcript` and `language` (default `English`). Replace the placeholders with your own. |
| `Load content queue` | Google Sheets (googleSheets 4.5) | Reads the `Content queue` tab once (`executeOnce`, always outputs an item even when the tab is empty) so the next node can spot a title that is already there. |
| `Check input and duplicates` | Code | Decides the route: `missing` if `video_title` is empty or still the placeholder, or if the transcript is under 200 characters (or still the placeholder); `duplicate` if a row with the same title (case-insensitive) is already in the Content queue; otherwise `proceed`. Also cuts the transcript to 12,000 characters and sets `truncated: yes/no`. Builds the plain-language message for `Stop — nothing created`. |
| `Transcript ready and new?` | IF (if 2.2) | True only when `route` is `proceed`. |
| `Stop — nothing created` | Set (set 3.4) | Ends the run with `status: NOTHING CREATED`, the route and a message (for example `The Content queue already has a row titled "…" (Status: NEEDS REVIEW). Rename or delete that row, or change the title, to run again.` or `Paste a transcript of at least 200 characters in "Paste transcript here" (found 21 characters), then click Execute again.`). No Gemini call, no Doc, no row. |
| `Write the 7 slides` | Google Gemini (`@n8n/n8n-nodes-langchain.googleGemini` 1.2) | Calls `models/gemini-3.5-flash-lite` with the slide rules, your `language` and your transcript; returns one JSON object (`slides[]`, `caption`, `hashtags`). Retries 3 times, 3 seconds apart, on failure (e.g. HTTP 429); if the call still fails, its error output goes to `Prepare failure row`. |
| `Format slides` | Code | Joins all parts of the Gemini reply, strips markdown fences, takes the first `{` to the last `}`, and parses the JSON safely. Never throws: a reply that is not valid JSON (or has no slides array) returns `ok: no` so the failure branch can log it. Collects warnings — fewer than 7 slides, missing caption, missing hashtags, hype words found (unlock, unleash, game-changer, supercharge, revolutionize, seamless, elevate, empower, 10x, passive income), or a transcript cut at 12,000 characters. Keeps at most 7 slides and builds the review document text: `SLIDE 1 … SLIDE 7`, `CAPTION`, `HASHTAGS`, a `WARNINGS` block at the top when there are warnings, and a `CHECK BEFORE YOU POST` line. |
| `Slides parsed?` | IF (if 2.2) | True when `ok` is `yes`. |
| `Create review doc` | Google Docs (googleDocs 2, create) | Creates a Google Doc titled `Carousel — <video title>` in your Drive root. |
| `Write slides into doc` | Google Docs (googleDocs 2, update) | Inserts the full slide draft at the end of the Doc body. |
| `Log to content queue` | Google Sheets (googleSheets 4.5) | Appends one row to the `Content queue` tab of the spreadsheet you pick (placeholder `YOUR_GOOGLE_SHEET_ID`): Date (`YYYY-MM-DD`), Title, Slides, Caption, Hashtags, Status = `NEEDS REVIEW`, or `NEEDS FIX` when `Format slides` listed any warning. |
| `Prepare failure row` | Code | Handles both a failed Gemini call (error output) and a reply that was not valid JSON: builds a `FAILED — CHECK REPLY` row with the reason and up to 1,200 characters of the raw reply excerpt in the Slides column. |
| `Log failure to content queue` | Google Sheets (googleSheets 4.5) | Appends that failure row to the same `Content queue` tab. |

It never posts to Instagram, LinkedIn, Threads or anywhere else, and never sends an email. You read the Doc, edit it, then post by hand.

## What you need

- **n8n** — tested on n8n Cloud. Node versions in the JSON: `manualTrigger 1`, `set 3.4`, `googleGemini (@n8n/n8n-nodes-langchain) 1.2`, `code 2`, `googleDocs 2`, `googleSheets 4.5`, `if 2.2`. A very old self-hosted n8n may not carry these node versions — update first. Self-hosted n8n was not tested.
- **Credentials** (you connect them in n8n): Google Gemini API key (from Google AI Studio), **Google Docs** (OAuth2), Google Sheets. If your existing Google credential was authorised only for Sheets, connect a Google Docs credential once and accept the Docs + Drive scopes on the consent screen.
- **A Google Sheet** named however you like, with a tab named exactly `Content queue` and this header row in row 1:

  ```
  Date | Title | Slides | Caption | Hashtags | Status
  ```

  The workflow writes `Date` as `YYYY-MM-DD` (in the workflow timezone), `Title` = the video title you typed, and `Status` = `NEEDS REVIEW` (clean run), `NEEDS FIX` (warnings) or `FAILED — CHECK REPLY` (failure row). The duplicate check compares titles against **every** row in the tab — including a `FAILED — CHECK REPLY` row — so if a run failed, rename or delete that row (or change the title) before running again.
- **Your transcript** — 2–15 minutes of speech, at least 200 characters. YouTube: open the video → … → **Show transcript** → copy. You do not need a video file or a YouTube link.

## Quick start (about 3 minutes — estimate, not timed)

1. Download [`W02-video-to-7-slide-carousel-free-v1.1.json`](W02-video-to-7-slide-carousel-free-v1.1.json) from this repo.
2. In n8n: **Workflows → Create Workflow → ⋯ menu → Import from File** (or copy the JSON and paste it on an empty canvas).
3. Open every node that shows a warning and connect your credentials: **Google Gemini** on `Write the 7 slides`, **Google Docs** on `Create review doc` (the same Docs connection is used by `Write slides into doc`), **Google Sheets** on `Load content queue`, `Log to content queue` and `Log failure to content queue`.
4. Open `Paste transcript here` and replace the placeholders: `video_title`, `audience`, `cta`, `transcript` — and set `language` (defaults to `English`).
5. Create the `Content queue` tab with the six header columns above. In all three Google Sheets nodes pick your spreadsheet and the `Content queue` tab (placeholder `YOUR_GOOGLE_SHEET_ID`). On both append nodes (`Log to content queue`, `Log failure to content queue`) use **Values to Send → Actions → Refresh Column List**.
6. Click **Execute workflow**. Open the new Google Doc in your Drive root (`Carousel — <video title>`) and check the new row in `Content queue`.
7. Edit the Doc, then post by hand. The workflow itself does not publish anything.

## Validation and honest limits

> **Gemini free tier — privacy:** Google's unpaid Gemini API tier may use inputs/outputs to improve its products and may be reviewed by humans. Do not send sensitive or personal data (for example transcripts with private client or customer details) on the free tier.
>
> **EEA / Switzerland / UK notice:** Google's Gemini API terms restrict offering API clients to EEA, Switzerland, and UK users to the paid tier. If you are in those regions or deploy this for users there, review Google's current Gemini API terms and use a paid API key.

- **Import check:** the exact v1.1 JSON in this repo imported cleanly in n8n Cloud on 2026-12-27.
- **Live execution:** 2026-12-27 (KST) — the exact v1.1 JSON ran in n8n Cloud (manual Execute): **3 runs Succeeded**, `models/gemini-3.5-flash-lite`, $0.
  - Run 1 — title `Three invoice reminder habits that got us paid faster`, 910-character transcript, `language: English`: created the Google Doc `Carousel — Three invoice reminder habits that got us paid faster` in the Drive root with `SLIDE 1 … SLIDE 7`, `CAPTION` and `HASHTAGS` written in, and appended one `Content queue` row with Status `NEEDS REVIEW`.
  - Run 2 — the same input again: `Check input and duplicates` returned `route: duplicate` → `Stop — nothing created` with the message `The Content queue already has a row titled "Three invoice reminder habits that got us paid faster" (Status: NEEDS REVIEW). Rename or delete that row, or change the title, to run again.` No Gemini call, no Doc, no row.
  - Run 3 — a 21-character transcript: `route: missing` → `Stop — nothing created` with the message `Paste a transcript of at least 200 characters in "Paste transcript here" (found 21 characters), then click Execute again.` No Gemini call, no Doc, no row.
- **Not tested:** a real HTTP 429 was not force-triggered — the Gemini node retries 3 times, 3 seconds apart and then goes to the error output (`Prepare failure row` → `FAILED — CHECK REPLY` row). That failure branch and the invalid-JSON path in `Format slides` were checked with a JavaScript logic test (38/38 checks across W04 and W02), not in a live failure run. The `NEEDS FIX` warnings (fewer than 7 slides, missing caption or hashtags, hype words, a transcript cut at 12,000 characters) were also checked by the logic test only. The output language field was live-tested with `English` only. Self-hosted n8n and long-running stability are untested. Free-tier rate limits and model availability can change.
- **Docs scope:** in the 2026-12-25 test a new Google Docs OAuth connection was needed (the Sheets credential did not include the Docs scope). The Doc is created in your Drive root (`folderId: default`); if you change that, pick a folder.
- **Cost in the test:** $0 — the Gemini API key came from Google AI Studio with no billing enabled. Check current Gemini API pricing and free-tier limits before you rely on it.
- **Before you rely on it:** run the workflow once with a real transcript and check the Doc and the `Content queue` row.

Exact validation line: `2026-12-27 3 live executions succeeded (v1.1, n8n Cloud) · models/gemini-3.5-flash-lite · $0 · 429 not force-tested (retry 3×3s configured)`

## Screenshots

![n8n execution — Succeeded in 7.027s, ID#18](screenshots/01-n8n-execution-succeeded.png)

![Google Doc created by run #18 — SLIDE 1 to SLIDE 5 visible](screenshots/02-google-doc-body.png)

These two screenshots were captured from the **2026-12-25 v1.0 test** (`[TEST] W02-free-v1.0-2026-12-25` copy in n8n Cloud and the Google Doc created by run #18), before the input check, duplicate skip, warnings and failure row were added in v1.1. The 2026-12-27 v1.1 runs are summarised under Validation and honest limits. Account name, trial strip, the "Started by" name and the Google avatar are blurred, masked or cropped out. The transcript and the carousel text are a synthetic test input, not a real client's content.

## FAQ

**Is this n8n carousel workflow free?**
Yes — the JSON in this repo is MIT-licensed and free to import and adapt. The optional $9 Quick-Start pack is a separate starter pack for the W01 morning-brief workflow (see below).

**Do I need OpenAI?**
No. This n8n workflow calls Google Gemini (`models/gemini-3.5-flash-lite`). No OpenAI key is needed.

**Does it post to Instagram, LinkedIn or Threads?**
No. It only writes a review Google Doc and a `Content queue` row (`NEEDS REVIEW` / `NEEDS FIX`). You review and post yourself.

**Do I need the video file or a YouTube link?**
No. You paste the transcript (plus a title, audience, CTA and language) into `Paste transcript here`.

**What language does it write in?**
The `language` field in `Paste transcript here` (default `English`). Change it (for example to `Korean`) and the prompt asks for all slides, caption and hashtags in that language. Only English has been live-tested.

**What if the transcript is very short?**
Under 200 characters (or still the placeholder), the run stops at `Stop — nothing created` with a message — Gemini is not called and nothing is created. A very long transcript (over 12,000 characters) is cut to 12,000 characters before sending; the Doc gets a warning and the queue Status becomes `NEEDS FIX`.

**How does it avoid making two Docs for the same video?**
Before calling Gemini, `Load content queue` reads the `Content queue` tab once and `Check input and duplicates` stops the run if a row with the same title (case-insensitive) already exists — no Gemini call, no Doc, no second row. To run it again for the same title, rename or delete the existing row (or change the title).

**What does `NEEDS FIX` mean?**
A reply that came back with fewer than 7 slides, a missing caption or hashtags, a hype word, or a transcript cut at 12,000 characters is still written to the Doc, but with a `WARNINGS` block at the top and Status `NEEDS FIX` in `Content queue`.

**What happens if Gemini returns something that is not JSON?**
`Format slides` does not throw: it returns `ok: no`, the run goes to `Prepare failure row` and `Log failure to content queue`, and a `FAILED — CHECK REPLY` row with the reason and a reply excerpt is added to `Content queue`. No Doc is created. The same row is written if the Gemini call fails after its 3 retries.

**Can I run it from a queue instead of clicking?**
Yes — swap `When you click Execute` for a Sheets trigger or another trigger; the rest of the chain does not depend on the trigger type.

## What's next — free templates and the $9 Quick-Start pack

| Free template | What it does | Where |
|---|---|---|
| W01 · Morning 5-line brief | Weekday 07:00: Google Calendar + unread Gmail + overdue rows → 5-line Gemini brief → Slack | [nondev-ai-lab/nondev-w01-morning-brief](https://github.com/nondev-ai-lab/nondev-w01-morning-brief) |
| W04 · Receipt & expense logger | Receipt email → Gemini → one Google Sheets `Expenses` row | [nondev-ai-lab/nondev-w04-receipt-expense-logger](https://github.com/nondev-ai-lab/nondev-w04-receipt-expense-logger) |
| **W02 · One video → 7-slide carousel** | Transcript → Gemini → review Google Doc + `Content queue` row | [this repo](https://github.com/nondev-ai-lab/nondev-w02-video-to-carousel) |

**The split, honestly:** free templates help you explore one workflow each — import it, change the placeholders, see how it runs. The **$9 Quick-Start AI Ops Pack** saves setup time for the W01 morning brief: the W01 workflow in both n8n and Make formats with a click-by-click guide, 8 starter prompts, the one-page Approval Rule, a 15-minute morning routine SOP, and the three Google Sheets tabs W01 expects (`Open items`, `Invoices`, `Action items`) — 15 files in total. W02 and W04 are **not** in the $9 pack; they stay free in these repos.

- **$9 Quick-Start AI Ops Pack:** [Get it on Gumroad](https://nondevlab.gumroad.com/l/nondev-quickstart?utm_source=github&utm_medium=readme&utm_campaign=w02_free)
- **Free sample ($0+)** — W01 preview, the Approval Rule and a sample sheet: [Get the free sample on Gumroad](https://nondevlab.gumroad.com/l/nondev-free-sample?utm_source=github&utm_medium=readme&utm_campaign=w02_free)

The paid pack is optional. This repository stands on its own.

## What should we automate next?

**What repetitive task should we automate next? Open an issue in 1 line.**

One line is enough — the task you repeat most and the tool it lives in (Gmail, Sheets, Slack…). It is the fastest way to say which free n8n template to build next.

Provided as is, with no support guaranteed. Never post receipts or API keys in public Issues.

## Files in this repo

```
README.md                                         ← you are here
W02-video-to-7-slide-carousel-free-v1.1.json      ← import this into n8n (v1.1)
LICENSE                                           ← MIT
.gitignore
screenshots/
  01-n8n-execution-succeeded.png                  ← from the 2026-12-25 v1.0 run
  02-google-doc-body.png                          ← from the 2026-12-25 v1.0 run
  SOURCES.md                                      ← where each screenshot came from and what was masked
```

## License and disclaimer

MIT — see [`LICENSE`](LICENSE).

Not affiliated with, endorsed by or sponsored by n8n, Google, Gemini, Instagram, LinkedIn, Threads or Gumroad. Product names and trademarks belong to their owners. You use your own accounts and API keys and are responsible for usage costs and for each service's terms. Validation is limited to the live tests described above; no specific outcome is guaranteed. The slides, caption and hashtags are AI-generated drafts — check every fact, price and name against your source before you post.
