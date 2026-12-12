# Scan and evaluate: the workflow

Run these steps in order, from checking the boards to following up on applications. Each step says what
to look for and when to go back a step. For every command and flag, see [docs/SCRIPTS.md](docs/SCRIPTS.md).
For a map of the main scripts and data files, see [modes/_files.md](modes/_files.md).

```
0 Setup → 1 Validate → 2 Verify boards → 3 Dry-run scan → 4 Tune filter ─┐
                              ↑                      ↑                    │
                              └── fix boards         └────────────────────┘ until the dry run looks right
→ 5 Scan → 6 Rank → 7 Triage → 8 Evaluate → 9 Decide → 10 Apply → 11 Follow up
```

Steps 0–6 run in a terminal. Steps 7, 8 and 10 run in a Claude Code session in this folder.

---

## 0. Setup

```sh
cd ~/repos/career-ops
nvm use 22          # career-ops requires ^22.13.0 || >=23.4.0; Node 20 fails
node -v             # v22.x
```

- Any script prints its usage with `--help` and does nothing else: `node scan.mjs --help`.
  For npm scripts: `npm run scan -- --help`.
- Use the full filename, including `.mjs`. Without it, Node fails with "module not found"
  (`requireStack: []`).
- Before editing `portals.yml`, back it up:
  `cp portals.yml portals.yml.bak-$(date +%Y%m%d-%H%M%S)`. It's a personal, git-ignored file.

## 1. Validate the config

```sh
node validate-portals.mjs
```

**Look for:** 0 errors. Fix any error it names before going on.

## 2. Verify the boards

```sh
node verify-portals.mjs
```

| Status | Meaning | What to do |
|---|---|---|
| ✅ live | The board answers and lists jobs | Nothing |
| 🟡 live but empty | The board answers with 0 jobs | Leave it, or set `enabled: false` |
| ❌ slug not found (404) | The company moved to another ATS | Find the new board (below) |
| ➖ no provider matched | No parser recognizes the entry | Set a `careers_url` a provider detects, `enabled: false`, or `scan_method: websearch` (AI scan only) |

**Fix 404s with `discover-ats.mjs`.** Run alone it does nothing. Give it names, or a YAML list:

```sh
node discover-ats.mjs GetYourGuide Wayve
node discover-ats.mjs --in companies.yml --summary
```

```yaml
# companies.yml
companies:
  - name: GetYourGuide
  - name: Runway
    slug: runwayml          # optional explicit slug
  - name: NVIDIA
    workday: https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite   # Workday needs a URL hint
```

- It only previews. `--write` adds new entries only and skips companies already in `portals.yml`, so
  fix a broken entry by editing its `careers_url` by hand.
- Open any board flagged "small board, verify ownership". It can belong to another company with the
  same name.
- Workday can rate-limit the check (HTTP 429). Retry a few minutes later.

**Then:** run step 1 and step 2 again until they're clean.

## 3. Dry-run the scan

```sh
node scan.mjs --dry-run                      # all enabled companies
node scan.mjs --company Apple --dry-run      # one company
```

Writes nothing. **Look for:**
- **The would-add count.** Hundreds of rows means the title filter is too loose. Go to step 4.
- **The titles.** Are most of them roles you'd apply for?
- **Warnings:** boards that failed (back to step 2), entries skipped, page limits reached.

## 4. Tune the title filter (if the dry run is noisy)

```sh
node filter-audit.mjs
```

| It reports | Meaning |
|---|---|
| dead | Keywords that never matched |
| redundant | Keywords covered by a broader one |
| noisy, by `unique` | Offers that got in only because of that keyword. The big numbers are your problem keywords. |

It replays only offers the current filter already let in. A keyword you just added can show as dead
until the next scan.

Edit `title_filter` in `portals.yml`, keeping these rules in mind:
- A title passes when it contains a positive keyword and no negative keyword.
- Matching is by substring. A bare `AI` matches "AI Native Account Executive". A bare
  `Software Engineer` matches nearly every engineering title.
- `word:` matches whole words only. `word:compute` blocks "Compute" but not "Computer Vision".
- Check every new negative against titles you want. A bare `Systems` would block "Design Systems" and
  "Business Systems".
- A filter change only affects future scans. Rows already in `data/pipeline.md` stay.
- `seniority_boost` has no effect: the scanner doesn't read it.

