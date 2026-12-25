# n8n Video to Carousel — One Transcript → 7-Slide Social Carousel in Google Docs with Gemini

**A free n8n workflow template.** Paste one video transcript (2–15 minutes of speech), click Execute, and Google Gemini (`models/gemini-3.5-flash-lite`) writes a **7-slide carousel** for Instagram, LinkedIn and Threads: slide 1 is a hook, slides 2–6 make one point each (headline, body, visual), slide 7 is the call to action — plus a caption and up to eight hashtags. The workflow creates a review **Google Doc** in your Drive and adds a row to a **Content queue** Google Sheet with `Status: NEEDS REVIEW`. Nothing is posted anywhere.

No API keys or credentials are included — you connect your own Google Gemini, Google Docs and Google Sheets accounts.

| At a glance | |
|---|---|
| **Workflow file** | `W02-video-to-7-slide-carousel-free-v1.0.json` (n8n, v1.0) |
| **Trigger** | Manual — fill in the transcript and click Execute |
| **Apps** | Google Gemini · Google Docs · Google Sheets |
| **AI model** | `models/gemini-3.5-flash-lite` (Google Gemini API) |
| **Nodes** | 6 active nodes |
| **Setup time** | about 3 minutes (estimate — not timed) |
| **Validation** | Re-imported and live-run in n8n Cloud on 2026-12-25 (v1.0): **2 runs Succeeded — 7.027s / 6.678s · $0 · 429 not force-tested (retry 3×3s configured)** |
| **License** | MIT (see `LICENSE`) |

## The 7 slides it writes

| Slide | What it is |
|---|---|
| 1 | Hook — max 8 words, built on the most surprising concrete fact in the transcript |
| 2–6 | One point each: headline (≤ 8 words), body (≤ 25 words), visual note (what image or screenshot goes here) |
| 7 | Call to action (the one you gave it, or a question) |
| + | Caption (2–4 sentences, first person) and up to 8 hashtags |

The prompt tells the model to use only facts, numbers, names and quotes that appear in the transcript, to write plain English, and to avoid hype words (unlock, unleash, game-changer, supercharge, 10x, passive income…). It returns JSON: `slides[]`, `caption`, `hashtags`.

## How it works

`When you click Execute` → `Paste transcript here` → `Write the 7 slides` → `Format slides` → `Create review doc` → `Write slides into doc`, and from `Format slides` → `Log to content queue`

| Node | Type | What it does |
|---|---|---|
| `When you click Execute` | Manual Trigger (manualTrigger 1) | Runs the workflow when you click **Execute workflow**. Swap it for a Sheets trigger if you want to run from a queue. |
| `Paste transcript here` | Set (set 3.4) | Four text fields: `video_title`, `audience`, `cta`, `transcript`. Replace the placeholders with your own. |
| `Write the 7 slides` | Google Gemini (`@n8n/n8n-nodes-langchain.googleGemini` 1.2) | Calls `models/gemini-3.5-flash-lite` with the slide rules and your transcript; returns one JSON object. Retries 3 times, 3 seconds apart, on failure (e.g. HTTP 429), then stops. |
| `Format slides` | Code | Joins all parts of the Gemini reply, strips markdown fences, takes the first `{` to the last `}`, and parses the JSON. If the reply is not valid JSON (or has no slides), the node **stops with a clear error** — no Doc and no row are created. Keeps at most 7 slides and builds the review document text: `SLIDE 1 … SLIDE 7`, `CAPTION`, `HASHTAGS`, and a `CHECK BEFORE YOU POST` line. If fewer than 7 slides, a caption or hashtags are missing, it adds a `WARNINGS` block at the top of the Doc. |
| `Create review doc` | Google Docs (googleDocs 2, create) | Creates a Google Doc titled `Carousel — <video title>` in your Drive root. |
| `Write slides into doc` | Google Docs (googleDocs 2, update) | Inserts the full slide draft at the end of the Doc body. |
| `Log to content queue` | Google Sheets (googleSheets 4.5) | Appends one row to the `Content queue` tab of the spreadsheet you pick (placeholder `YOUR_GOOGLE_SHEET_ID`): Date, Title, Slides, Caption, Hashtags, Status = `NEEDS REVIEW`. |

