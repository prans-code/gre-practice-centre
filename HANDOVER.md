# Handover

What this project is, how it fits together and what to watch for. Last updated 29 December 2026.

## In one paragraph

Timed GRE practice as a single web page: three full tests, a randomized test, and a separate bank for practice by topic. The questions are JSON files. A Python script checks them and builds the page. Accounts are optional and use Supabase, a hosted database. The [README](README.md) describes the features and the file layout.

## Where things are

| Part | What it does |
|---|---|
| `tests/` | The questions: `test-01` to `test-03`, `shared-easy.json` and `practice.json` |
| `src/app.html` | The app: engine, design and the Supabase address |
| `src/random.js`, `src/practice.js` | The randomized test, and practice by topic |
| `src/build.py` | Checks every question file and writes the three built pages |
| `index.html`, `GRE-Practice-Centre.html`, `src/artifact.html` | The built pages: the site, the offline copy, and a copy for a private web link. Don't edit by hand: the next build overwrites them |
| `tools/checks/` | Works out every Quant answer again, separately from the answer key |
| `supabase/schema.sql` | The database table and its access rules |
| `docs/` | Supabase setup, how the questions were reviewed, and the original design notes |

## Making a change

1. Edit the sources in `src/` or `tests/`, not the built pages. `src/artifact.html` is a built page too.
2. Run `python -I src/build.py`. It stops with a list of problems if a question breaks a rule.
3. Run the self-tests: `python -I tools/test_build.py`, `node tools/test_random.js` and `node tools/test_practice.js`.
4. Commit the source and all three built pages together.

Vercel and GitHub Pages both publish from `main`, so anything merged goes live.

## Accounts

- The key in `src/app.html` is the publishable one and is meant to be public. The rules in `supabase/schema.sql` keep each person to their own rows. The secret key must never go in the page.
- The database does not update by itself. If `schema.sql` changes, run it in Supabase's SQL Editor.
- On the free plan, Supabase pauses a project after about a week without use. The site then works in guest mode until someone clicks **Restore project** in Supabase.

## Rules to keep

- Every question is original. Nothing is copied or paraphrased from ETS or a prep book.
- Every Quant question has its own check in `tools/checks/`, and the build fails if it disagrees with the key.
- Practice questions never appear in the tests.
- Scores are always shown as estimates.

## Known limits and open items

- No question has been tried on real test takers, so scores above about 160 are optimistic. The hard Verbal questions may be easier than the real ones: see [the content review](docs/content-review/README.md).
- Nothing runs the self-tests automatically on `main`. A workflow that does is ready on the branch `add-test-ci`, not merged.