**Then:** run step 1, then step 3 again. Repeat until the would-add count and titles look right.

### When to stop tuning

Tuning is done when all three hold on `node scan.mjs --dry-run --since 30`:

1. **The would-add total is under about 200.**
2. **Most titles are roles you'd at least read.** Not perfect: ranking (step 6) catches the rest.
3. **No single company is more than a quarter of the would-add rows.** If one is, and its board can't be
   narrowed, set it to `enabled: false` and cover it another way (for example, LinkedIn alerts).

After that, only tune again on evidence:
- **When a cluster of rows ranks low for the same cause** (one keyword or one company), fix that one
  cause. A few stray low ranks are what ranking is for.
- **Once a month,** run `node filter-audit.mjs` and act only on keywords with a large `unique` count.
- **When adding a new company,** run `node scan.mjs --company <name> --dry-run` once.

## 5. Scan for real

```sh
node scan.mjs --since 30
```

- New postings go to `data/pipeline.md` as pending `- [ ]` rows. Postings already in the pipeline or
  tracker are skipped.
- `--since 30` keeps the first run to the last 30 days instead of the whole backlog. Later runs can use
  the gap since the last scan.
- `--verify` also checks each posting is still live (slower).
- `scan.mjs` doesn't use `search_queries`. Only the AI-driven `/career-ops scan` uses those, and it costs
  tokens. Its purpose is finding companies you don't track yet. `npm run scan:full`, `scan:yc` and
  `scan:seeds` are broad sweeps of whole job platforms, not your company list.

## 6. Rank the pipeline

```sh
node rank-pipeline.mjs --dry-run      # print the scores, write nothing
node rank-pipeline.mjs --limit 200    # rank up to 200 pending rows (default 20, max 200)
```

- It adds `rank: X/5 — reason` to pending rows. It never deletes or reorders anything.
- It calls Claude headless, a small amount of usage per batch.
- **"No supported agent CLI found"** means `claude` wasn't on `PATH` in that terminal. Check with
  `command -v claude`, open a new terminal, or force it with `--cli claude`.
- **If most ranks come back low,** the filter is still too loose. Go back to step 4 instead of ranking
  everything.
- Delete rows you'd never apply to straight from `data/pipeline.md`.

## 7. Triage (Claude Code session)

```
/career-ops triage
```

A quick score and go/no-go verdict for a batch of postings. Writes no files: you decide which ones go
on to step 8.

## 8. Evaluate (Claude Code session)

```
/career-ops pipeline
```

- For each pending row: removes dead postings, evaluates and scores, writes a report to `reports/`,
  generates a tailored CV PDF in `output/`, and adds a tracker row.
- Pasting a single job URL does the same for one posting.
- This is the expensive step: tens of thousands of tokens and several minutes per posting.
- `modes/_profile.md` drives every score. Keep it current.

## 9. Decide

Read the reports in `reports/`. career-ops recommends against applying below **4.0/5**.

```sh
node set-status.mjs --report <N> SKIP          # or Discarded
```

Never hand-edit `data/applications.md`. Use `set-status.mjs`.

## 10. Apply (Claude Code session)

```
/career-ops apply
```

- It opens the form in a browser it controls, checks for knock-out questions, and fills in the answers.
- It never submits. You review the form, solve any captcha, and click Submit.
- Then record it:
  ```sh
  node set-status.mjs --report <N> Applied
  node set-status.mjs --report <N> Applied --on 2026-12-11   # if you submitted on another day
  ```

## 11. Follow up

```sh
node followup-cadence.mjs --summary    # applications due a follow-up
```

`/career-ops followup` in a session drafts the messages. You send them.

---

## Appendix: the Apple entry

Apple has its own parser. Without an `apple:` block containing `queries` or `teams`, it skips the entry.
`max_pages` sits on the entry, not inside `apple:`.

```yaml
  - name: Apple
    careers_url: https://jobs.apple.com/en-us/search
    apple:
      location: united-states-USA
      sort: relevance
      queries: ["frontend engineer", "full stack", "UI engineer", "AI engineer", "localization"]
    max_pages: 2
    enabled: true
```

Use `sort: relevance`. Apple's search also matches job descriptions, so with `sort: newest` every broad
query returns the same newest Apple postings, whatever their role. Postings already seen are skipped, so
relevance doesn't re-add old ones.