It never posts to Instagram, LinkedIn, Threads or anywhere else, and never sends an email. You read the Doc, edit it, then post by hand.

## What you need

- **n8n** — tested on n8n Cloud. Node versions in the JSON: `manualTrigger 1`, `set 3.4`, `googleGemini (@n8n/n8n-nodes-langchain) 1.2`, `code 2`, `googleDocs 2`, `googleSheets 4.5`. A very old self-hosted n8n may not carry these node versions — update first. Self-hosted n8n was not tested.
- **Credentials** (you connect them in n8n): Google Gemini API key (from Google AI Studio), **Google Docs** (OAuth2), Google Sheets. If your existing Google credential was authorised only for Sheets, connect a Google Docs credential once and accept the Docs + Drive scopes on the consent screen.
- **A Google Sheet** named however you like, with a tab named exactly `Content queue` and this header row in row 1:

  ```
  Date | Title | Slides | Caption | Hashtags | Status
  ```

  The workflow writes `Date` as `YYYY-MM-DD` (in the workflow timezone), `Title` = the video title you typed, and `Status` = `NEEDS REVIEW` every time.
- **Your transcript** — 2–15 minutes of speech. YouTube: open the video → … → **Show transcript** → copy. You do not need a video file or a YouTube link.

## Quick start (about 3 minutes — estimate, not timed)

1. Download [`W02-video-to-7-slide-carousel-free-v1.0.json`](W02-video-to-7-slide-carousel-free-v1.0.json) from this repo.
2. In n8n: **Workflows → Create Workflow → ⋯ menu → Import from File** (or copy the JSON and paste it on an empty canvas).
3. Open every node that shows a warning and connect your credentials: **Google Gemini** on `Write the 7 slides`, **Google Docs** on `Create review doc` (the same Docs connection is used by `Write slides into doc`), **Google Sheets** on `Log to content queue`.
4. Open `Paste transcript here` and replace the four placeholders: `video_title`, `audience`, `cta`, `transcript`.
5. In `Log to content queue`, pick your spreadsheet and the `Content queue` tab (placeholder `YOUR_GOOGLE_SHEET_ID`). If the column list looks empty: pick the document and tab first, then **Values to Send → Actions → Refresh Column List**.
6. Click **Execute workflow**. Open the new Google Doc in your Drive root (`Carousel — <video title>`) and check the new row in `Content queue`.
7. Edit the Doc, then post by hand. The workflow itself does not publish anything.

## Validation and honest limits

> **Gemini free tier — privacy:** Google's unpaid Gemini API tier may use inputs/outputs to improve its products and may be reviewed by humans. Do not send sensitive or personal data (for example transcripts with private client or customer details) on the free tier.
>
> **EEA / Switzerland / UK notice:** Google's Gemini API terms restrict offering API clients to EEA, Switzerland, and UK users to the paid tier. If you are in those regions or deploy this for users there, review Google's current Gemini API terms and use a paid API key.

