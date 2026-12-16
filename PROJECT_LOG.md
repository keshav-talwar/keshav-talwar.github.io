# Project log: keshav-talwar.github.io
<!-- last-updated: 2026-11-28T08:44:32Z (maintained by /updaterepo) -->

## Current state
- Single static page `index.html` (no build step): fixed left sidebar (KT avatar placeholder, name,
  email, nav, GitHub/LinkedIn/email icons, Dark/Light toggle), sections About / News / Research /
  Projects / Experience & Education / Skills. Inter font, navy accent `#1e3c78`, dark mode via
  `data-theme` + `prefers-color-scheme`, News "Show more" expander, active-section nav highlight.
- Layout modelled on https://sukratii.github.io (structure only; own palette and content).
- Content is taken only from verified repo facts / `69cad…/PROFILE.md`. Paper shown as
  **Manuscript · not yet submitted** (it was never submitted; no 'lead author' / 'under review'). Links go only to public repos.
- Verified with Playwright screenshots at 1366px (light + dark) and 390px (mobile): no horizontal scroll.
- **LIVE** at https://keshav-talwar.github.io since 2026-11-22 14:51 IST (GitHub Pages, branch `main`, path `/`,
  HTTPS enforced). Pushing to `main` redeploys in about a minute.
- Facts as of 2026-11-28: CGPA **8.65/10 (after Semester 2)**; DTUnator was a **team** entry at BrainWave 2.0 (Keshav: backend/RAG pipeline);
  SR DTU entry says **basic** computer-vision work only; Experience has a **Student Volunteer, HPC & AI
  Workshop (SAU · DTU · C-DAC), Oct 2026** entry plus a [10/2026] news item.

