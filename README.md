# GRE Practice Centre

Full-length, timed GRE General Test practice in the current shorter format (since 22 September 2023), as a single web page.

**Use it online:** https://gre-practice-centre.vercel.app/ (also on [GitHub Pages](https://prans-code.github.io/gre-practice-centre/))

**Run it on your own computer:** download or clone this repository and open `index.html` in any browser. There is nothing to install. Without the account server, results are saved in your browser only.

## What it does

- Test-day procedure: practice agreement, general directions, the Analytical Writing essay first, then two Verbal and two Quantitative sections; no breaks; no returning to finished sections; Help, Mark, Review and a hide-able clock.
- Section-level adaptivity: your first section in each measure routes you to an easier, medium or harder second section.
- ETS-style scoring: every question counts equally; a conversion table per second-section tier gives an estimated 130–170 score with a likely range and ETS percentile.
- On-screen calculator following ETS's rules (order of operations, 8-digit display, memory, Transfer Display).
- Three full-length practice tests with no shared questions, written at 160+ difficulty, plus a **randomized test** that draws a fresh mix from all of them (passage and data sets stay together).
- One shared easier second section per measure, used only when the first section goes badly.
- **Practice by topic:** a separate bank of about 150 hard questions (8 Quant topics, 4 Verbal question types). Pick a topic, a mix, or the questions you got wrong, answer one at a time, and see the answer and explanation right away. An optional timer shows GRE pace without ending the question. Progress syncs to your account.
- Report or cancel scores at the end, score report with explanations, score history, and an untimed practice mode for tests you have finished.

## Accounts

Sign up with an email and password to keep your score history across devices; each account sees only its own results. You can also continue as a guest, which keeps history in this browser only, and import that history into an account later. If the account server can't be reached, results are saved in the browser and uploaded the next time you open the site.

Accounts use [Supabase](https://supabase.com) (free tier). Setup steps for a new project are in [docs/supabase-setup.md](docs/supabase-setup.md), and the table and access rules are in [supabase/schema.sql](supabase/schema.sql). The page holds only the publishable key; row-level security keeps each user to their own rows.

## Important

- All questions are **original practice material** written to ETS's published specifications. They are not ETS questions and are not copied or paraphrased from any prep book or course.
- Every question was answered by an independent solver without the key; disagreements were rewritten or dropped. Every Quant answer is also recomputed by a script at build time (`tools/checks/`).
- Scores are **estimates**. ETS does not publish its conversion tables for this format, and these questions have not been calibrated on real test takers. Treat estimates above about 160 as optimistic. ETS's free POWERPREP tests are the official benchmark.
- Percentiles and measurement error come from the ETS *GRE Guide to the Use of Scores 2026–27* (test takers 1 July 2022 – 30 June 2025).

## Project layout

| Path | What it is |
|---|---|
| `tests/test-NN.json` | One file per practice test: sections V1, V2M/V2H, Q1, Q2M/Q2H, the essay prompt, passages, tables and charts |
| `tests/shared-easy.json` | The easier second sections (V2E, Q2E) shared by all tests |
| `src/random.js` | Builds the randomized test from the fixed tests |
| `tests/practice.json` | The practice-by-topic question bank (never used in the tests) |
| `src/practice.js` | Picks practice questions and merges practice progress across devices |
| `tools/verify_quant.py`, `tools/checks/` | Independent answer checks for every Quant question, run by the build |
| `tools/check_draft.py` | Checks a draft set of new questions before it is merged into a test |
| `supabase/` | Database table and access rules for accounts |
| `src/app.html` | The app (engine and design) |
| `src/build.py` | Validates every test, shuffles verbal answer options with a fixed seed, adds the scoring tables, and writes the pages |
| `index.html` | Built page served by GitHub Pages |
| `GRE-Practice-Centre.html` | Same page, for offline use |
| `archive/v1` | The first single-test version |

## Rebuild after editing a test

```bash
python -I src/build.py
```

Add `--table` to print the score conversion table. The build stops with a list of problems if a test file breaks a rule (wrong section layout or difficulty mix, a question id or passage reused across tests, a Quant key its check disagrees with, explanations that mention option letters, and so on).

Self-tests:

```bash
python -I tools/test_build.py
node tools/test_random.js
node tools/test_practice.js
```

To add a test, write a new `tests/test-NN.json` plus a `tools/checks/tNN_quant.py` with one check per Quant question, then rebuild.

## Licence

All rights reserved, by Prangon Sarwar and Raiyan Razi Rahman. You may use the site and run an unmodified copy for your own practice, but not copy, change or redistribute the code or the questions. See [LICENSE](LICENSE). The practice questions are original material written for this project.
