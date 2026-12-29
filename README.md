<p><img src="brand/brad-mark.svg" alt="BRAD logo" width="72"></p>

# BRAD — Turning chaos into calm

![BRAD, the archivist: turning chaos into calm](brand/brad-chaos-to-calm.webp)

**[askbrad.app](https://askbrad.app)** · a product of PrizeWerkz LLC

BRAD (Behavioral Record Analysis & Documentation) is a records organizer for co-parents. Bring your co-parenting app export, emails, texts and documents. BRAD puts every message on one timeline, answers your questions from your own records with the source shown, writes plain summaries of what happened, and helps you draft calm replies.

Not a lawyer, not legal advice. You drive.

> This repository holds **no source code**. It's the public home for BRAD's overview, release notes and screenshots. The product is live at [askbrad.app](https://askbrad.app).

## What it does
- **One timeline:** co-parenting app exports, email, texts, PDFs and photos (with text recognition), merged and de-duplicated into one dated record.
- **Answers with the source shown:** ask a question in plain words; every answer points to the record it came from, and quotes are checked against the original before you see them.
- **Plain summaries:** what happened each month, in counts and dates, not opinions.
- **Calm replies:** help drafting a response that sticks to the facts.
- **Quick capture:** something happens while you're out; make a note and it lands in the record.

## How it's built
- Python, FastAPI, PostgreSQL with pgvector, Redis, background workers.
- **Each family's data is walled off** at the database level (row-level security), with tests that try to cross the wall.
- **Every AI call checks the family's spend limit first;** an answer that can't be checked against its source isn't shown as fact.
- **Quality gates:** 189 versioned schema migrations, over 10,000 automated tests, and CI that blocks on unit tests, coverage and an integration suite against a real PostgreSQL database built from every migration.

## Screenshots
Real screens, invented family. Every screenshot comes from BRAD's demo household; no real records are ever shown.

| Add to your record | One timeline |
|---|---|
| <img src="screenshots/step-3-light.webp" alt="Add to your record: quick capture and document upload" width="320"> | <img src="screenshots/step-4-light.webp" alt="Timeline: every message and document on one dated record" width="320"> |
| **Home: this week at a glance** | **Help with a calm reply** |
| <img src="screenshots/step-5-light.webp" alt="Home: this week, coming up, and to-dos" width="320"> | <img src="screenshots/step-8-light.webp" alt="Message: drafting a calm reply" width="320"> |

## Release notes
See [CHANGELOG.md](CHANGELOG.md).

## Contact
Get access, pricing and the 1-minute tour at [askbrad.app](https://askbrad.app).

## Rights
© 2026 PrizeWerkz LLC. All rights reserved.

BRAD™, askbrad.app, the BRAD logo, the archivist character and every image and screenshot in this repository belong to PrizeWerkz LLC. They are shown here for reference only and are **not licensed for reuse, copying or modification**. This repository has no open-source license on purpose.