## Tried: don't repeat
| Approach | Last tried | Result | Why it failed / note |
|---|---|---|---|
| Naming the target venue (FLMSec / NeurIPS workshop) on the site, CVs or docs | 2026-11-22 | ❌ removed at Keshav's request | Paper isn't submitted; don't name a venue anywhere public |
| Creating many GitHub repos back-to-back (9 via `gh repo create` in ~3 min) | 2026-11-22 | ❌ Account hit "created too many repositories, too quickly" for hours; blocked this site | Space out repo creation; create the site repo first next time |
| Creating the repo on github.com/new to bypass the limit | 2026-11-22 | ❌ Same error on the website | Limit is per account, not per client |
| Site name `keshavt.github.io` / `keshavtalwar` / `keshavv` | 2026-11-22 | ❌ Usernames taken (keshavt 2014, KeshavTalwar 2020 not Keshav's, keshavv 2016) | User site must equal the GitHub username |
| Username availability check via `gh api users/X -q .login` | 2026-11-22 | ❌ Reported free names as "taken" | A 404 prints JSON to stdout; check the exit code instead |
| Waiting on the old `Keshav-cse.github.io` repo name | 2026-11-22 | ❌ Abandoned | Account renamed to `keshav-talwar`; folder + links updated |
| Describing SR DTU work as "computer-vision detection and classification pipelines (OpenCV + DL inference)" | 2026-11-28 | ❌ Keshav: overstated | Keshav's CV skill is basic: say "basic computer-vision work (OpenCV preprocessing, pretrained detection models)" |
| Showing BrainWave 2.0 as "solo" or as an SR DTU activity | 2026-12-09 | ❌ Keshav corrected it | Team entry, unrelated to SR DTU; Keshav built the backend (RAG pipeline) |
| CGPA 8.9 (Sem 1) | 2026-11-28 | ❌ stale | 8.65 after Sem 2; check PROFILE.md before quoting a CGPA |
| Driving GitHub settings with Playwright | 2026-11-22 | ⚠️ Not used | Fresh browser isn't signed in; would need password/2FA. Claude in Chrome extension wasn't connected |

## What worked
- Hand-written single-file site + Playwright CLI screenshots for visual checks (`npx playwright screenshot`, incl. `--color-scheme=dark`) (2026-11-22)
- Renaming the GitHub account `Keshav-cse` → `keshav-talwar` via Settings → Account; all repo remotes updated and pushed (2026-11-22)

## Decisions
- 2026-11-22: link every project to its repo. Made public: f1-race-predictor, chess-engine, rag-prototype, px4-gz-custom-sim
  (history scanned for keys first: clean). Kept private, marked "available on request": the paper + its code, and the GNSS
  spoofing repos (gnss-spoof-lab, Spoofing-of-drone-in-simulation). Human detection and OS-lab code have no public repo.
- 2026-11-22: domain `keshav-talwar.github.io` (Keshav chose `keshav-talwar` over keeping `keshav-cse`).
- 2026-11-22: keep the paper on the site, labelled "Manuscript · not yet submitted" (the earlier "Under review" label was wrong).
- 2026-11-22: own navy palette instead of the reference site's terracotta; Inter font kept.
- 2026-11-22: removed unverifiable dates (when Keshav joined SR DTU).

## Open questions / next steps
- [ ] Add a real photo (`assets/photo.jpg`, replace the `KT` placeholder).
- [ ] Add the steer-to-C spoofing demo GIF (in `gnss-spoof-lab/media/`) to the Research section?
- [ ] Update when the paper's review outcome is known.

## History
### 2026-11-28: corrections + workshop volunteer entry
- Did: CGPA 8.9 → 8.65 (after Sem 2), "(solo)" on BrainWave in Projects and News, SR DTU line toned down to
  basic CV (`a5a18c0`); added the SAU/DTU/C-DAC HPC & AI workshop volunteer entry and news item (`fca14b8`).
- Result: pushed to `main`. Not re-screenshotted after these text-only edits.
- Note: certificate photo (`~/Downloads/IMG_9717.HEIC`) deliberately NOT put on the site (shows signatures).

### 2026-11-22 (later): venue mentions removed
- Did: removed every FLMSec mention from the site; paper .tex files and README.txt left untouched (they're the manuscript itself)

### 2026-11-22 (later): research journey section
- Did: added a "Research Journey" section (8-step timeline with kept/dropped ideas, pilot probe summary, next steps)
  from the Research_progress Overleaf doc (`6b02ad8b…/main.tex`), plus nav link and a news item.
- Decision: the public page keeps the probe findings at summary level with limitations; jailbreak screenshots and
  harmful outputs stay in the private Overleaf write-up.
### 2026-11-22: site built, renamed, waiting on GitHub
- Did: built `index.html` from the reference layout; labelled the paper (later corrected to "manuscript, not yet submitted"); renamed account to
  `keshav-talwar` and moved folder `Keshav-cse.github.io` → `keshav-talwar.github.io`; updated links.
- Result: renders correctly (desktop, dark, mobile). Repo creation was rate-limited for ~1 h; the retry job got through at 14:51 IST and the site went live (HTTP 200).
- Learned: bulk repo creation triggers a long GitHub limit; GitHub user-site name must equal the username.

### 2026-12-16: redesign (local, not pushed)
- Did: rebuilt `index.html` with the frontend-design skill: sukratii-style fixed sidebar kept; content styled like an academic homepage (jonasgeiping.github.io / mstrohmeier.net in spirit). Newsreader (serif headings/titles) + IBM Plex Sans (body); ink-blue links, red = attack, green = defense.
- Added: HTML/CSS flow diagrams captioned Figure 1-4 (warning pipeline, Crescendo guard, GNSS attack vs LiDAR defense, DTUnator RAG), paper-style results tables (Table 1 = README key result incl. configured tau row; Table 2 = GNSS runs), sentence-case link buttons with GitHub/lock/mail icons, thumbnails in `assets/thumbs/` (sweep plot, GNSS demo frame), research journey + demos + older news collapsed.
- Removed template tells on purpose: ALL-CAPS labels, middle-dot meta strings, big-number stat cards, arrows in link text. Copy rewritten in plain first person; facts unchanged.
- Checked: Playwright screenshots desktop / dark / 390px mobile; tag balance OK.