- **Import check:** the exact v1.0 JSON in this repo imported cleanly in n8n Cloud on 2026-12-25.
- **Live execution:** 2026-12-25 (KST) — the exact v1.0 JSON ran in n8n Cloud: **2 runs Succeeded — #18 7.027s (250-word transcript), #19 6.678s (a 57-character one-line note)**, `models/gemini-3.5-flash-lite`, $0.
- **What the runs showed:** run #18 wrote 7 slides (hook, 5 points, CTA), a caption and 6 hashtags, created the Google Doc `Carousel — Why AI invoice reminders got our clients to pay four days earlier` in the Drive root with the whole draft inserted, and added one `Content queue` row with `Status: NEEDS REVIEW`. Run #19 shows what happens with a very short input: the model **expanded** a one-line note into 7 slides, a caption and 7 hashtags — treat that as a draft, not as facts from your video.
- **Not tested:** a real HTTP 429 was not force-triggered — the Gemini node is set to retry 3 times, 3 seconds apart, and then stop the workflow. The invalid-JSON path in `Format slides` (it throws a clear error) was only reviewed in the code, not forced. Very long transcripts are cut by the model's context window — split long videos. The output is written in **English**; edit the prompt in `Write the 7 slides` for another language. Self-hosted n8n and long-running stability are untested. Free-tier rate limits and model availability can change.
- **Docs scope:** in the 2026-12-25 test a new Google Docs OAuth connection was needed (the Sheets credential did not include the Docs scope). The Doc is created in your Drive root (`folderId: default`); if you change that, pick a folder.
- **Cost in the test:** $0 — the Gemini API key came from Google AI Studio with no billing enabled. Check current Gemini API pricing and free-tier limits before you rely on it.

Exact validation line: `2026-12-25 2 live executions succeeded (v1.0, n8n Cloud) · models/gemini-3.5-flash-lite · 7.027s / 6.678s · $0 · 429 not force-tested (retry 3×3s configured)`

## Screenshots

![n8n execution — Succeeded in 7.027s, ID#18](screenshots/01-n8n-execution-succeeded.png)

![Google Doc created by run #18 — SLIDE 1 to SLIDE 5 visible](screenshots/02-google-doc-body.png)

These are from the `[TEST] W02-free-v1.0-2026-12-25` copy in n8n Cloud and the Google Doc created by run #18. Account name, trial strip, the "Started by" name and the Google avatar are blurred, masked or cropped out. The transcript and the carousel text are a synthetic test input, not a real client's content.

## FAQ

**Is this n8n carousel workflow free?**
Yes — the JSON in this repo is MIT-licensed and free to import and adapt. The optional $9 Quick-Start pack is a separate starter pack for the W01 morning-brief workflow (see below).

**Do I need OpenAI?**
No. This n8n workflow calls Google Gemini (`models/gemini-3.5-flash-lite`). No OpenAI key is needed.

**Does it post to Instagram, LinkedIn or Threads?**
No. It only writes a review Google Doc and a `Content queue` row (`NEEDS REVIEW`). You review and post yourself.

**Do I need the video file or a YouTube link?**
No. You paste the transcript (and a title, audience and CTA) into `Paste transcript here`.

**What language does it write in?**
The prompt says "Plain English". Change that line in `Write the 7 slides` to get another language.

**What if the transcript is very short?**
The model fills the 7-slide structure anyway (run #19: 57 characters → 7 slides). Check every fact against what you actually said. If the reply is short of 7 slides or misses the caption or hashtags, the workflow adds a `WARNINGS` block at the top of the Doc.

**What happens if Gemini returns something that is not JSON?**
`Format slides` stops with the error `The model reply was not valid JSON, so no Doc or row was created.` — nothing is created.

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

## Files in this repo

```
README.md                                        ← you are here
W02-video-to-7-slide-carousel-free-v1.0.json     ← import this into n8n (v1.0)
LICENSE                                          ← MIT
.gitignore
screenshots/
  01-n8n-execution-succeeded.png
  02-google-doc-body.png
  SOURCES.md                                     ← where each screenshot came from and what was masked
```

## License and disclaimer

MIT — see [`LICENSE`](LICENSE).

Not affiliated with, endorsed by or sponsored by n8n, Google, Gemini, Instagram, LinkedIn, Threads or Gumroad. Product names and trademarks belong to their owners. You use your own accounts and API keys and are responsible for usage costs and for each service's terms. Validation is limited to the live tests described above; no specific outcome is guaranteed. The slides, caption and hashtags are AI-generated drafts — check every fact, price and name against your source before you post.
