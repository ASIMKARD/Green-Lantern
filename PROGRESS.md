# Green Lantern — progress

Built on Pull-List-template v3: copied at template `f7ae723`, then template T0 at `9aac63d` (15 Nov 2026), then T1 + T2 at `b9a0128` (21 Nov), then T7 at `d5c1585` (22 Nov), then T6 at `e21c338` (27 Nov), then T8 at `3241eb8` (1 Dec), then T9 at `9a33acb` (3 Dec). The approved plan is
`PLAN.md`; the rules are `CLAUDE.md`. Sessions: Green Lantern #1 (14–26 Nov) and Green Lantern #2 (26 Nov on), their logs in Master-Repo
`log/green-lantern-1.md` and `log/green-lantern-2.md`.

## Where it stands (13 Dec, end of the v9 step): v9 is live
- **Live: v9** (`main` `2b72499`, the merge of PR #10 on 13 Dec 06:56 UTC; tag `v9` on it, `v8` still on `026f343`).
  - John's symbol is the icons (192 and 512 with white margins, and the maskable one) and the Lantern header's 36 px symbol.
  - The same 924 rows, and the same `dataVersion` (`cd9e89ff6f99`).
- **Every live file verified by hash on 13 Dec:** 273 of 275 match, the three icons and `images/emblem.png` included, plus the
  2 workflows Pages never publishes (Research-Repo `sessions/2026-12-10-template-6/gl-v9-icon/live-verify-2026-12-13-v9.tsv`).
- **Branch:** `claude/serene-fermi-1io9gs`, restarted from `main` after the v9 merge.
- **Where the next step begins:** nothing is half-made, and no decision is open. The tracker's stages and its look are done;
  the next step is whatever John names.

## Where it stands (12 Dec, the v9 step): v9 ready, stopped before the go-live PR
John, 12 Dec: "my Green Lantern symbol is attached. Make the icon from it as v9."
- **The source:** John's file, from Research-Repo `claude/gl-symbol-2026-12-12` (`1f250e8`,
  `sessions/2026-12-12-gl-symbol/gl-symbol-original.png`; left there as it is).
  - It checks out: a 348 × 348 RGB PNG, sha256 `43bb39d9…f3a6` as John gave.
  - Copied byte for byte into `sessions/2026-12-10-template-6/gl-v9-icon/`, with its hash.
- **John's one step beyond crop, resize and pad:** exactly the #EFEFEF pixels, the baked-in checkerboard, became #FFFFFF.
  - That is 33,696 pixels. The other 87,408 are byte for byte as sent (`pixel-diff.json`).
  - No redrawing, tracing, recolouring, sharpening or upscaling filters.
- **The icons**, resize and pad only, from the cleaned square:
  - **The 192 and 512 have a white margin** (John, 12 Dec: the ring touched the edges and looked cramped on an iPhone home
    screen). The emblem is about 84 % of the icon, padded with #FFFFFF: 162 px with 15 px each side in the 192, and 430 px
    with 41 px each side in the 512.
  - `icons/icon-192.png`: BOX. It is also the apple-touch icon (John, 12 Dec: "Use the 192, no template change"). The 180
    is kept in Research-Repo only.
  - `icons/icon-512.png`: its 430 px emblem is an upscale from 348, BILINEAR. It is a little soft: edges blend over about
    4 px instead of 1.
  - `icons/icon-maskable.png`: 408 px centred on 512 white, so the ring sits inside the safe zone.
- **The header symbol:** `images/emblem.png` is the cleaned square cropped to the circle just outside the outer ring,
  transparent outside.
  - The ring reaches every edge, so only the corners go transparent.
  - In `signature.css`, the L1 rule adds it as a layer before the header's ribs: 36 px, right 16 px, top 15 px.
  - It shows in the Lantern skin only, in its own green in every ring. The service worker precaches `images/`.
  - The slot check, against v8 at 320, 390 and 1024 px, default and largest, landing and pinned (12 views): it covers no
    header text, no control moves (28,866 boxes), and the image loads.
- **Rebuilt from `main`'s `data.js`:** v9, build `ec6713cce1a8` (with the padded icons). 924 rows, `dataVersion` unchanged.
- **Every gate:**
  - `--check` fresh;
  - verify gate: 924 rows, 0 failures;
  - harness 2016, 0 failed;
  - layout 736, 0 failed.
- **The v8 -> v9 upgrade proof** (`gl-v9-icon/proof9.js`): 45 of 45 in Pull (Hope ring), and 45 of 45 in Night (Rage ring).
  - Everything v8 carried over.
  - The manifest's three icons and the apple-touch icon are v9's files byte for byte.
  - The Lantern header shows the symbol, loaded; the shared skins show none.
  - The worker hands over (3.2 s and 3.7 s), and it works offline.
- **Screenshots for John:** `gl-v9-icon/shots/` (the header at 390 px in Will, Rage and Hope, and at 320 px; the home-screen
  icons).
- **Where the next step begins:** John's say-so, then the go-live PR, `v9`. After the merge: the public API check, every live
  file verified by hash, and the `v9` tag.

## Where it stands (12 Dec, end of the v8 step): v8 is live
- **Live: v8** (`main` `026f343`, the merge of PR #9 on 12 Dec 11:15 UTC; tag `v8` on it, `v7` still on `6753df2`).
  That is 924 rows in 18 eras, unchanged from v7:
  - the legend's Absolute line shortened;
  - the maintenance note for readers;
  - open arc cards showing their whole name;
  - the template at `6663787` (Template #6, the CI fix, the legend fix).
- **John's last word on the maintenance line (12 Dec): "Keep it as built"** ("Checked issue by issue against the collected
  editions and published reading orders.").
- **Every live file verified by hash on 12 Dec:** 272 of 274 match, plus the 2 workflows Pages never publishes (Research-Repo
  `sessions/2026-12-10-template-6/gl-v8/live-verify-2026-12-12-v8.tsv`).
- **Branch:** `claude/serene-fermi-1io9gs`, restarted from `main` after the v8 merge.
- **Where the next step begins: the icon, which will be v9.** Nothing is half-made, and no decision is open. It begins only
  when John sends his Green Lantern symbol. The steps are as written for v8 on 10 Dec (below, "Where it stands (10 Dec, end of
  Green Lantern #2)"): keep the source untouched in a new Research-Repo session folder with its sha256, then make the three
  icons and the header slot, cropped, resized and padded only. Then rebuild against `main`, run every gate and the upgrade
  proof (v8 -> v9, `proof8.js` adapted), and stop before the go-live PR.

## Where it stands (12 Dec, later): v8 ready, stopped before the go-live PR
- **The template's fixes copied in** from template `main` `6663787` (#23, the CI fix; #24, the legend fix and open arc cards'
  whole names).
  - Each file was first checked as the previous copy: `app.js`, `styles.css`, `test/layout/lib.js`, `test/layout/10-sweep.test.js`
    and `BUILD-NOTES.md` were Template #6's (`8e4cf49`).
  - **A slip, now fixed:** `.github/workflows/harness.yml` was still T10's (`c43b855`), missed when Template #6 was copied on
    11 Dec. It now carries Template #6's 25-minute limit and the CI fix.
  - `CLAUDE.md` takes the template's line on text cut off by a box (the 320 px trap), and names the template commit.
- **v8 rebuilt from `main`'s `data.js`:** v8, build `7e1390838c91`. 924 rows, `dataVersion` unchanged.
- **Every gate on this data:**
  - `build.py --check`: fresh.
  - The verify gate: 924 rows, 0 failures, 0 warnings.
  - Harness 2016, 0 failed (42 suites).
  - Layout 736, 0 failed (15 suites), with 10-sweep's new text check on this data in every skin, the long arc names and the
    open-card test.
- **The v7 -> v8 upgrade proof** (Research-Repo `sessions/2026-12-10-template-6/gl-v8/proof8.js`, from Green Lantern #2's
  proof7.js). v7 is `main` as live; v8 is this build. Run twice, 42 of 42 each:
  - **Pull, rose paper, Hope ring.** v8 opens on one reload with every mark, the bookmark, the review, the skin, the paper and the
    ring carried over. The ring's colours are exactly v7's. Settings -> Data shows "in the Absolute tracker, not here" and the new
    maintenance line, and there is no regions map. v8's worker takes over in 3.1 s; v7's cache is gone and every file in v8's
    is v8's. It works offline. A second device merges v7's sync code; a third replaces everything from v7's backup file.
  - **Night, rose paper, Rage ring:** the same.
- **For John before go-live: the maintenance wording.** Settings -> Data reads "Checked issue by issue against the collected
  editions and published reading orders." (his proposed wording, as built).
- **The icon:** John's symbol hasn't arrived, so v8 ships without it; it becomes a later version.
- **Where the next step begins:** John approves the maintenance wording (or gives another), then the go-live PR, `v8`, from this
  branch to `main`. After the merge: the public API check, every live file verified by hash, and the `v8` tag.

## Where it stands (12 Dec, session "Template #6"): v8 without a regions map
John, 12 Dec:
1. **Layout:** "keep v7's arrangement. The Lantern skin gets no regions map, and the lantern layout step closes here. The
   regions map stays in the template for later." The mock-ups (page version 6, Research-Repo `sessions/2026-12-10-template-6/gl-v8/`)
   stay as the record.
2. **The cut-off legend: both.** A tiny template PR (the legend's second column may narrow, long words wrap, and 10-sweep checks
   text too), and here the shorter line "in the Absolute tracker, not here" (done, below).
3. **The maintenance note** in Settings → Data is rewritten for readers: "Checked issue by issue against the collected editions
   and published reading orders." (John's proposed wording, done below). **John sees the final wording before go-live.** No
   names, sessions, stages or repo paths in reader-facing text: a scan of every string in the data found only this line.
4. **CI fix #23:** checked by the Master Chat; John merges it. The legend fix gets its own template PR after #23 shows merged.
- **Done here (12 Dec):** the legend line shortened and the maintenance line replaced in `dataset.json`. Rebuilt from `main`'s
  `data.js` as v8 (`214b7adef3cc`). Harness 2016, 0 failed; layout 624, 0 failed.
- **Next:**
  1. When #23 and the legend PR are merged: copy the CI fix and the legend fix here, each file first checked as the previous copy.
  2. Rebuild against `main` for v8, then every gate on this data and the v7 → v8 upgrade proof.
  3. Stop before the go-live PR. The icon goes in only if John's symbol has arrived.

## Where it stands (11 Dec, session "Template #6"): v8, the lantern layout, under way
John, 11 Dec: carry on in the Template #6 chat with Green Lantern's lantern layout; log to Master-Repo `log/template-6.md`.
- **Template #6 copied in (template `8e4cf49`, PR #22; with step 1, PR #21).**
  - Before the copy, every template file it changes was checked as still the previous copy (`c43b855`). The five that differ are
    this repo's own: CLAUDE.md, PROGRESS.md and the generated files. `.nojekyll` was already here, empty, as the template's is.
  - Copied as they are: `app.js`, `styles.css`, `tools/build.py`, `schema/dataset.schema.json`, `BUILD-NOTES.md`, `MIGRATING.md`,
    the Skill, `test/layout/{lib,10-sweep,40-look,60-stack}.js`, and the new `48-arrange`, `test/lib/arrange.js` and `9q-arrange`.
    `CLAUDE.md` takes the template's lines (the regions map in the UI rules, the repo map).
  - Rebuilt from `main`'s `data.js`: v8 (`085ca2ea8aeb`). No regions map yet, so the page draws as v7 does.
  - Harness 2016 assertions, 0 failed (42 suites). Layout 624, 0 failed (15 suites).
- **The template's CI fix (PR #23, open):** a step before the Chromium install removes the runner's Microsoft package source
  (403, "no longer signed"). Its CI is green. It comes here once John merges it.
- **Next:** the mock-ups, 2–3 lantern arrangements as regions maps on this data, in Will and two other rings, measured, on the
  mock-ups page. John picks; then v8 is built with the picked map, every gate run, and the v7 → v8 upgrade proof made. Stop
  before the go-live PR.
- **The icon** goes in v8 only if John's symbol has arrived by then; otherwise it is v9.

## Where it stands (10 Dec, end of Green Lantern #2)
- **Live: v7** (`main` `6753df2`, tag `v7`; `v6` on `6f6c557`). That is 924 rows in 18 eras, stages 0–8, with the Lantern skin
  (E + L1), the ring colours (T5) and no Paper row in Lantern (T10). Every live file was verified by hash on 10 Dec: 269 of 271,
  plus the 2 workflows Pages never publishes.
- **The template is at `c43b855`** (T10). Every template file here is that commit's, except this repo's own data, docs and icons.
- **Branch:** `claude/serene-fermi-1io9gs`, restarted from `main` after the v7 merge. It holds only PROGRESS commits since.
- **Where the next step begins: the icon, which will be v8** (John, 10 Dec: "The icon waits for my symbol").
  - **Starting point:** nothing is half-made, and no decision is open. It begins only when John sends his Green Lantern symbol.
  - **Rules:** crop, resize and pad only; never redraw or trace (Q3, 8 Dec). The header's slot for it isn't drawn until then (9 Dec).
  - **Steps, in order:**
    1. **Keep the source:** save John's image exactly as sent, untouched, in a new Research-Repo folder,
       `sessions/<date>-green-lantern-3/`, and record its sha256.
    2. **The icons:** `icons/icon-192.png` (192 × 192), `icons/icon-512.png` (512 × 512) and `icons/icon-maskable.png` (512 × 512,
       the symbol inside the central 80 % safe zone).
       - Each is cropped, resized and padded only, by a script kept in that folder.
       - The manifest's names stay as they are, so `franchise.icons` needs no change.
       - The build checks each is a real PNG of its size.
    3. **The header slot** (the L1 mock-up's, 9 Dec): copy the symbol, cropped, resized and padded only, to `images/emblem.png`.
       - Then in `signature.css` (from Research-Repo `stage8-lantern/lantern-gl.css`), `.phead` gains the image layer before its
         ribs: `url(images/emblem.png)`, `background-size: 36px 36px, auto`, `background-position: right 16px top 15px, 0 0` and
         `background-repeat: no-repeat, no-repeat`.
       - The build precaches `images/`.
       - Check it with `stage8_lantern.js geom` (Research-Repo): the slot must cover no header text at 320, 390 and 1024 px, default
         and largest, and no control may move.
    4. **Rebuild against `main`** for v8: restore `main`'s `data.js`, then `python3 tools/build.py`.
    5. **Run every gate:** `--check`, the verify gate, the harness, the full layout suite (45-root, 55-decor, 10-sweep) and CI.
    6. **The upgrade proof, v7 → v8:** `proof7.js` with v7 (`main`) as the old version. The icons and the slot are the only change.
    7. **PROGRESS and the Master-Repo log.** Then stop before the go-live PR, as with v7.
- **Template #6 (carried; John, 8 and 10 Dec).** One template PR, in a later session, then copied here. It carries:
  - **rearranging signature skins** (things may move, unlike T10 and every skin so far), then Green Lantern's lantern layout in its
    own step after the copy;
  - **the MIGRATING.md §5 fix:** a v9-frame reference is captured from the old shell built on the tracker's current data, not from
    the old version's tag (the template's PROGRESS, "For John (not done)");
  - **`.nojekyll`:** the template has never carried it. Green Lantern added its own on 27 Nov, and Absolute has one.
  - **The harness CI limit, 15 → 25 minutes** (`timeout-minutes` in `.github/workflows/harness.yml`; John, 10 Dec). v7's go-live
    run took 12 min 46 s; a slow runner had hit 15 on the template.
  - **The moving "charging" effect is only an idea, not a decision.** A signature skin can't animate, so the bars show cells.
- **Still parked:** T3, cross-tracker progress (John, 3 Dec, "Park it"; below).

## Where it stands (21 Nov)
- **Stage 0 (setup): done and pushed (15 Nov).**
  - It holds template v3 copied in (first at `f7ae723`), then template T0 (`9aac63d`, John merged ASIMKARD/Pull-List-template#12): the v9-frame guard's clock is pinned to each reference's captured day.
  - T0 brought four files: `test/layout/lib.js`, `test/layout/ref/capture-frame.js`, `test/layout/47-frame-v9.test.js` and `BUILD-NOTES.md`. Every other template file is identical to template `main` `9aac63d`, apart from this tracker's own docs.
  - **T1 + T2 copied in (21 Nov),** from template `b9a0128` (John merged ASIMKARD/Pull-List-template#13). Before the copy, every changed file in this repo was checked identical to template T0. The 23 files that aren't this repo's own docs were taken as they are:
    - `app.js`, `tools/build.py`, `tools/build_workbook.py`, `schema/dataset.schema.json`;
    - `BUILD-NOTES.md`, `FEATURE-INVENTORY.md`;
    - the tests and fixtures, including the new `9m-scoped-core` and three `broken/corefor-*` cases;
    - the generated files.
    `CLAUDE.md` takes the template's visibility-list lines. The rebuilt `data.js` is byte for byte the template's (v52, `88308c019615`).
  - The harness gives 1765 assertions (38 suites) and the layout suite 470, with 0 failed in both. Template T0 also gave 1720, so the +45 is T1 + T2's own.
  - **Since stage 2's sub-era 1 (21 Nov) the data is the tracker's own:**
    - `franchise.key` `green-lantern`, with rows in `data/eras/`;
    - the interim icons (an emerald "GL" monogram, until stage 8);
    - `FEATURE-INVENTORY.md` dropped;
    - the starter's generated `data.js` removed before the first build, so the version started at v1.
- **Stage 1 (arc spine): approved by John, 20 Nov.** Revised with the Grand Comics Database's dates (17 Nov) and John's decisions of 18–20 Nov. The research folder is merged: ASIMKARD/Research-Repo#6, `a43c300` (21 Nov).
  - **Where:** Research-Repo `sessions/2026-11-14-green-lantern/`, branch `claude/awesome-brahmagupta-89pq1z` at `f3d9fdf`. No pull request until John says (16 Nov).
  - **The spine:** `spine.py` → `arc-spine-v2.json`: 239 arcs over 711 issues, 13 sub-eras, 6 bands.
  - **The built order:** `stage1_order.py BUILD_DIR` → `stage1.dataset.draft.json`, built with this repo's `tools/build.py` at `a789c18` → `stage1-order.json` and `stage1-order-final.json` (the order John checks).
    - Built v1 (`51cea521ed3a`), 711 rows; the verify gate passed.
    - 0 missing, 0 duplicates, 4 numbering exceptions (the September 2012 #0s).
    - On-sale dates: the DC Database states 30; the GCD orders 679 more. 311 rows moved because of the GCD dates.
  - **The independent pass:** `verify_order.py BUILD_DIR` → `verify-order.json`: 711 checked, 0 mismatches.
  - **Fixed on 17 Nov, before the report went out:**
    - every arc id had lost its capital letters (`reen-antern-…`); they are now `green-lantern-…`;
    - the 2021 annual is `green-lantern-2021-annual-1`, "Green Lantern (2021) Annual #1" (it was `green-lantern-2021-2021-annual-1`).
  - **Rebuildable from Research-Repo alone:** `sh rebuild_check.sh /path/to/Green-Lantern`, offline, with a clean clone of this repo at `a789c18`. Run from fresh clones of both repos: every one of 16 generated files is identical, byte for byte.
  - **The report:** `report2.py` → `change-report-stage1.md`, `.json` and `arc-spine.html` (the phone page).
  - **John's decisions of 18 Nov, applied** (`decisions.json`, an input):
    - Blackest Night (2009) #0: on sale 2 May 2009 (ComicList, fetched and checked); the World's Finest Special 18 Dec 2024 (dc.com refused an automated fetch, so John's citation stands).
    - His question-form answers keep 38 pairs.
    - **Placement notes** (`placements.py`, 42 on 39 pages): 2 order a pair within a month, overriding 0 on-sale dates. Across months: 2 wait for T6, 2 would cross their own series (not applied), 1 is a question, 4 already agree.
    - **Publication order** runs against the on-sale dates in 9 pairs (a blank DC date sorts first; `seq` is the story order). The fix is in T6's design note.
  - **T6's design note:** `t6-design.md` in the session folder, for John before any template edit.
  - **John's decisions of 19 Nov, applied:**
    - Blackest Night (2009) #0 goes just after GL (2005) #43, before Blackest Night #1: position 113. Its reading-order month is #43's through the template's `sortDate`; its cover stays June 2009. T6 would write it as `place`.
    - His answers to linked pairs 1–4 (pair 3 swapped, with his reason).
    - **The method** (`collections.py`, `stage1_order.py`, `verify_order.py`): story links need evidence; on a series-by-series event page, interleaved collections are the chapter order. 39 of 173 collections count. Two agree on GL (2011) #20 before GLC (2011) #20 (over the dates); 12 pairs with no link take the Group A rule; no source disagrees with the order kept.
  - **John's answers of 20 Nov, applied:**
    - New Guardians (2011) #20 before Red Lanterns (2011) #20; Green Lantern (2005) #48 before Blackest Night #5 (his fix; positions 129 and 130).
    - For T6: Hal Jordan and the GLC: Rebirth #1 moves just before Green Lanterns: Rebirth #1.
  - **The reading step** (`readings.json`): all 33 same-day pairs on one event page read. 12 pick up, 16 have no link, 5 can't be told (a synopsis is missing). Every "picks up" agrees with the order. The build stops if a quote isn't in its cached synopsis or such a pair is unread.
  - **Open:** no questions. Green Lanterns (2016) #22's note (about #19 onwards) would cross its own series, so it is listed, not asked.
- **Next steps, in order:**
  1. **Done (20–21 Nov): John approved the stage-1 order** and merged Research-Repo#6 (`a43c300`).
  2. **Done (21 Nov): T1 + T2 merged as template `b9a0128` and copied into this repo** (see Stage 0 above). The record of the build follows.
     - **Before the merge:** it was open as ASIMKARD/Pull-List-template#13 (21 Nov). John held it for two changes, now made: a chosen character's picks show at every depth, and a character with no picks doesn't scope. Template branch `claude/awesome-brahmagupta-89pq1z` at `f61f2e9`; harness 1765, layout 470, 0 failed. John merges after his check.
     - **Once John merged it:** copy the changed template files into this repo and record the template commit here and in `CLAUDE.md`. The files: `app.js`, `tools/build.py`, `tools/build_workbook.py`, `schema/dataset.schema.json`, `BUILD-NOTES.md`, `CLAUDE.md`'s visibility list, the tests and fixtures. Then rebuild and run both suites.
     - **What was built** (the original plan, kept for reference):
     - **`schema/dataset.schema.json`:** `rows[].coreFor`, a unique list of character slugs.
     - **`tools/build.py`:**
       - validation: each name must be a character the row has as major or minor;
       - emit `issueCoreFor` next to `issuePresence`.
     - **`app.js`:**
       - a `HAS.coreFor` capability;
       - with Lantern chips on, ★ (`r[5]` today) and the Barebones depth (`planOk`, `D.issueTier[i] > F.tier`) follow the chosen Lanterns' picks.
     - **T2:** "Counts as an appearance" becomes Lead / Appearances / Including cameos.
       - It replaces the `cameos` chip, `F.cameos` and `presenceOk`.
       - It is saved by name, and an old `cameos: true` reads as Including cameos.
     - **`tools/build_workbook.py`:** Core for, Presence, Importance and Strands columns.
       - `24-workbook`'s `String.fromCharCode(64 + n)` must become a real column name: the sheet passes 26 columns.
     - **Tests:** `20-build`, a new `9m-scoped-core`, `9f-visibility` and `92-filters`.
     - **Docs:** `BUILD-NOTES.md` and the template's `PROGRESS.md`.
  3. **Stage 2, sub-era by sub-era (started 21 Nov).** Each sub-era's report goes to John, and its rows are committed only after he approves it (John, 21 Nov).
     - **The research:** Research-Repo `sessions/2026-11-14-green-lantern/`, branch `claude/awesome-brahmagupta-89pq1z` at `d4ae921` (no pull request yet).
       - `appearances.py`: presence, graded by the plan's written rule.
       - `stage2.py`: the sub-era's rows in this repo's layout, from stage 1's approved order. It builds them with this repo's `tools/build.py` and checks the order read back.
       - `verify_order.py --subset`: the independent pass.
       - `report_stage2.py`: the report and the phone page.
       - `rebuild_check_stage2.sh`: the offline rebuild check.
     - **Sub-era 1, Rebirth: approved and committed (21 Nov).** Report: `change-report-stage2-rebirth.md`, plus the phone page.
       - 40 rows: Green Lantern: Rebirth #1–6, Green Lantern (2005) #1–20, Ion #1–12, Guy Gardner: Collateral Damage #1–2.
       - The order equals stage 1's; independent pass 40 checked, 0 mismatches.
       - Rebuilds offline, 10 of 10 files identical.
     - **John's answers (21 Nov):**
       - the per-Lantern picks take arcs rated 5 only ("5 only");
       - the interim icons are used until stage 8 ("Use them").
     - **The commit's steps** (sub-era 1; later sub-eras need only step 1's data files and step 4):
       1. copy `stage2/dataset.json` over `dataset.json`, `stage2/data/eras/` into `data/eras/`, and `stage2/icons/*.png` into `icons/`;
       2. delete the starter's generated `data.js`, so the first build is v1 and the starter's five demo ids aren't treated as saved progress (they lived under the key `starter`);
       3. `git rm FEATURE-INVENTORY.md`; the docs test allows it once the key isn't `starter`; update `CLAUDE.md`'s repo map;
       4. `python3 tools/build.py`, `--check`, the gate, both suites.

       Done: built v1 (`5e2e702217ef`), 40 rows; the gate passed with 0 warnings. Its data is the same as the build the order checks read, apart from the build hash (the icons count in it).
     - **Sub-era 1's commit:** `2e89122`, CI green.
     - **Sub-era 2, the Sinestro Corps War: approved (John, 22 Nov) and committed.**
       - 8 rows: Green Lantern (2005) #21–28; ★ #21–25.
       - The order equals stage 1's; independent pass 48 / 0 mismatches. Sub-era 1's committed file is byte for byte the draft's.
       - Research-Repo `c241ee9`.
       - Tried in a scratch copy: gate 0 warnings, harness 1764, layout 470, 0 failed.
       - No questions.
       - Built v2 (`1bd4f87756fb`, the same hash as the build the checks read); gate 0 warnings.
     - **Per-Lantern picks (John, 22 Nov):** threshold 5 stays. For a Lantern left with few picks (Simon Baz, Jessica Cruz), propose their best arcs by hand, with sources, in that sub-era's report for John to approve (`stage2-decisions.json`, `corefor.hand_picks`).
     - **Sub-era 2's commit:** `813e1c6`, CI green.
     - **Sub-era 3, Secret Origin to Agent Orange: approved by John (22 Nov) and committed after T7.** Built v4 (`c3e542ff1537`); 62 rows in stage 1's order; gate 0 warnings; harness 1764, layout 472, 0 failed.
       - 14 rows: Green Lantern (2005) #29–42.
       - The order equals stage 1's; independent pass 62 / 0 mismatches.
       - ★: Secret Origin (#29–35) and Agent Orange (#39–42).
       - Research-Repo `43c88bd`.
       - **The trial in a scratch copy:** gate 0 warnings, harness 1764, layout 470 with 6 failed.
         - `10-sweep` finds Settings → Mark range's end select (`#bulkTo`) cut off by its section at 320 px (9 px; 46 px with large text) and at 360 px with large text (6 px).
         - A select is as wide as its longest option, and "Secret Origin to Agent Orange" (29 characters) is the longest sub-era name so far. Later names run to 40.
         - The cause is the template's CSS: `.erasel` has no `max-width`, and `.sgrp` keeps "through" and the select on one line.
       - **John chose template change T7 (22 Nov), now ASIMKARD/Pull-List-template#14** (`8fbcc32`, CI green on the push and the PR).
         - `.erasel` and `.sgrp` take `min-width: 0; max-width: 100%`.
         - `10-sweep`'s long-era check now covers every control on the List and in Settings. It was written first and fails on the old CSS.
         - Template harness 1765, layout 472, 0 failed. Sub-eras 1–3 with the fix: `10-sweep` 313, 0 failed.
       - **T7 merged (John, 22 Nov) as template `d5c1585`, and copied in.** Its three files (`styles.css`, `test/layout/10-sweep.test.js`, `BUILD-NOTES.md`) were checked identical to the template's before T7, then taken as they are. The rebuilt data is unchanged.
       - **The steps for sub-era 3** (step 1 is done):
         1. copy the template's `styles.css`, `test/layout/10-sweep.test.js` and `BUILD-NOTES.md` into this repo, and record the template commit here and in `CLAUDE.md`;
         2. copy `stage2/dataset.json` and `stage2/data/eras/5020-secret-origin.json` in (Research-Repo `f397095`);
         3. build, `--check`, the gate, both suites (layout expected 472); commit and push.
     - **Sub-era 3's commit:** `b4a1c27`, CI green.
     - **Sub-era 4, Blackest Night: approved (John, 23 Nov) and committed.** Built v5 (`ed20ba5dc2af`); 72 rows in stage 1's order; gate 0 warnings.
       - 10 rows: Green Lantern (2005) #43–52.
       - The order equals stage 1's; independent pass 72 / 0 mismatches. Sub-eras 1–3's committed files are byte for byte the draft's.
       - ★: the nine Blackest Night chapters. #49 is Tales of the Corps, rated 4.
       - Research-Repo `ff0dc1a`.
       - Tried in a scratch copy: build v5, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - No questions.
     - **Sub-era 4's commit:** `e2791b8`, CI green.
     - **Sub-era 5, Brightest Day: approved (John, 23 Nov) and committed.** Built v6 (`0a55aca6d4df`); 82 rows in stage 1's order; gate 0 warnings.
       - 10 rows: Green Lantern (2005) #53–62, the New Guardians arc, all on the CORE path.
       - The order equals stage 1's; independent pass 82 / 0 mismatches.
       - #61 has no presence: Atrocitus' story, with Hal on the cover only (rev 3976104). It's a note, not a question.
       - Research-Repo `f97aa26`.
       - Tried in a scratch copy: build v6, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - No questions.
     - **Sub-era 5's commit:** `bd70645`, CI green.
     - **Sub-era 6, War of the Green Lanterns: approved (John, 23 Nov) and committed, with event-timeline versions counted.**
       - 11 rows: Green Lantern (2005) #63–67 (★), then Flashpoint: Abin Sur #1–3 and Flashpoint: Hal Jordan #1–3.
       - The order equals stage 1's; independent pass 93 / 0 mismatches.
       - **The question:** whether event-timeline versions count in presence. Hal Jordan (Flashpoint Timeline) leads Flashpoint: Hal Jordan, and only New Earth and Prime Earth versions count today. 12 stage-2 rows depend on it: 5 here, Futures End #1, Future State #1–2.
       - Research-Repo `73e141f`.
       - Tried in a scratch copy: build v7, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - **John's answer: "Count them".** `stage2.py` now counts the timeline class (`stage2-decisions.json`, `presence`), taking the best grade. Sub-eras 1–5 have no timeline matches, and their committed files are still byte for byte the draft's.
       - Flashpoint: Hal Jordan #1–3 show Hal (major); Abin Sur #2 Hal (minor); Abin Sur #1 Green Arrow (cameo). Abin Sur #3 has none of the ten.
     - **Sub-era 6's commit:** `0cad433`, CI green.
     - **Sub-era 7, The New 52: to the First Lantern: approved (John, 23 Nov) and committed.** Built v8 (`2e8726b1e99e`); 115 rows in stage 1's order; gate 0 warnings.
       - 22 rows: Green Lantern (2011) #1–20, #0 and Annual #1.
       - The order equals stage 1's; independent pass 115 / 0 mismatches.
       - One numbering exception, as in stage 1: #0 after #12, flagged `SPECIAL_NUMBERING`.
       - ★: Rise of the Third Army and The End. They are already Simon Baz's picks, so no hand-picks are needed.
       - Research-Repo `ff1694a`; it rebuilds offline, 16 of 16 (its commit message says 17 by mistake).
       - Tried in a scratch copy: build v8, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - No questions.
     - **Sub-era 7's commit:** `f314550`, CI green.
     - **Sub-era 8, Lights Out to Godhead: approved (John, 23 Nov) and committed.** Built v9 (`75494e07735f`); 142 rows in stage 1's order; gate 0 warnings.
       - 27 rows: Green Lantern (2011) #21–40, #23.1–23.4, Annuals #2–3, and Green Lantern: Futures End #1.
       - The order equals stage 1's; independent pass 142 / 0 mismatches.
       - No ★: stage 1 rated none of it Barebones.
       - #23.2 has no presence: Mongul's origin, with Hal on the cover only (rev 3837118).
       - Research-Repo `2e740c4`; it rebuilds offline, 17 of 17.
       - Tried in a scratch copy: build v9, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - No questions.
     - **Sub-era 8's commit:** `e0327c8`, CI green.
     - **Sub-era 9, Renegade and the Lost Army: approved (John, 25 Nov) and committed.** Built v10 (`c9a1ff56bc0b`); 155 rows in stage 1's order; gate 0 warnings.
       - 13 rows: Green Lantern (2011) #41–52 and Annual #4. Hal alone; no ★.
       - The order equals stage 1's; independent pass 155 / 0 mismatches.
       - Research-Repo `c27e613`; it rebuilds offline, 18 of 18.
       - Tried in a scratch copy: build v10, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - No questions.
     - **Sub-era 9's commit:** `f722963`, CI green.
     - **Sub-era 10, Hal Jordan and the Corps; Green Lanterns: approved (John, 25 Nov: "Approved: commit now") and committed.** Built v11 (`49f0dc8d2369`); 265 rows in stage 1's order; gate 0 warnings.
       - 110 rows: Green Lanterns: Rebirth #1, Green Lanterns (2016) #1–57 and Annual #1, Hal Jordan and the GLC: Rebirth #1 and #1–50.
       - The order equals stage 1's; independent pass 265 / 0 mismatches. No ★, so no picks at threshold 5.
       - Green Lanterns #26 has no presence: Rami's and Volthoom's origin (rev 3985444).
       - Research-Repo `d67714a`; it rebuilds offline, 19 of 19, twice.
       - Tried in a scratch copy: build v11, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - **Simon Baz's and Jessica Cruz's hand-picks (John, 22 Nov) are not proposed yet.**
         - The DC Database has no reading list for either.
         - John allowed the critic and review hosts on 25 Nov (environment "1"). The session's safety check then refused the fetch twice, by script and through the web-reading tool.
         - Nothing is proposed from search summaries or memory. John decides how to go on.
       - **John's answer on the hand-picks: "I'll name the arcs".** He named them (Green Lanterns (2016): A Day in the Life #15, Ghosts of the Past #44–47, The First Ring #22–26, The Phantom Lantern #9–14; Comic Book Roundup critic averages weighted by review count). **Applied in their own change (built v12, `de68cf002a93`):**
         - 14 rows each: Green Lanterns #10–15, #22–25 and #44–47.
         - #9 (both cameos) and #26 (neither in it) can't be picks and are listed.
         - The tracker now has 23 picks for Simon and 15 for Jessica.
         - The source is John's reading of Comic Book Roundup (26 Nov); this session didn't fetch it.
     - **The picks' commit:** `137f9b3`, CI green.
     - **Sub-era 11, The Green Lantern and Far Sector: approved after one fix (John, 26 Nov) and committed.** Built v13 (`30c1a0f55b3e`); 304 rows in stage 1's order; gate 0 warnings.
       - 39 rows: The Green Lantern (2019) #1–12 and Annual #1, Blackstars #1–3, Far Sector #1–12, Season Two #1–10, the 80th Anniversary Special.
       - The order equals stage 1's; independent pass 304 / 0 mismatches.
       - ★: 33 rows (Hal's Morrison run, and Far Sector for Jo).
       - 26 counterpart lines from other worlds are listed, not counted.
       - Research-Repo `22efa48`; it rebuilds offline, 20 of 20.
       - Tried in a scratch copy: build v13, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - **John's fix:** Season Two #10 loses Guy Gardner's cameo.
         - Guy's only line there is "Guy Gardner's Counterpart", linked to the generic Guy Gardner page (a disambiguation), so it's another world's counterpart.
         - A link with no reality now counts only through the DC Database's redirect. 29 such lines are now listed, not counted; only this tag changed.
       - **John's check:** every presence tag on every row built comes from a New Earth, Prime Earth or event-timeline link. 783 tags on 304 rows, 0 failures. It fails on the old rule (Season Two #10's Guy).
     - **John's standing rule (26 Nov):**
       - commit a sub-era without asking when its report has the order equal to stage 1's, the independent pass at 0 mismatches and no questions;
       - still ask about questions, decisions and every template PR;
       - stop before the go-live PR, so all of stage 2 can be checked in one pass (`CLAUDE.md`).
     - **Sub-era 12, Future State and Infinite Frontier: committed without asking (John's 26 Nov rule; a clean report).**
       - 18 rows: Future State: Green Lantern #1–2, Season Two #11–12, Green Lantern (2021) #1–12 and Annual #1, Dark Crisis: Worlds Without a Justice League – Green Lantern #1.
       - The order equals stage 1's; independent pass 322 / 0 mismatches; presence check 853 tags, 0 failures.
       - No ★. Built v14 (`fad370f7dadb`); gate 0 warnings.
       - **Notes:**
         - Future State's Lanterns count under the timeline rule.
         - Dark Crisis' dream-world Kyle is listed as another world's.
         - Jessica leads only the one-issue Annual (rated 2), so no hand-pick is proposed.
         - The Annual's placement note waits for T6.
     - **Sub-era 12's commit:** `8903ef5`, CI green.
     - **John's instructions (26 Nov)** (`CLAUDE.md`): back to back; commit clean sub-eras (up to three together) without waiting; three checks in every report; questions batched (four, or the end of stage 2); stop before the go-live PR.
       - The three checks are `stage2_checks.py`, in every sub-era's report, with every sub-era in its own section of `change-report-stage2.md`.
       - **Over stage 2:** 381 of 381 rows match their saved pages; every collection difference has its reason; 2 plain-text entries.
     - **Sub-era 13, Dawn of DC to today: approved (John's answers, 26 Nov) and committed.** Built v15 (`d056649cfacb`): 382 rows, 381 issues and the gap note; gate 0 warnings.
       - 59 rows: Green Lantern (2023) #1–40, War Journal #1–12, Knight Terrors: Green Lantern #1–2, and five one-shots and specials.
       - The order equals stage 1's; independent pass 381 / 0; presence check 1,026 / 0. No ★.
       - War Journal #1–2's credits are read from their pages (listed under an untitled story 2).
       - The Absolute Green Lantern gap note and legend line follow the approved plan.
       - The current status was checked 26 Nov: Green Lantern #41's page appeared as a stub; #42–43, Training Day and Lanterns have none.
       - Research-Repo `080c2f5`; it rebuilds offline, 23 of 23.
       - Tried in a scratch copy with all 13 sub-eras: v15, gate 0 warnings, harness 1764, layout 472, 0 failed.
       - **John's answers:**
         - Green Lantern (2023) #41: "Hold it, and check its page again in the pass before go-live: add it then if the page lists the story, on-sale date and appearances." It is recorded in `stage2-decisions.json` (`before_go_live`).
         - The gap note: June 2025, after Green Lantern (2023) #22.
   - **Stage 2 is complete: 13 sub-eras, 381 issues and one gap note** (21–26 Nov).
     - All 381 rows match their saved pages, and the presence check gives 1,026 tags, 0 failures.
     - `change-report-stage2.md` (Research-Repo) has every sub-era in its own section, for John's one-pass check.
   - **T6: done (Green Lantern #2, 26–27 Nov).**
     - **The template PR:** ASIMKARD/Pull-List-template#15 (`6d05dd8`), merged by John on 27 Nov as `e21c338`.
       - Harness 1844 and layout 490 in the template, 0 failed.
       - 32 bugs put back, each caught.
       - Five calls beyond the design, listed in the PR for John: a placed row must be in its target's era; gap notes keep their place in the release order; Table view leaves the line out; the order-date columns and the About copy; `date.order` beside `date.onsale` fails.
     - **Copied in (27 Nov):** every code file T6 changed was first checked identical to template `d5c1585`, then taken as it is from `e21c338`:
       - `app.js`, `styles.css`, `tools/build.py`, `tools/build_workbook.py`, `schema/dataset.schema.json`, `BUILD-NOTES.md`;
       - the tests and fixtures, including the new `9n-placement` and 11 `broken/` cases.

       `CLAUDE.md` takes the template's T6 data rule and records `e21c338`.
     - **Applied (Research-Repo `sessions/2026-11-26-green-lantern-2/`: `t6_apply.py`, `t6-placements.json`):**
       - **`date.order` on all 359 rows the DC Database leaves undated.** Each takes the ordering date stage 1 used: 358 from the GCD record (cited from the cached API response) and 1 from John's DC.com citation (the World's Finest Special). The 22 rows with a DC Database on-sale date keep it.
       - **`place` on two rows:**
         - Hal Jordan and the GLC: Rebirth #1, just before Green Lanterns: Rebirth #1 (John, 20 Nov);
         - Green Lantern (2021) Annual #1, just before #5 (the note says between #2 and #5; T6's first choice puts it nearest its own date).
       - Nothing else in the data changed (checked row by row).
     - **Built v16 (`4958a2209566`).** `--check` is fresh, and the gate gives 0 failures and 0 warnings. Harness 1843 and layout 490, 0 failed.
     - **`t6_check.py` → `t6-check.json`:** the order rebuilt from stage 1's approved order with the two placements equals the build, 381 of 381.
       - Each placed row sits just before its target, in its era.
       - Every issue has a release date.
       - Publication order has 0 neighbouring pairs in one cover month against their release dates (3 before T6), with 12 rows moved.
       - The Absolute gap note stays after Green Lantern (2023) #22 in both orders.
       - On the build before T6 the check fails: the reading order, both placements, and 359 rows undated.
     - **Wait for their stage:**
       - Blackest Night #0, after Green Lantern (2005) #43 at stage 5, replacing its `sortDate`;
       - Tales of the GLC: Guy Gardner #1, before Green Lantern Corps (2025) #13 at stage 3.
     - **Listed, not applied:**
       - Green Lanterns (2016) #14 and #50, which cross their own series;
       - the hedged Green Lantern Corps (2025) #1–3 note.
   - **T6's design** (approved 20 Nov), with four recommendations (`t6-design.md`):
     - "between A and B" lands nearest the row's own date;
     - the release date is `date.order` with a citation;
     - "before the epilogue of" places a row before the whole issue;
     - the "Placed after …" line shows.

   - **The pass before go-live: done (Green Lantern #2, 27 Nov).** Research-Repo `sessions/2026-11-26-green-lantern-2/`.
     - **The current status** (`status_check.py` → `status-2026-11-27.json`): the nine pages checked on 26 Nov were fetched fresh.
       - Green Lantern (2023) #41 now lists the story and the appearances (below).
       - #42 and #43 still have no pages, and neither do Lanterns or Tales of the Green Lantern Corps: Training Day.
       - Green Lantern Corps (2025)'s volume page names #23–24, which belong to stage 3.
       - Absolute Green Lantern names up to #22; it belongs to the Absolute tracker.
     - **Green Lantern (2023) #41, added (John, 27 Nov, question form: "Add it").**
       - The page (rev 4000700) lists the story ("First Light Part Three") and the appearances.
       - Its on-sale date is only the wiki's derived form (Day 25, no on-sale month), the same as #40's.
       - The GCD states 25 Nov 2026 (`gcd_status.py`).
     - **`add_gl41.py` → `gl41-report.json`:**
       - **The row:** cover January 2027, cited to the page, with the GCD's date as `date.order`.
       - **Credits:** Jeremy Adams; Scott Godlewski, Juan José Ryp and Szymon Kudranski. The page's "Szymon Kudrański" joins the canonical "Szymon Kudranski" by `creators.py`'s rule; the build had caught the two spellings.
       - **Arc:** First Light, part 3. The arc's credits are recounted over its pages as `spine.py` counts them; without #41 the recount reproduces the old list exactly.
       - **Presence:** Hal, Guy, Kyle and Jessica major; John Stewart and Simon Baz cameo (the page's "cameo" marker). All six are Prime Earth links, and nothing is listed as another world's.
       - **No ★ and no picks:** First Light is Essential (3).
       - **The span** follows the covers: 2004–2027.
     - **No collection holds #41 yet.**
     - **Built v17 (`5dd787a012e7`):** 383 rows, 382 issues and the gap note. `--check` is fresh, and the gate gives 0 failures and 0 warnings. Harness 1843 and layout 490, 0 failed.
     - **`gl41_check.py` → `gl41-check.json`:** every check passes.
       - The reading order is v16's with #41 just after #40, and nothing else moved.
       - Green Lantern (2023) #1–41 appear once each, in ascending order.
       - The row matches its page on revision, cover, writer and artists.
       - Every presence tag comes from a main-world line.
       - Publication order puts it in January 2027, after #40.
     - **`t6_check.py`, rerun:** still 0 problems. It lists #41 as the one row added since stage 1.
   - **Go-live is v1 (John, 27 Nov).** The plan's first deploy is v1, built as `main`'s would be: `main` has no `data.js`, so the version starts at 1.
     - The branch's `data.js` (v17) was removed and rebuilt.
     - Only `version` changed (17 → 1). The build hash (`5dd787a012e7`), the cache name, `sw.js`, `index.html` and the workbook are byte for byte the same.
     - `--check` is fresh, the gate passes, and harness 1843 and layout 490 have 0 failed.
     - The merge into `main` tags `v1` (`tools/version_tag.py`).
     - **`.nojekyll` added (27 Nov),** so Pages serves the files as they are, as `MIGRATING.md` step 8 says and Absolute's live repo has. The template has never carried it. The build, `--check`, the gate and both suites are unchanged (harness 1843, layout 490).
   - **Live: v1 (27 Nov).**
     - John merged ASIMKARD/Green-Lantern#1 as `7e5301e`. Its tree is the reviewed head `9a33753`, the merge was tagged `v1`, and the Pages deployment succeeded.
     - **Verified live by hash** (Research-Repo `sessions/2026-11-26-green-lantern-2/`, `verify_live.sh` → `live-verify-2026-11-27.tsv`): 248 of `main`'s 250 files are identical at `asimkard.github.io/Green-Lantern/`.
       - They include the app shell, `data.js` (live v1, build `5dd787a012e7`, 383 rows) and `sw.js`, the 12 fonts, the 3 icons, the manifest, `qrcode.js`, the workbook and `.nojekyll`.
       - The other 2 are `.github/workflows/*.yml`, which Pages never publishes (404).
     - John merged Research-Repo #7 (stage 2) and #8 (this session's folder).
   - **Stage 3, the Corps books (Green Lantern #2, from 28 Nov).** John's instructions, 28 Nov:
     - the volumes are Green Lantern Corps (2006, 2011, 2025), Recharge, Emerald Warriors, New Guardians, Lost Army, Edge of Oblivion and War of the GLs: Aftermath;
     - work on a branch from `main` (`7e5301e`, v1), the way stage 2 did;
     - apply Tales of the GLC: Guy Gardner #1, just before Green Lantern Corps (2025) #13;
     - stop before the stage's go-live PR (v2).
     - **The research:** Research-Repo `sessions/2026-11-26-green-lantern-2/`. The scripts are ports of stage 2's, reading Green Lantern #1's folder and writing nothing there:
       - `stage3.py` adds the stage-3 rows of a sub-era to the rows as committed, by stage 2's rules, plus T6's cited ordering dates, and builds with this repo's `tools/build.py`;
       - `verify_order3.py` is the independent pass, with John's decisions since stage 1 as inputs;
       - `stage3_checks.py` and `report_stage3.py` give the three checks and the reports; the collections check counts both stages' rows;
       - `stage3-decisions.json` holds each sub-era's status and the placement.
     - **Sub-eras 1–3: committed together** (clean reports; one test run). Built v2 (`1b4c15179c53`); 426 rows; gate 0 warnings; harness 1843, layout 490, 0 failed.
       - **Rebirth, 18 rows:** Green Lantern Corps: Recharge #1–5, Green Lantern Corps (2006) #1–13.
       - **The Sinestro Corps War, 13 rows:** Green Lantern Corps (2006) #14–26.
         - ★ the six SCW chapters, #14–19, with their per-Lantern picks.
         - Two cross-month notes already agree, so nothing moves.
         - #14 and #15 have none of the ten characters in their Appearances; they're named only in the synopsis.
       - **Secret Origin to Agent Orange, 12 rows:** Green Lantern Corps (2006) #27–38.
       - **Each:** the order equals stage 1's, with the placements; the independent pass gives 400, 413 and 425 checked, 0 mismatches.
         - Rows match their pages (18/18, 13/13, 12/12).
         - Every collection difference has its reason.
         - The presence check passes with 0 failures.
         - No committed row and no committed pick changed.
     - **Sub-eras 4–6: committed together** (clean reports; one test run). Built v3 (`f2e972481f1d`); 466 rows; gate 0 warnings; harness 1843, layout 490, 0 failed.
       - **Blackest Night, 8 rows:** Green Lantern Corps (2006) #39–46.
       - **Brightest Day, 18 rows:** Green Lantern Corps (2006) #47–57, Emerald Warriors #1–7.
       - **War of the Green Lanterns, 14 rows:** Green Lantern Corps (2006) #58–63, Emerald Warriors #8–13, War of the Green Lanterns: Aftermath #1–2.
       - **Each:** the order equals stage 1's; the independent pass gives 433, 451 and 465 checked, 0 mismatches; rows match their pages; the presence check gives 0 failures; no committed row or pick changed.
     - **Sub-eras 7–9: committed together** (clean reports; one test run). Built v4 (`74f8d19cefe9`); 565 rows; gate 0 warnings; harness 1843, layout 490, 0 failed.
       - **The New 52: to the First Lantern, 44 rows:** Green Lantern Corps (2011) #0–20 and Annual #1, New Guardians #0–20 and Annual #1.
         - The two #0s are flagged SPECIAL_NUMBERING with stage 1's reason.
         - One cross-month note already agrees.
         - Three "Mentioned" lines, linked to "Green Lantern (Hal Jordan)", are listed, not counted.
       - **Lights Out to Godhead, 44 rows:** Green Lantern Corps (2011) #21–40 and Annual #2, New Guardians #21–40 and Annual #2, the two Futures End one-shots. Their Futures End tags count under the timeline rule.
       - **Renegade and the Lost Army, 11 rows:** The Lost Army #1–6, Edge of Oblivion #1–5.
       - **Each:** the order equals stage 1's; the independent pass gives 509, 553 and 564 checked, 0 mismatches; rows match their pages; the presence check gives 0 failures; no committed row or pick changed.
     - **Sub-eras 10 and 13: committed together** (clean reports; one test run). Built v5 (`a28e591a1d64`); 588 rows (587 issues and the gap note); gate 0 warnings; harness 1843, layout 490, 0 failed.
       - **Hal Jordan and the Corps; Green Lanterns, 1 row:** Edge of Oblivion #6. By on-sale date (8 Jun 2016) it reads between Green Lanterns: Rebirth #1 (1 Jun) and Green Lanterns #1 (15 Jun), as in stage 1's approved order.
       - **Dawn of DC to today, 22 rows:** Green Lantern Corps (2025) #1–22.
         - **Placement:** Tales of the GLC: Guy Gardner #1 now reads just before #13 (John, 28 Nov; T6).
         - **The order fix:** Green Lantern (2023) #41's `seq` goes from 1 to 2, so First Light part 3 follows part 2 (Green Lantern Corps (2025) #22) in January 2027. The DC Database story titles and the GCD's dates (11 and 25 Nov 2026) agree, so the chapter-order rule settles it. It is the stage's only change to a committed row. With the fix taken out, the order check fails at those two rows.
         - One cross-month note already agrees.
       - **Each:** the order equals stage 1's, with the placements; the independent pass gives 565 and 587 checked, 0 mismatches; rows match their pages; the presence check gives 0 failures.
     - **Stage 3 is complete: 205 Corps rows in 11 sub-eras, no questions** (sub-eras 11 and 12 have no stage-3 rows). `change-report-stage3.md` (Research-Repo) has every sub-era in its own section, for John's one-pass check.
     - **Pushed (29 Nov),** after John merged Green-Lantern #2 and Research-Repo #9. The stage-3 commits were put on top of the new `main` (`07bfc3b`); the content is identical.
       - Sub-eras 1–3: `d746194`; 4–6: `e654622`; 7–9: `b2dc712`; 10 and 13: `e99222d`; the v2 rebuild: `4d44d95`.
     - **One more placement (John, 29 Nov): Edge of Oblivion #6 just before Hal Jordan and the GLC: Rebirth #1,** so Green Lanterns: Rebirth #1 leads straight into Green Lanterns #1 again.
       - **John's sources, three online reading orders:**
         - DC U Guide's page for Edge of Oblivion #6 ("next in Hal Jordan and the Green Lantern Corps: Rebirth #1");
         - CBR's "Untangling the continuity behind Hal Jordan and the Green Lantern Corps #1";
         - Comic Book Wire's Guy Gardner reading order.
       - This session's network refuses those hosts (HTTP 403), so his citation stands, as for dc.com in stage 1. It is recorded in Research-Repo's `stage3-decisions.json`.
       - **Reading order:** Edge of Oblivion #5 → #6 → Hal Jordan and the GLC: Rebirth #1 → Green Lanterns: Rebirth #1 → Green Lanterns #1. Publication order keeps #6 at its release date (8 Jun 2016).
       - **Checks:** the independent pass gives 587 checked, 0 mismatches, and no other committed row changed.
     - **Go-live is v2:** rebuilt against `main`'s `data.js` (v1). Build `b6c6e936c967`: 588 rows, four placements. `--check` is fresh, the gate passes, and harness 1843 and layout 490 have 0 failed.
     - **Live: v2 (30 Nov).**
       - John merged ASIMKARD/Green-Lantern#3 as `e921623`. Its tree is the reviewed head `a55f1f4`; the `v2` tag points at the merge commit; the Pages deployment and CI on `main` succeeded.
       - **Verified live by hash** (Research-Repo `live-verify-2026-11-30.tsv`): 248 of 250 files are identical. The live `data.js` is v2, build `b6c6e936c967`, with 588 rows and 4 placements. The other 2 are `.github/workflows/*.yml`, which Pages never publishes.
       - John merged Research-Repo #10 (stage 3's research).
   - **Stage 4, the spectrum books (Green Lantern #2, from 30 Nov).** The plan was sent and approved: "Go: stage 4 approved as planned". John checked all 91 issues and the 8 sub-era counts against stage 1.
     - **The research:** Research-Repo `sessions/2026-11-26-green-lantern-2/`. The scripts are stage 3's, as stage-4 copies: `stage4.py`, `verify_order4.py`, `stage4_checks.py`, `report_stage4.py`, `stage4-decisions.json`.
     - **The three notes left unapplied,** recorded in John's wording (30 Nov), each quoted from its page:
       - Red Lanterns #21: "during" Green Lantern (2011) #21;
       - Final Crisis: Rage of the Red Lanterns #1: "in between Final Crisis #1 and #2", and Final Crisis isn't in the tracker;
       - Blackest Night: Tales of the Corps #2: the hedged note about Bleez's origin.
     - **Sub-eras 2–4: committed together** (the Sinestro Corps War, Secret Origin, Blackest Night; clean reports; one test run). Built v3 (`99e1b71c8b94`); 597 rows; gate 0 warnings; harness 1843, layout 490, 0 failed.
       - **The Sinestro Corps War, 5 rows:** the Sinestro Corps Special (★, opens the sub-era, with picks for Hal, John, Guy and Kyle), and Tales of the Sinestro Corps: Parallax, Cyborg Superman, Superman-Prime and Ion. Ion's note already agrees. The "Sinestro" strand arrives; with four strands, the sweep finds every control fitting at 320 px.
       - **Secret Origin to Agent Orange, 1 row:** Final Crisis: Rage of the Red Lanterns #1. Its arc is shared with committed rows, and no committed pick changed.
       - **Blackest Night, 3 rows:** Blackest Night: Tales of the Corps #1–3.
       - **Each:** the order equals stage 1's; the independent pass gives 592, 593 and 596 checked, 0 mismatches; rows match their pages; the presence check gives 0 failures.
     - **Sub-eras 5, 7 and 8: committed together** (Brightest Day, the New 52, Lights Out to Godhead; clean reports; one test run). Built v4 (`526efacc2d44`); 666 rows; gate 0 warnings; harness 1843, layout 490, 0 failed.
       - **Brightest Day, 1 row:** Green Lantern: Larfleeze Christmas Special #1. The "Larfleeze" strand arrives, the fifth.
         - **The chips at 320 px (John, 30 Nov: "If the strand chips don't fit at 320 px, stop and ask me").** Measured in real Chromium through `test/layout/lib.js`, before the commit: every skin (paper, newsprint, pull, night), at 320 and 360 px, with default and with large text and buttons.
         - All five chips fit inside every box that clips them, each is at least 24 × 24 px, and the page never gets wider. They take 3 rows at 320 px and 2 at 360 px. The layout sweep agrees.
       - **The New 52, 21 rows:** Red Lanterns (2011) #1–20 and #0. #0 reads after #12 by its cover date (flagged, as the other September 2012 #0s). 13 rows tag none of the ten characters: it is Atrocitus's book, and the Red Lanterns strand carries them.
       - **Lights Out to Godhead, 47 rows:** Red Lanterns #21–40, the Annual and Futures End; Larfleeze #1–12; Sinestro #1–11, the Annual and Futures End. (Commit `6d65d92`'s message leaves out the Sinestro Annual; the row is in it.) Red Lanterns #21's "during" note is listed, not applied. Guy Gardner's Futures End line counts as that event's own timeline; three "Mentioned" lines with no reality are listed, never counted.
       - **Each:** the order equals stage 1's; the independent pass gives 597, 618 and 665 checked, 0 mismatches; rows match their pages; the presence check gives 0 failures; no committed row or pick changed. Every collection difference has its reason in the report.
     - **Sub-eras 9 and 11: committed together** (Renegade, The Green Lantern; clean reports; one test run). Built v5 (`c229fc05bbb9`); 679 rows; gate 0 warnings; harness 1843, layout 490, 0 failed.
       - **Renegade, 12 rows:** Sinestro (2014) #12–23.
       - **The Green Lantern, 1 row:** Sinestro: Year of the Villain #1.
       - **Each:** the order equals stage 1's; the independent pass gives 677 and 678 checked, 0 mismatches; rows match their pages; the presence check gives 0 failures; no committed row or pick changed.
     - **All 8 sub-eras are committed: 91 rows, no questions.**
     - **The current status (30 Nov),** from the DC Database (Research-Repo `status_check4.py`, `status_check.py`):
       - **The spectrum books:** every page under 13 prefixes (Red Lantern, Sinestro, Larfleeze, Agent Orange, Atrocitus, the Tales books, Lanterns and others): 204 pages, whose issue and volume pages make 20 volumes.
         - For all 16 of stage 4's volumes, the issue pages that exist are exactly the issues stage 4 holds.
         - Outside the scope: Tales of the Green Lantern Corps (1981) and its Annual (1985), both before the tracker's first era; and a Tales of the Sinestro Corps page with no issue pages.
         - No new Red Lanterns, Sinestro or Larfleeze volume.
       - **The GL books:** Green Lantern (2023) #42 and #43 still have no pages, and neither do Lanterns or Tales of the Green Lantern Corps: Training Day.
         - Green Lantern (2023) #41's page has a newer revision (4005136). Of what the tracker reads, only the penciller's name changed: "Szymon Kudranski", now without the accent, which is already the tracker's canonical name. Nothing changes.
     - **For John's one-pass check:** `change-report-stage4.md` (Research-Repo). It opens with the stage as a whole: 91 rows, no questions, the three unapplied notes, the chip measurements and the current status. Then each sub-era has its own section, with the three checks and the presence check.
     - **Go-live is v3:** rebuilt against `main`'s `data.js` (v2); only the version changes. Build `c229fc05bbb9`: 679 rows, four placements (all from earlier stages).
       - `--check` is fresh, the gate passes, and harness 1843 and layout 490 have 0 failed.
       - The independent pass on Green-Lantern's own build gives 678 checked, 0 mismatches.
     - **Two presence fixes in rows already live (John, 30 Nov), folded into go-live v3.** "Stage 4 is approved, but don't open the go-live PR yet."
       - **The heading with trailing markup (a bug).** Green Lantern Corps (2006) #13's page writes its headings as `'''Featured Characters:'''<br />`, and the heading pattern required the line to end at the closing quotes, so the whole list was skipped. A trailing `<br />` is now accepted, and the row gains Guy Gardner, major.
       - **The team line (John's decision: "Cameo, like the team").** A character listed under a team's line takes that line's cameo or no-tag markers. A character listed under another character keeps his own grade: Simon Baz under Krona's spirit stays minor. PLAN.md §1 has the sentence.
       - **Where:** Research-Repo `appearances4.py`, stage 4's copy; stage 3's files stay as they are. A team is a DC Database page made with the Team or Organization template: the Green Lantern Corps is an "Organization". Stage 4's scripts now read `appearances4.json`.
       - **The re-grade** (`regrade4.py`) covers all 678 rows. It changes exactly the 18 tags and the one pick John listed, and nothing else:
         - 17 tags go from minor to cameo;
         - Green Lantern Corps (2006) #13 gains Guy Gardner, major;
         - John Stewart's pick at Green Lantern (2005) #43 goes, since picks need major or minor.
       - **The bug-back proofs** (`presence4_bugback.py`). Each case fails the check:
         - with the old heading pattern, GLC #13 is missed;
         - without the team line, the 17 tags and the pick are missed;
         - if a character's line passed its markers too, Simon Baz goes to cameo twice;
         - with both bugs put back, the re-grade equals the committed rows exactly (0 changes).
         - The fixed rule passes again.
       - **Left as it was in that round, and listed:** Hal Jordan in Green Lantern (2005) #43 stayed minor. His "Spectre (Hal Jordan)" line sits under the text line "In Black Hand's vision {{flashback}}", which isn't a team. Go-live v3 was rebuilt with the fixes as `99868a9` (build `e98b6094b5ed`).
     - **The scene label (John's decision, 30 Nov: "Cameo").** John checked the first round against `cb1546e`: exactly the 18 tags and the one pick.
       - **The rule:** a plain-text line under a heading (a scene label with no character link, such as "In Black Hand's vision {{flashback}}") passes its cameo or no-tag markers to the lines under it, like a team line. A character's line still passes nothing. PLAN.md §1 has the sentence.
       - **The re-grade on top of `99868a9`:** all 678 rows, with exactly the expected change and nothing else. Green Lantern (2005) #43's Hal Jordan goes from minor to cameo, and his pick there goes. GL #43 then has no per-Lantern picks and keeps its overall ★.
       - **Both rounds together, against `cb1546e`:** 19 tags and 2 picks, exactly the two lists combined.
       - **The bug-back proof** (`presence4_scene_bugback.py`). Both cases fail the check:
         - with a scene label passing nothing again, GL #43 is missed;
         - if a character's line passes its markers too, Simon Baz goes to cameo twice.
         - The fixed rule passes again.
     - **Go-live v3, rebuilt with every fix** against `main`'s v2: build `7fc2737a8696`, 679 rows.
       - All 678 rows' tags, picks and ★ were read back from the built `data.js`, and they equal the re-graded rows.
       - `--check` is fresh, the gate gives 0 warnings, and harness 1843 and layout 490 have 0 failed.
       - The independent pass gives 678 checked, 0 mismatches.
     - **Live: v3 (30 Nov).**
       - The PRs: ASIMKARD/Green-Lantern#4 (go-live v3) and ASIMKARD/Research-Repo#11 (stage 4's research and the presence fixes).
       - John merged ASIMKARD/Green-Lantern#4 as `40d78ea`. Its tree is the reviewed head `1d33c93`, and the `v3` tag points at the merge commit ("Readable version v3 (build 7fc2737a8696)"). The Pages deployment succeeded.
       - **Verified live by hash** (Research-Repo `live-verify-2026-11-30-v3.tsv`): 248 of 250 files are identical.
         - The live `data.js` is version 3, build `7fc2737a8696`, with 679 rows (678 issues and the Absolute gap note), 4 placements and 5 strands.
         - The other 2 are `.github/workflows/*.yml`, which Pages never publishes.
       - John merged ASIMKARD/Research-Repo#11.
   - **Stage 5, the canonical events (Green Lantern #2, from 30 Nov).**
     - **The plan and T3's design note** went to John first: Research-Repo `stage5-plan.md` and `t3-design.md`.
       - A finding while planning: the template read an event-only chapter first in its cover month, whatever the event's order. A scratch build with a test event showed it.
     - **John's decisions (30 Nov),** recorded in Research-Repo `stage5-decisions.json`:
       - Q1, "T8 template fix": each tie-in reads right after the event chapter before it. Its own template PR, with tests and each new check proved by putting the bug back.
       - Q2, "All 66": every Brightest Day banner-title issue goes in the Complete view.
       - Q3: tag only `green-lantern` for now.
       - Q4, "Latest change wins": unmarking included.
       - **T3 timing, "iPhone test first":** don't build T3 yet. A tiny test first: two pages on one site, each with its own manifest, each writing a timestamped value and showing the other's.
         - It must tell John three things: Safari tab to Safari tab, Safari to a Home Screen app, and Home Screen app to Home Screen app.
         - T3 is built as designed if sharing works; if not, John gets options.
       - **The order of work:** the iPhone test kit; T8 (John merges it, then Green Lantern copies it); the 34 rows sub-era by sub-era on clean reports; the event report; the status check; the v4 rebuild against `main`'s v3. Stop before the go-live PR.
     - **The iPhone test kit:** ready in Research-Repo `iphone-storage-test/` and tested in Chromium.
       - Two pages, `a/` and `b/`, each with its own manifest and icons.
       - Each shows a storage ID made once per storage, its own last value, and the other page's (when and where it was written).
       - It waits for the throwaway repo John creates.
     - **T8:** ASIMKARD/Pull-List-template#16, template `5210f5f`; harness 1863 (+19), layout 490; 10 bugs put back, each caught.
     - **T8 copied in (1 Dec).** John merged ASIMKARD/Pull-List-template#16 as `3241eb8`.
       - Copied unchanged: `tools/build.py`, `schema/dataset.schema.json`, `test/suites/50-events.test.js`, `BUILD-NOTES.md` and `events/README.md`. Green Lantern's copies equalled the template's before T8, byte for byte.
       - `CLAUDE.md` takes T8's data rule and records "T8 at `3241eb8`".
       - With no events yet, the build is still v3 `7fc2737a8696`, and no generated file changes.
       - `--check` is fresh and the gate passes; harness 1862 (+19, `50-events`) and layout 490, 0 failed.
     - **The storage test:** ASIMKARD/storage-test, branch `claude/serene-fermi-1io9gs` (`0f11b5c`), holds the kit. John allowed edits there for the storage test only.
       - The session's proxy refuses GitHub's Pages API, so John turns Pages on (Settings → Pages, deploy from that branch, root).
       - The site will be asimkard.github.io/storage-test/. T3 waits for his three answers.
     - **The iPhone test and T3 (John, 3 Dec).** From John's screenshots:
       - **Safari tab to Safari tab:** shared; A and B show one storage ID, 1XH9.
       - **Safari to a Home Screen app:** not shared. App A has its own ID, XI5Y, and Safari's B never shows the app's value.
       - **Home Screen app to Home Screen app:** not shared. App A is XI5Y and app B is A0LS, and neither sees the other.
       - So on iOS each Home Screen app keeps its own storage, and T3 as designed would work only between Safari tabs.
       - **John, "Park it":** no T3 for now. When a second tracker shares issues with Green Lantern, build an import version instead: one tracker imports another's backup or code and marks the shared issues by `issueId`. That works from the Home Screen.
       - **Records:** Research-Repo `stage5-decisions.json` (`iphone_test`, `t3`) and `t3-design.md`, marked parked with the reason. John is deleting ASIMKARD/storage-test; the kit stays in Research-Repo.
       - **Stage 5 carries on without T3:** the 34 rows, the event report, the status check, then the v4 rebuild, stopping before the go-live PR.
     - **The 34 rows: all three sub-eras committed together** (clean reports; one test run).
       - **The scripts** are stage 4's, as stage-5 copies: `stage5.py`, `verify_order5.py`, `stage5_checks.py` and `report_stage5.py`. They read `appearances4.json` and `stage5-decisions.json`.
       - Built v4 (`361e1e4b06bd`): 713 rows, five placements. The gate gives 0 warnings; harness 1862, layout 490, 0 failed.
       - **Blackest Night, 9 rows:** Blackest Night (2009) #0–8. #1–8 are ★ (the core path), with picks for Hal, John, Guy and Kyle.
         - **#0** reads just after Green Lantern (2005) #43, by a `place` citing John's 19 Nov decision and its evidence: GL #43 ends with Black Hand becoming the first Black Lantern, #0 ends where #1 starts, and Blackest Night Saga prints #43, #0, #1.
         - Stage 1's `sortDate` is gone (T6 refuses both). Its release date stays 2 May 2009 (ComicList), so Publication order keeps it in its June 2009 cover month, and the reader sees "Placed after Green Lantern (2005) #43".
         - **The check,** read back from the build: the `place` is written, the `sortDate` is gone, #0 sits right after its target, and its release is in its cover month.
         - **Proved by putting four bugs back** (`bn0_bugback.py`): no `place`; placed by its cover month; `sortDate` kept beside the `place`; the wrong side. Each was caught.
         - Without the `place`, the order check alone still passed, because the old `sortDate` held the position. Only the new check caught it.
       - **Brightest Day, 21 rows:** Brightest Day (2010) #0–20. 13 of them tag none of the ten characters.
       - **War of the Green Lanterns, 4 rows:** Brightest Day #21–24, in that sub-era by stage 1's arcs.
       - **Each:** the order equals stage 1's with the placements; the independent pass gives 687, 708 and 712 checked, 0 mismatches; rows match their pages; the presence check gives 0 failures; no committed row or pick changed.
       - **No live row's tags or picks change** (`regrade4.py --expect=none`): all 712 rows re-graded by stage 4's rule give 0 tag changes and 0 pick changes.
     - **The event report, steps 1 and 2 done (Research-Repo `c981cfd`, `92dac86`).**
       - **Step 1, the chapters** (`events5.py` → `events5-chapters.json`): every event's chapters, read from its DC Database page.
         - **The sources:** the named sections, or the page's `| Issues =` field (Sinestro Corps War, Lights Out, Godhead), or, for Uprising, whose page lists none, the issue pages' own Event field.
         - **304 chapters, all resolved, none guessed:**
           - Sinestro Corps War 16, Blackest Night 77, Brightest Day 127, War of the Green Lanterns 14, Wrath of the First Lantern 16, Rise of the Third Army 23, Lights Out 5, Godhead 20, Uprising 6;
           - 126 are event-only: Blackest Night 47, Brightest Day 75, Godhead 4.
         - **For John (saved for the report):**
           - Brightest Day's page lists 99 crossover issues and a 3-issue Aftermath (75 event-only), not the 66 the plan estimated. The plan had missed its `{{c|Series #N}}` entries.
           - Green Lantern (2005) #26 names the Sinestro Corps War in its Event field, and #39–42 name Blackest Night, but neither event page lists them.
       - **Step 2, release dates** (`events5_gcd.py` → `events5-gcd.json`): 119 of the 121 event-only chapters without a DC Database on-sale date have a cited GCD date.
         - fetch_gcd.py's rules are used, with four recorded fallbacks: a missing StartYear; the GCD's spellings ("/", "&"); one of several series holding every number; legacy numbers in a later series.
         - Undated: Green Arrow and Black Canary #30 and New Gods: Godhead #1.
     - **John, 3 Dec:**
       - he checked `4a79ef6`;
       - Brightest Day: "include all 75" ("All 66" chose the rule, so the count follows the page);
       - The Search for Swamp Thing, GL (2005) #26 and #39–42 go to him as questions;
       - settle the two undated chapters from the GCD if possible.
     - **Steps 3 and 4 done (Research-Repo `c44d071`, `8f4e853`): the event report went to John on 3 Dec** (`change-report-stage5-events.md`).
       - **The two undated chapters:** dated from the GCD, each matching its page on cover month and story title.
         - Green Arrow and Black Canary #30 is filed as "Green Arrow" (2010) #30, the retitled series: 24 Feb 2010.
         - Green Lantern/New Gods: Godhead #1: 1 Oct 2014.
       - **The order** (`events5_order.py`):
         - the tracker's chapters keep the tracker's order, and all 24 part-numbered stories agree with it;
         - New Gods: Godhead #1 opens Godhead by its part numbering, and Doom Patrol #4 follows Blackest Night #4 by its note;
         - collections (`collections5.py`, judged around each pair) settled none;
         - the reading step on 90 same-day pairs: 1 picks up (as ordered), 50 no link, 39 can't be told (a synopsis is missing).
       - **The drafts** (`events/<id>.json`, 304 chapters), built in a scratch copy of Green-Lantern:
         - v5, 839 rows; every event reads in its own order (T8); the tracker's 712 rows are unmoved; no chapter is in two events;
         - Essential 713 (Godhead #1 is core), Complete 838;
         - harness 1871, layout 490;
         - the Essential/Complete controls fit at 320 and 360 px in every skin (`events-toggle-320.js`);
         - one mononym to add: "Justiniano".
       - **Questions for John:**
         1. The Search for Swamp Thing;
         2. GL (2005) #26 in the Sinestro Corps War;
         3. GL #39–42 in Blackest Night;
         4. Godhead's Red Lanterns #36 and Infinity Man and the Forever People #5, ordered by one collection;
         5. "Complete view adds N" doesn't show in Essential view for Blackest Night or Brightest Day (A: template change T9; B: the core arc; C: leave it).
     - **John's answers (3 Dec):**
       - Q1, "Include it": The Search for Swamp Thing, Complete view only;
       - Q2–3, "Follow the event pages": GL (2005) #26 and #39–42 stay out;
       - Q4, "Follow the reading orders": Godhead's three Infinity Man and the Forever People tie-ins go in DC's scheduled slots (#4 after New Guardians #35, #5 after GLC #36, #6 after GLC #37);
       - Q5, "Fix it, T9".
       - **The sources** he cited (DCU Guide, Comic Book Reading Orders, Comic Book Herald) are unfetched here: the agent proxy refuses them, and the web-fetch tool was refused by the session's permission check. His citations stand.
       - **The DCU Guide comparison** of Blackest Night and Brightest Day: dcuguide.com is refused here, so John runs it from Research-Repo `events5-for-comparison.md`. Every difference goes to John as a question; nothing moves meanwhile.
     - **The events committed (Research-Repo `d2df548`):**
       - `events/<id>.json`, nine files with 304 chapters;
       - `dataset.json`: `events` (each with its era and an arc for its tie-ins), the nine tie-in arcs (EVENT, Everything, Optional, importance 1), and "Justiniano" in `creatorMononyms`.
       - **Built v5** (`53e61475ab52`): 839 rows, 9 events; Essential 713, Complete 838.
       - **The checks:** every event reads in its own order (T8); the tracker's 712 rows keep their order. The gate gives 0 warnings; harness 1871, layout 490, 0 failed.
     - **T9 in the template (3 Dec): Pull-List-template `7c442ab`, open as ASIMKARD/Pull-List-template#17, CI green.**
       - **What it does:** the "Complete view adds N" note also heads the arc of the event's first chapter the tracker has, naming the event (`data.js` `events[].first`).
       - **What it changes here:** Blackest Night's and Brightest Day's own arcs have 0 Essential rows (47 and 75 Complete-only), so their notes go on:
         - Green Lantern (2005) #43's arc: "Blackest Night: Complete view adds 47 issues";
         - Brightest Day (2010) #0's arc: "Brightest Day: Complete view adds 75 issues".
         Godhead's goes on Green Lantern (2011) #35's arc. The other six events add 0, so they show no note.
       - **Its checks:** harness 1885 (+22), layout 508 (+18), 0 failed; 10 bugs put back, each caught (Research-Repo `t9-bugback.py`, `5e68c53`).
     - **The status check (3 Dec), nothing new** (Research-Repo `status_check5.py` → `status-stage5-2026-12-03.json`, `4bc91d9`; in `change-report-stage5.md`):
       - the nine event pages are at the revisions the drafts read, listing the same chapters;
       - all 304 chapter pages are at the revisions their dates cite, with the same dates;
       - the 58 volumes: 9 are one-shots with an issue page only. Of 313 nearby issue pages, the only ones naming an event but not listed are the four John settled on 3 Dec (GL (2005) #26, #40–42);
       - no Starbreaker Supremacy or First Light event page;
       - no Green Lantern (2023) #42, Green Lantern Corps (2025) #23, Lanterns or Training Day.
     - **John's comparison (3 Dec, "Move all four"):**
       - **The DCU Guide** has no Blackest Night or Brightest Day chronology: its event pages link to one, but the page doesn't exist.
       - **Blackest Night:** John compared the drafts with Comic Book Herald's and Comic Book Reading Orders' orders. They agree with each other on 8 of 29 tie-ins, and the draft differed on 4 of those 8. His rule: follow the two where they agree, as for Godhead; every other tie-in keeps its release-date order. Both sources are recorded as unfetched (the proxy answers CONNECT 403, rechecked 3 Dec).
         - Blackest Night: Titans (2009) #1 just before Green Lantern (2005) #45 (the same day; its page says it runs concurrently with Blackest Night #1–2, rev 3964504);
         - Blackest Night: Titans (2009) #2 just before Green Lantern (2005) #46 (the same day);
         - Catwoman (2002) #83 right after Green Lantern (2005) #46;
         - Blackest Night: The Flash (2010) #2 just before Green Lantern Corps (2006) #44 (the same day).
       - **Brightest Day:** no change. Comic Book Reading Orders lists each series as a block, so it is a checklist, not an interleaved order.
       - **Applied** (Research-Repo `db01f7a`: `events5_order.py`, John's places in `stage5-decisions.json`):
         - only `events/blackest-night.json` changes, and only these four chapters' places; every other chapter keeps its order;
         - each now reads next to the issue John named; the tracker's 712 rows keep their order; every event reads in its own order;
         - built v6 (`4a4016c190fa`), equal to the scratch build;
         - two new same-day neighbours (Secret Six #17 → The Power of Shazam! #48; Green Lantern Corps (2006) #44 → The Phantom Stranger #42): no collection holds either pair, and the reading step can't tell either one (no synopsis), so the release-date order stands (Group A). 0 questions.
     - **T9 copied in (3 Dec).** John merged ASIMKARD/Pull-List-template#17 as `9a33acb`.
       - **The files:** `tools/build.py`, `app.js`, `test/suites/50-events.test.js`, `test/suites/9d-story-filters.test.js`, `test/layout/10-sweep.test.js`, `BUILD-NOTES.md` and `events/README.md`. Before the copy, each was byte for byte the template's before T9 (`3241eb8`); after it, each is the template's `9a33acb`.
       - `CLAUDE.md` takes T9's data rule, so its data rules equal the template's, and records "T9 at `9a33acb`".
       - **Built v7** (`142522a2cb6d`); the gate gives 0 warnings.
       - **In Essential view** (the real page in jsdom, both frames, every card open):
         - "Blackest Night: Complete view adds 47 issues" heads Green Lantern (2005) #43's arc;
         - "Brightest Day: Complete view adds 75 issues" heads Brightest Day (2010) #0's arc;
         - Godhead's note is on its own arc (New Gods: Godhead #1) and on The Life Equation, "Godhead: Complete view adds 3 issues";
         - no runtime errors.
       - **Tests:** harness 1893 (+22, T9's own), layout 508 (+18, T9's own), 0 failed.
     - **Go-live is v4:** rebuilt against `main`'s `data.js` (v3). Only the version changes from v7: build `142522a2cb6d`, 839 rows (838 issues and the Absolute gap note), 9 events.
       - `--check` is fresh, the gate gives 0 warnings, and harness 1893 and layout 508 have 0 failed.
       - **The independent pass** (Research-Repo `398efd9`):
         - `verify_order5.py --tracker-only`: the tracker's 712 rows, rebuilt from the pages, 0 mismatches. The other 126 issues are the event files' chapters.
         - `verify_events5.py`, new, from the event files and the written rules alone, 0 problems:
           - all 304 chapters are in the build once, and each event reads in its own order;
           - the 125 chapters the tracker lacks that don't open their event read right after their chapter, in its era; Godhead #1 opens Godhead in the stated era, in its cover month;
           - each lacked chapter keeps its cover month in Publication order;
           - the live v3 rows (678) keep their order;
           - each event's `first` (T9) is right.
         - **Proved by putting 8 bugs back** (`verify_events5_bugback.py`), each caught:
           - a tie-in one place late;
           - a tie-in away from its chapter;
           - a tie-in in another era;
           - the first chapter outside its cover month;
           - a tie-in moved in Publication order;
           - a chapter missing;
           - `first` on the wrong row;
           - a live row moved.
       - CI is green on `9f200f2`, and the tag dry run said "would tag 9f200f2 as v4 (was v3 at 40d78ea)".
       - **John's one-pass check (3 Dec):** "I've checked 9f200f2 in one pass and it's clean." He asked for the go-live PR and Research-Repo's stage-5 PR once CI was green.
     - **Live: v4 (4 Dec).**
       - **The PRs:** ASIMKARD/Green-Lantern#5 (go-live v4) and ASIMKARD/Research-Repo#12 (stage 5's research).
       - **The merge:** John merged ASIMKARD/Green-Lantern#5 as `a42e73e`.
         - Its tree is the reviewed head `9f200f2`.
         - The `v4` tag points at the merge commit ("Readable version v4 (build 142522a2cb6d)").
         - The Pages deployment, the version tag and CI all succeeded.
       - **Verified live by hash** (Research-Repo `live-verify-2026-12-04-v4.tsv`, `d959a10`): 257 of 259 files are identical.
         - The live `data.js` is version 4, build `142522a2cb6d`, with 839 rows, 9 events and 5 placements. Essential view has 713 issues; Complete view, 838.
         - The other 2 are `.github/workflows/*.yml`, which Pages never publishes.
       - **Research-Repo:** John merged #12 (stage 5's research) as `0f639e3`.
     - **The event masters (4 Dec):**
       - **The PR:** John asked for the template's events PR. ASIMKARD/Pull-List-template#18 (`575259d`) puts the nine event files, byte for byte, in the template's `events/`. CI was green.
       - **The merge:** John merged it as `42883f2`.
       - **The hashes:** each master's sha256 on template `main` equals this repo's file on `main`, and starts with the hash this build carries: 9 of 9 (Research-Repo `event-masters-hashes-2026-12-04.tsv`).
     - **Stage 6's plan** (Research-Repo `stage6-plan.md`) went to John on 4 Dec.
6. **Stage 6, the pre-2004 landmarks (Green Lantern #2).**
   - **John approved it (5 Dec), with these decisions** (Research-Repo `stage6-decisions.json`). The total is 55 rows in 16 arcs:
     - **Hard-Traveling Heroes, "As collected":** 17 rows. Green Lantern (1960) #76–87 and #89, plus the backups in The Flash #217–219 and #226.
     - **The bridges, all three:** Green Lantern (1990) #51, The Final Night #4 and Day of Judgment #5.
     - **Emerald Knights, "As collected":** #100–106 and Green Arrow (1988) #136.
     - **Q3–Q6, as recommended:** Secret Files left out; LANDMARK in Pull's fallback grey; one "Landmarks, 1959–2004" band; the "landmarks only" gap note.
     - **Picks:** extra per-Lantern picks for the new issues are proposed in the report, not added.
   - **The pipeline** (Research-Repo `43fb463`):
     - `appearances6.py`: presence by stage 4's rule, with a backup graded on its own story;
     - `stage6_gcd.py`: release dates, all 22 found;
     - `stage6_collections.py`: the collections, 39 named;
     - `stage6.py`: the rows from their pages, built and read back;
     - `verify_order6.py`: the independent pass;
     - `report_stage6.py`: the reports.
   - **The Silver Age (4600), committed on a clean report:**
     - **The rows:** the gap note "Landmarks only, 1959–2004"; Showcase (1956) #22–24, with Hal's pick on #22; Green Lantern (1960) #7; and #59, with Guy's pick.
     - **The checks:**
       - the order follows the rule, and the independent pass gives 5 checked, 0 mismatches;
       - the live rows keep their order, and no committed file changed;
       - rows against pages 5/5; presence 6 tags, 0 failures;
       - the 5 collections all print them in our order.
     - **The build:** v5 (`b28589d04a37`), 845 rows; gate 0 warnings; harness 1893, layout 508, 0 failed.
   - **Hard-Traveling Heroes (4700), committed on a clean report:**
     - **The rows:** 20 landmarks.
       - Green Lantern (1960) #76–87 and #89, then the backups in The Flash #217–219 and #226: ★, Mandatory, Barebones, with John Stewart's pick on #87.
       - Tales of the Green Lantern Corps (1981) #1–3.
     - **The checks:**
       - the order follows the rule, and the independent pass gives 25 checked, 0 mismatches;
       - the live rows keep their order;
       - rows against pages 20/20; presence 47 tags, 0 failures;
       - 8 collections; one, Green Lantern/Green Arrow Vol. 2, lists its book series by series, so it gives no interleaved order.
     - **The build:** v6 (`de1c142c875d`), 865 rows; gate 0 warnings; harness 1893, layout 508, 0 failed.
   - **The Corps and Emerald Dawn (4800), committed on a clean report:**
     - **The rows:** 16 landmarks.
       - Alan Moore's three stories: "Mogo Doesn't Socialize" (Green Lantern (1960) #188, story 2), "Tygers" (Tales of the Green Lantern Corps (1981) Annual #2, story 4) and "In Blackest Night" (Annual #3);
       - Emerald Dawn #1–6 and Emerald Dawn II #1–6;
       - Ganthet's Tale.
     - **The checks:**
       - the order follows the rule, and the independent pass gives 41 checked, 0 mismatches;
       - the live rows keep their order;
       - rows against pages 16/16; presence 66 tags, 0 failures;
       - the 6 collections all print them in our order.
     - **The build:** v7 (`9e5195dc2daa`), 881 rows; gate 0 warnings; harness 1893, layout 508, 0 failed.
   - **John's answers and fixes (5 Dec):**
     - **#99, "Keep as decided":** Emerald Knights stays #100–106 and Green Arrow #136. #99 ("Future Shock Part 2") is left out: the trade reprints only its last two pages.
     - **Picks, "All GL #2 offered":**
       - Hal: The Flash #226, Green Lantern (1990) #100, Day of Judgment #5;
       - Kyle: #51, #100, The Final Night #4;
       - Guy: The Final Night #4.
       #226's pick is the one change to a row already committed (Hard-Traveling Heroes).
     - **Two tagging bugs, fixed in `appearances6.py`** (stage 6's copy of the tagging script; earlier stages' files stay as they are):
       1. A bracketed identity link right after a codename counts for that identity: The Final Night #4's "{{a|Parallax}} (Hal Jordan)".
       2. "Main Characters" is a heading like "Featured Characters": Green Lantern (1990) #102.
       Both are in PLAN.md §1's rule.
     - **The re-grade:**
       - the 712 live rows (`regrade4.py --expect=none`) give 0 tag and 0 pick changes;
       - the 55 landmarks (`regrade6.py`) give exactly the three tags John named: The Final Night #4 Hal major; #102 Hal major and Kyle major.
       - Each fix was proved by putting the bug back (`tagging6_bugback.py`): each case caught, and the fixed rule passes again.
     - **Proposed, not added:** Hal's pick on The Final Night #4, his sacrifice.
   - **Emerald Twilight to the Spectre (4900), committed on a clean report:**
     - **The rows:** 14 landmarks.
       - Emerald Twilight #48–50: ★, Mandatory, Barebones. Hal's picks on all three; Kyle's on #48 and #50.
       - Green Lantern (1990) #51, The Final Night #4, Emerald Knights (#100–106 and Green Arrow #136), Day of Judgment #5.
     - **The checks:**
       - the order follows the rule, and the independent pass gives 55 checked, 0 mismatches;
       - Green Arrow #136 reads before #104 by both pages' notes;
       - the live rows keep their order;
       - rows against pages 14/14; presence 100 tags, 0 failures;
       - 6 collections; the Emerald Knights page lists the book series by series.
     - **The build:** v8 (`06e6de4ff573`), 895 rows; gate 0 warnings; harness 1893, layout 508, 0 failed.
   - **The status check (5 Dec), nothing new** (Research-Repo `status_check6.py`): all 55 landmark pages are at their cited revisions; no Green Lantern (2023) #42, Green Lantern Corps (2025) #23, Lanterns or Training Day.
   - **Go-live is v5:** rebuilt against `main`'s `data.js` (v4). Only the version changes from v8: build `06e6de4ff573`, 895 rows, 55 of them landmarks and the second gap note.
     - `--check` is fresh, the gate gives 0 warnings, and harness 1893 and layout 508 have 0 failed.
     - **The independent passes** (Research-Repo `3ccef79`):
       - the tracker's 712 rows (`verify_order5.py --tracker-only --modern-only`): 0 mismatches;
       - the 55 landmarks (`verify_order6.py`): 0 mismatches;
       - the 304 event chapters (`verify_events5.py`): 0 problems, with the live v4 rows (838) in their order. Its 8 put-back bugs were all caught again.
     - **The stage report** for John's one-pass check: Research-Repo `change-report-stage6.md`.
     - **John's one-pass check (5 Dec):** "I've checked 3cfcd5e and stage 6 is clean." He added Hal's pick on The Final Night #4 ("Yes, add it").
       - Go-live v5 was rebuilt against `main`'s v4: build `93b2aa0da8c8`, head `f2cd43b`.
       - The only change from `3cfcd5e` is that pick and the generated files.
       - Every check was rerun: harness 1893 and layout 508, 0 failed; the independent passes 712/0, 55/0, and 304 event chapters with 0 problems; CI green.
   - **Live: v5 (6 Dec).**
     - **The PRs:** ASIMKARD/Green-Lantern#6 (go-live v5) and ASIMKARD/Research-Repo#13 (stage 6's research).
     - **The merge:** John merged ASIMKARD/Green-Lantern#6 as `8a2e424`.
       - Its tree is the reviewed head `f2cd43b`.
       - The `v5` tag points at the merge commit ("Readable version v5 (build 93b2aa0da8c8)").
       - The Pages deployment, the version tag and CI all succeeded.
     - **Verified live by hash** (Research-Repo `live-verify-2026-12-06-v5.tsv`, `004453c`): 261 of 263 files are identical.
       - The live `data.js` is version 5, build `93b2aa0da8c8`, with 895 rows, 17 eras, 9 events and 55 landmarks. Essential view has 768 issues; Complete view, 893.
       - The other 2 are `.github/workflows/*.yml`, which Pages never publishes.
     - **Research-Repo:** John merged #13 (stage 6's research) as `0fc71af`.
   - **Then stage 7, Elseworlds (ALT)** (PLAN.md): its plan went to John first (below).
       - **Done in sub-era 13:** Green Lantern: War Journal #1–2's credits were read from their pages (listed under an untitled story 2).

7. **Stage 7, the Elseworlds (ALT) and two landmarks (Green Lantern #2).**
   - **The plan** (Research-Repo `stage7-plan.md`, `6b6a061`), **approved by John (7 Dec)** with his answers:
     - **Q1, all three:** Earth One Vol. 1–2, the two Tangent one-shots, and Legacy and Alliance.
     - **Q2 A:** Batman: In Darkest Knight and Superman: Last Son of Earth #1–2. Last Stand on Krypton is left out, with its reason.
     - **Q3 C:** Willworld (2001) and Brightest Day, Blackest Night (2002) join Emerald Twilight to the Spectre, after Day of Judgment #5, graded and tagged by stage 6's rules. Dragon Lord is left out, with its reason.
     - **Q4 A:** The New Frontier: ★, importance 5, Barebones, still Optional.
     - That makes 27 rows in a new last era, "Elseworlds" (rank 9000, every row ALT), plus 2 landmarks. No live row moves.
   - **The pipeline** (Research-Repo `1ade65a`):
     - `stage7_gcd.py`: stage 6's copy, with three recorded fallbacks (graphic-novel series, a one-record series as #1, an annual's series by year); 29 of 29 release dates;
     - `stage7_collections.py`: 6 collections;
     - `appearances7.py`: `appearances6.py`'s rule, imported unchanged;
     - `stage7.py`: each sub-era added to the tracker as committed, built and read back;
     - `verify_order7.py`: the independent pass;
     - `report_stage7.py`: the reports.
     - Legacy's row cites its page of record, "Green Lantern: Legacy Vol 1 1". The plan's "Green Lantern: Legacy" redirects to it, at the same revision.
   - **Emerald Twilight to the Spectre (4900): two landmarks added on a clean report:**
     - **The rows:**
       - Green Lantern: Willworld (2001): Hal Jordan major;
       - Green Lantern: Brightest Day, Blackest Night (2002) #1: no tags (Alan Scott isn't one of the ten).
       - Both are Optional, Everything, importance 3, and read after Day of Judgment #5.
     - **The checks:**
       - the whole era's order follows the rule, and the independent pass gives 16 checked, 0 mismatches;
       - every committed row keeps its reading order and its release order;
       - only the era's file changed, by the two rows;
       - rows against pages 2/2; presence 1 tag, 0 failures.
     - **Picks:** none added. Hal's on Willworld is offered in the report, which recommends none: Willworld is a standalone story, not a turning point.
     - **The build:** v6 (`4004ca5afa19`), 897 rows; gate 0 warnings; harness 1893, layout 508, 0 failed.
   - **Elseworlds (9000), a new last era, committed on a clean report:**
     - **The rows:** 27, every one ALT and Optional, in 10 arcs (type MINI, strand Green Lantern), by cover month, then release date:
       - Batman: In Darkest Knight (1994); Green Lantern (1990) Annual #3, "Ring of Evil";
       - Tangent Comics: Green Lantern (1997) #1 and Tales of the Green Lantern (1998) #1;
       - Superman: Last Son of Earth #1–2; Green Lantern: 1001 Emerald Nights; Green Lantern: Evil's Might #1–3;
       - DC: The New Frontier #1–6: ★, importance 5, Barebones (John, 7 Dec, Q4 A);
       - Green Lantern: Earth One #1 (2018), Green Lantern: Legacy (2020) #1, Earth One #2 (2020), Green Lantern: Alliance (2022);
       - Green Lantern Dark #1–7.
       - Importance 3 for the books with the DC Database's recommended-reading mark (Ring of Evil, Last Son of Earth, 1001 Emerald Nights); 2 for the rest; all Everything but The New Frontier.
     - **`dataset.json`:** the era (rank 9000), its band "Elseworlds, 1994–2025", the 10 arcs, and a legend line ("stories outside the main continuity; 'Show alternate stories' hides them").
     - **Presence:** no tags. Every Lantern link on these pages names another world, so the 26 counterparts are listed in the report and never counted (John, 23 and 26 Nov). No picks.
     - **The checks:**
       - the order follows the rule, and the independent pass gives 43 checked (both stage 7 eras), 0 mismatches; ALT on exactly these 27 rows;
       - every committed row keeps its reading order and its release order, and no committed file changed;
       - rows against pages 27/27; the 3 New Frontier collections print them in our order;
       - Alliance's "sequel to Legacy" note holds: Legacy reads before it.
     - **In real Chromium,** on the tracker's own data: 18 eras, the last "Elseworlds 0/27 read"; "Show alternate stories" is on by default, and turning it off hides the era; no page errors.
     - **The build:** v7 (`1e599ebd24f7`), 924 rows; gate 0 warnings; harness 1893, layout 508, 0 failed.
   - **The status check (6 Dec), nothing new** (Research-Repo `status_check7.py`): all 29 stage 7 pages at their cited revisions; no Green Lantern (2023) #42 or Green Lantern Corps (2025) #23, and no Lanterns or Green Lantern Vol 8 volume; Green Lantern Dark ends at #7; the sweep of 133 Green Lantern volume and one-shot pages finds 5 filed as Elseworlds, all held.
   - **Go-live is v6:** rebuilt against `main`'s `data.js` (v5). Only the version changes from v7: build `1e599ebd24f7`, 924 rows, 18 eras.
     - `--check` is fresh, the gate gives 0 warnings, and harness 1893 and layout 508 have 0 failed.
     - **The independent passes** (Research-Repo `205667e`):
       - the tracker's 712 spine rows (`verify_order5.py --tracker-only --spine-only`, a new flag that also leaves out the Elseworlds): 0 mismatches;
       - every landmark and Elseworlds row, 84 (`verify_order7.py --with-landmarks`): 0 mismatches, ALT on exactly the 27;
       - the 304 event chapters (`verify_events5.py`): 0 problems, with the live v5 rows (893) in their order. Its 8 put-back bugs were all caught again.
     - **The re-grade** (`regrade7.py`): the spine's 712 rows (`regrade4.py --expect=none`) give 0 tag and 0 pick changes; the 84 landmark and Elseworlds rows give 0 tag changes, and no ALT row carries a tag.
     - **The stage report** for John's one-pass check: Research-Repo `change-report-stage7.md`.
     - **Stopped before the go-live PR** (John, 7 Dec: "stopping before the go-live PR").
     - **John's one-pass check (7 Dec):** "I've checked 307403c and stage 7 is clean: no live row changed or moved, the two landmarks read after Day of Judgment #5, all 27 Elseworlds rows are ALT, in release order and untagged, The New Frontier has its star, and all 29 rows match their pages with release dates."
       - **His decision:** no pick on Willworld.
   - **Live: v6 (8 Dec).**
     - **The PRs:** ASIMKARD/Green-Lantern#7 (go-live v6) and ASIMKARD/Research-Repo#14 (stage 7's research).
     - **The merge:** John merged ASIMKARD/Green-Lantern#7 as `6f6c557`.
       - Its tree is the reviewed head `307403c`.
       - The `v6` tag points at the merge commit ("Readable version v6 (build 1e599ebd24f7)").
       - The Pages deployment, the version tag and CI all succeeded.
     - **Verified live by hash** (Research-Repo `live-verify-2026-12-08-v6.tsv`): 262 of 264 files are identical.
       - The live `data.js` is version 6, build `1e599ebd24f7`, with 924 rows, 18 eras (the last is the Elseworlds) and 27 ALT rows. Essential view has 797 issues; Complete view, 922.
       - The other 2 are `.github/workflows/*.yml`, which Pages never publishes.
     - **Research-Repo:** John merged #14 (stage 7's research) as `d35b203`.
   - **Then stage 8, the look** (PLAN.md §4): its plan went to John first (below).
8. **Stage 8, the look and the signature skin (Green Lantern #2).**
   - **The plan** (Research-Repo `stage8-plan.md`), **approved by John (8 Dec)** with his answers:
     - **Q1 B:** the strapline and the manifest's description become "The Green Lantern reading order, 1959 to today".
     - **Q2 A:** the tracker's own fonts (Anton and IBM Plex), nothing new.
     - **Q3:** John sends the Green Lantern symbol he wants as the icon. It is used exactly as supplied: cropped, resized and padded for each size and the manifest, never redrawn or traced. The three original options are left off the mock-ups, which show his symbol at each icon size instead. Until it arrives, everything else goes ahead.
     - **Q4:** the Ring colour row shows in every skin, starting on "Skin default", so nothing changes until a reader picks a colour.
       - In most skins a ring colour changes only the accent.
       - In the emerald signature skin the whole look takes on the ring's colour (its era boxes, header and highlights), all of it measured for contrast on every paper.
       - This goes in T5's design note for approval.
     - "Start with the mock-ups, and stop at each stop the plan names."
   - **The mock-ups (8 Dec):** a private Artifact page, https://claude.ai/artifact/VAdFDKQR5zLRHpTngrNNQS (Research-Repo `9506155`).
     - **Three directions,** each a candidate `franchise.signature` built on a scratch copy of this repo with its own `tools/build.py`, so the build's signature checks hold:
       - A, "Lantern Light": light, with a ring-washed header and era boxes;
       - B, "Oa at Night": dark, with a glowing ring colour;
       - C, "Corps Uniform": a near-black header, tab bar and band heads, with era boxes solid in the ring colour.
     - **Drawn in real Chromium** at 390 px on the tracker's own data: the landing, an era open, Reading and Settings → Look, then each direction in each of the seven ring colours. Paper and Night are shown with the accent alone.
     - **Measured:** 7 skins × 7 papers × 8 ring settings, with 49 pairs each (40-look's text pairs and outlines, plus every era box's text). 19,208 measurements, 0 failures and 0 page errors. Where a ring needed it, the accent's lightness was stepped and recorded.
     - **The icon** waits for John's image.
   - **More green (John, 8 Dec):** "Make three more directions, D, E and F, each with far more green than A–C, ideally green from top to bottom". Each takes on a ring's colour just as strongly, and A–C stay on the page.
     - **The three new directions** (Research-Repo `50861c1`). Each draws its page, cards, header, tab bar and era boxes from the ring's hue, so a red ring turns the whole app red:
       - D, "Emerald City": a light green page, pale green cards, a deep green header, tab bar and band heads with a bright green glow, and solid green era boxes;
       - E, "Deep Corps": a deep green page with raised green cards, glowing in the ring colour;
       - F, "Power Battery": a vivid green page, deep green cards and bar, and bright solid era boxes with dark text.
     - **Re-measured, all ten skins,** with four arc-card pairs added (53 pairs): 29,680 measurements, 0 failures and 0 page errors.
     - **The same page, updated** (version 2), now shows all six directions with 82 screenshots.
   - **The ring names (John, 8 Dec):** the Ring colour options take the Lantern spectrum's names, in this order: Skin default, Rage, Avarice, Fear, Will, Hope, Compassion, Love (red, orange, yellow, green, blue, indigo, violet).
     - Only the labels change: the stored values stay the colour ids (red, orange, …), so the tokens, saved settings and tests stay as they are.
     - The names belong to Green Lantern, not the template: they go in this tracker's own data. The template's T5 row keeps plain colour names as its default, so the franchise guard and other trackers are unaffected.
     - Each option keeps a small dot in its ring colour, and its accessible name gives both, e.g. "Will (green)".
     - Longer labels (Compassion, Avarice): the row must fit at 320 px in every skin, by 10-sweep's clipping check, wrapping rather than scrolling if it doesn't.
     - The T5 design note and the mock-ups page use the names. The page has them now (version 3).
   - **John's pick (8 Dec): E, "Deep Corps".** D, F and A–C stop here.
     - **Each era gets its own shade of the ring colour.** In E every era box had been the ring colour, so all 18 eras looked the same, and "Era colours" did nothing in the emerald skin: a control that saves a value nobody reads.
       - "One per era": each era is a different shade of the ring colour, stepped by era index the way the shared skins step hue.
       - "One colour": every era is the same shade.
       - It is derived from tokens and holds for 64 eras.
     - **How:**
       - Each era box, open era body and Reading era chip is `hsl(var(--accent-h) var(--inset-s) calc(var(--l-inset) - 6% * var(--era-split) + 12% * var(--ef) * var(--era-split)))`.
       - `--ef` is T5's per-era step: the fractional part of era index × 0.381966, the golden step the shared skins use for hue. A stepped value must wrap, and the build allows no `mod()` in a skin.
       - "One per era" gives 18–30 % lightness by era; "One colour" gives 24 %. The text in an era box is the full ink.
     - **Measured** (Research-Repo `286d12f`, `stage8_eshades.js`; T5 emulated):
       - E, Paper, Newsprint, Pull and Night × 7 papers × 8 ring settings × both era settings:
         - on the tracker's data, 29,680 measurements;
         - on a 64-era build, 35,840 era boxes;
         - 0 failures in either.
       - **E's era-shade check, by 40-look's rule:** under "One per era" no neighbouring eras share a colour; under "One colour" all 64 are one colour. 8 of 8 rings pass. On the tracker's 18 eras every era differs from every other in every ring.
       - **Screenshots:** E's landing with a band open in Will, Rage and Hope under both era settings, at the same mock-ups link (version 4).
   - **T5's design note** (Research-Repo `t5-design.md`, also on the mock-ups page) **went to John for approval (8 Dec),** with one question: the skin's name in the skin control (Emerald, or Deep Corps). The icon frames wait for his symbol.
   - **John's answer (8 Dec).**
     - **The skin's name** in Settings → Look → Skin: "Lantern".
     - **T5's design note is approved,** with three additions:
       - **a. Older saves:** settings, backups and sync codes with no ring in them (v6 and earlier, v2 codes included) load as "Skin default" with no error. It is tested, and v7's in-place upgrade proof includes it.
       - **b. The v9 frame:** 47-frame-v9 stays unchanged, and the "Skin default changes nothing" comparison covers the sig-v9 fixture too.
       - **c. "Pale washes" by scheme:** a self-test that a light skin with dark era washes is still caught. "Narrow the rule; don't weaken it."
       - "Start T5 now: template branch, then the PR for me to merge."
     - **The Lantern look: "styling now, layout later."**
       - For v7, the Lantern skin (E) becomes more lantern-like inside the current x frame. No control moves; the frame rule and 47-frame-v9 hold.
       - His ideas: era boxes shaped like lanterns, power-battery ribs and a glow on the header, progress bars that charge like a battery, glowing ring-construct buttons, and a place for his symbol as the emblem.
       - The same rules: colours from tokens only and following the ring, motion scaled by `--motion`, contrast measured on every paper and ring, controls at least 24 px.
       - No Green Lantern emblem or logo is drawn or traced: generic shapes and effects only. The one emblem is John's symbol, used exactly as he sends it (crop, resize, pad only).
       - **Mock-ups first:** 2–3 lantern styling options for E on the mock-ups page, the same four screens in Will and two other rings. John picks before any of it goes into Green Lantern.
     - **Carried forward: a lantern layout (things move).** The rearranging part goes into **Template #6** as a template change, and Green Lantern gets it in its own step after that. Nothing moves in v7.
     - **The order:** build T5 and open its PR, then the lantern mock-ups while John merges it. Stop before Green Lantern's go-live PR, as planned.
   - **T5's template PR: Pull-List-template #19** (`c8161c4`, then `b21e034`), for John to merge. CI is green.
     - The Ring colour row comes from `franchise.rings`. The ring owns `--hue`, `--sat`, `--ring-dl` and `--ring-dlm`, and every era carries `--ef`.
     - Older saves open as "Skin default" (addition a). "Skin default changes nothing" covers basic and sig-v9 against a capture from template `42883f2`, and 47-frame-v9 is unchanged (b). Pale washes go by scheme, with the self-test (c).
     - **45-root, a ring axis:** when the data offers the rings, the tracker's own-data contrast and era banners run under all 8 ring settings. Go-live v7 measures the Lantern skin in every ring this way.
     - Template harness 1936 and layout 521, both 0 failed. Each of 9 new checks was proved by putting its bug back.
   - **The lantern styling mock-ups** (Research-Repo `bd0bcfd`; the same page, version 5: https://claude.ai/artifact/VAdFDKQR5zLRHpTngrNNQS).
     - **How they were built:** scratch copies of this repo with T5's files from the PR, so the ring is the real setting, not an emulation. The skin is E as the "Lantern" skin, with its tokens on `var(--hue)`.
     - **Three options:**
       - L1, "Lantern Glow": each era box is a lantern, with a dome, a cap and handle above it, and a base band; two ribs along the header's foot; battery-cell progress; pressed buttons glow.
       - L2, "Power Battery": rib bands on the header over a rising glow; era boxes as battery bodies, with ribs top and foot and a terminal on top; charged battery cells; a faint construct glow on every button.
       - L3, "Construct": glowing outlines with an inner glow; lantern-outline era boxes with cage ribs at either end; every button a glowing outline; progress as beams with a bright core; read marks glow.
     - **Each option** has the four screens in Will, Rage and Hope (40 screenshots), and a slot at the header's top right for John's symbol (36 px, a placeholder ring for now). No emblem is drawn.
     - **Measured with the tracker's own T5 suites on each build:**
       - 45-root: every skin × 7 papers × 8 rings, 1,440 era banners, and reachability;
       - 55-decor: L1's 324 decorations and L2's 162;
       - 10-sweep.
       - Result: 0 failed.
     - **Geometry** (`stage8_lantern.js geom`): 48 views at 320, 390 and 1024 px, default and largest. The symbol's slot covers no header text, and no rib runs under an era box's text or bar. None of the 3,744 control boxes moves compared with E.
     - **No motion:** a signature's stylesheet allows no keyframes or transitions, so the "charging" bars show cells and nothing moves. A charging animation scaled by `--motion` would be a template change, and could join the lantern layout in Template #6.
     - **Next:** John picks L1, L2 or L3 (or a mix) and merges T5. Then this repo copies T5 and builds the Lantern skin with his pick.
   - **John's decisions (9 Dec).**
     - **Lantern styling: L1, "Lantern Glow", exactly as in the mock-ups** (no bolder pass).
     - **No symbol placeholder ships.** Until his symbol arrives, the slot isn't drawn at all. When it arrives: crop, resize and pad only.
       - The stylesheet: Research-Repo `stage8-lantern/lantern-gl.css`, which is E plus L1 without the slot.
     - **T5:** the Master Chat reviewed #19 and John merges it. Before copying, check with GitHub's public API that it has merged.
     - **Next, once it has merged:**
       - copy T5's files, and record the template commit here and in CLAUDE.md;
       - build the Lantern skin: E with era shades, L1, the name "Lantern", `franchise.rings` with the Lantern names, and the strapline on the page and in the manifest;
       - run all gates on this repo's data: the harness, the full layout suite (45-root's ring axis, 55-decor and 10-sweep included) and the verify gate;
       - rebuild v7 against `main` and run the upgrade proof;
       - stop before the go-live PR, so John can check it on his phone.
     - **The bookmark bug, fixed in T5's PR (John: "not a separate PR").**
       - After a sync-code merge, a drawn row's bookmark star stayed unpressed until a reload. Live v6 does the same.
       - A merged review was stale the same way: the drawn row's ✎ showed no stars.
       - Pull-List-template `d53afe6` brings both up to date. `9e-sync` gained 5 checks; putting the bug back fails them.
       - The upgrade proof (`upgrade-proof/proof7.js`) now expects the star pressed after a merge. It fails 3 checks against a v7 built before the fix, and passes 35 of 35 with it.
       - The Master Chat checks `d53afe6` before John merges.
   - **T5 merged and copied in (10 Dec).**
     - John merged Pull-List-template #19 as `608372e`. GitHub's public API showed it merged at 02:02 UTC, 10 Dec.
     - **Copied:** 18 files, each first checked to be the template's pre-T5 copy (`42883f2`) here, so nothing of this repo's own was overwritten.
       - The app, styles, build and schema: `app.js`, `styles.css`, `tools/build.py` and `schema/dataset.schema.json`.
       - The shared docs: `BUILD-NOTES.md` and the Skill.
       - The test suites, fixture and reference files that T5 changed.
     - CLAUDE.md records "T5 at `608372e`" and the ring-colour rule.
     - With no `franchise.rings` or signature yet, nothing on the page changes. Built v7 (`bddcc6e73250`). Harness 1940 and layout 521, 0 failed.
   - **The Lantern skin, and go-live v7 (10 Dec).**
     - **The data** (Research-Repo `stage8_apply.py`):
       - `franchise.strapline` is "The Green Lantern reading order, 1959 to today". The build puts it in the manifest's description too.
       - `franchise.rings` holds the Lantern names: Rage, Avarice, Fear, Will, Hope, Compassion, Love.
       - `franchise.signature` is "Lantern": E's 56 tokens on `var(--hue)`, the x frame, and `signature.css`. The stylesheet is E with its era shades plus L1 "Lantern Glow" exactly as in the mock-ups, with no slot for the symbol until John's arrives.
       - No row changes: the same 924 ids in the same order, and the same `dataVersion`, so compact sync codes still work.
     - **Rebuilt against `main`'s v6:** v7, build `43dab02c4f7b`. `--check` fresh.
     - **Gates on this repo's data:**
       - the verify gate: 924 rows, 0 failures, 0 warnings;
       - the harness: 1940, 0 failed;
       - the full layout suite: 546, 0 failed. It includes:
         - 45-root: all five skins × 7 papers × 8 ring settings, 28 pairs (worst text 4.51:1), 1,440 era banners, 74,070 reachability checks;
         - 55-decor: the Lantern skin's 324 decorations;
         - 10-sweep, 40-look, 42-rings and 47-frame-v9.
     - **The in-place upgrade proof** (Research-Repo `upgrade-proof/proof7.js`): `main`'s v6, then this v7 at the same address, in real Chromium on a profile kept on disk. Run twice, with Night and with Pull picked in v6: 35 of 35 each time.
       - **v6:** an issue read, one reading, one skipped, a bookmark, a review, and a skin picked.
       - **One reload opens v7.**
         - Every mark, the bookmark, the review and the skin carry over. Every stored key but the settings is unchanged.
         - The save had no ring, so it opens on "Skin default" (both data-ring and the row), with the skin's colours exactly as in v6.
         - The Ring colour row shows the Lantern names, and the strapline is the new one.
       - **The service worker:** v7's worker takes over, v6's cache is gone, other trackers' caches are kept, and every cached file is v7's, byte for byte. It opens offline.
       - **v6's sync code into v7 on a second device** brings every mark, the bookmark and the review. The drawn star is pressed and the ✎ updated with no reload, on "Skin default".
       - **v6's backup file on a third device** replaces everything: the skin it names, and "Skin default".
       - A first visit opens in the Lantern skin, on "Skin default".
     - **Screenshots of the real v7** in Will, Rage and Hope, plus Settings → Look: Research-Repo `stage8-lantern/v7-shots/`.
     - **Stopped before the go-live PR,** as planned, so John can check it on his phone. The icon still waits for his symbol.
   - **John's decision (10 Dec): "Ring colour replaces paper for emerald skin only."**
     - In the Lantern skin the Paper row isn't shown; Ring colour stays as it is. Every other skin keeps Paper.
     - A narrow exception to the 4 Oct rule "skins never hide a control", approved by John: a signature skin may switch off the
       Paper row in its own data. Shared skins never hide a control.
     - **Template change T10, its own PR, merged before v7:** Pull-List-template #20 (`6e4eaac`).
       - `franchise.signature.paper: false` switches the Paper row off. The build refuses the setting anywhere but a signature skin.
       - Through the capability map (`sigPaperOff`, `paperOn()`): while that skin is active the row isn't rendered, the page takes
         the skin's own paper, and the Look summary names no paper.
       - The saved paper is kept, and returns in Paper, Newsprint, Pull and Night.
       - Template harness 1968 and layout 574, 0 failed. Each new check was proved by putting its bug back.
     - **After it merges:**
       - copy T10 in and switch Paper off for Lantern;
       - rebuild v7 against `main`;
       - re-run every gate and the v6 → v7 upgrade proof. The proof gains John's case: v6 with Rose picked keeps it in that skin,
         Lantern shows no Paper row, and switching back brings Rose back. It is in `proof7.js` now: a dry run on a scratch v7 with
         T10 passed 38 of 38.
       - Stop before the go-live PR again.
   - **T10 merged and copied in; Paper off in Lantern; v7 rebuilt (10 Dec).**
     - John merged Pull-List-template #20 as `c43b855`. GitHub's public API showed it merged at 06:29 UTC.
     - **Copied in:** 9 files, each first checked to be the template's `608372e` copy here:
       - `app.js`, `tools/build.py`, the schema, `BUILD-NOTES.md` and the Skill;
       - `9f-visibility`, `10-sweep`, and the new `9p-paper-off` and `43-paper-off`.
     - **CLAUDE.md** records "T10 at `c43b855`" and the UI-rule exception in John's words.
     - **The data:** `franchise.signature.paper: false` for the Lantern skin (`stage8_apply.py`). Nothing else changes.
     - **Rebuilt against `main`'s v6:** v7, build `0617925f602e`. `--check` fresh.
     - **Gates on this repo's data:**
       - the verify gate: 924 rows, 0 failures, 0 warnings;
       - the harness: 1967, 0 failed;
       - the full layout suite: 599, 0 failed. It includes:
         - 45-root: every skin × 7 papers × 8 rings, 1,440 era banners, and 74,049 reachability checks (21 fewer: the Paper
           swatches Lantern no longer draws, in three views);
         - 55-decor's 324 decorations;
         - 43-paper-off and 10-sweep;
         - 47-frame-v9, unchanged.
     - **The upgrade proof, v6 → v7, now with John's Rose case:** 38 of 38, run with Night + Rose and with Pull + Rose picked in v6.
       - Rose stays in that skin.
       - Lantern shows no Paper row, its page is its own, and Rose is kept.
       - Switching back brings Rose back, pressed and on the page.
       - Everything else as before: every mark, the bookmark, the review and the skin carry over; "Skin default"; the worker and
         cache hand over; offline; v6's code and backup load.
     - **Screenshots:** Settings → Look in Lantern (Will and Rage) runs from the skin straight to Ring colour
       (`stage8-lantern/v7-shots/v7b-sheet.jpg`).
     - **Stopped before the go-live PR** again, so John can check it on his phone. The icon waits for his symbol.
   - **Go-live v7 (10 Dec).**
     - **The Master Chat checked `77cb6b8`:**
       - the 924 rows are the same as `main`, and `dataVersion` `cd9e89ff6f99` is unchanged;
       - T10's 9 files match template `c43b855`;
       - the harness gives 1,967 with 0 failed, and the generated files are fresh;
       - Lantern has no Paper row and 8 ring buttons, and Night has all 7 swatches.
     - **John: "open the go-live PR for v7."**
       - It was Green-Lantern #8, 12 commits on top of `main`. CI passed on both runs; the PR run took 12 min 46 s, against the
         workflow's 15-minute limit.
       - **Merged** as `6753df2` at 09:45 UTC, checked on GitHub's public API.
     - **Live, verified by hash** (Research-Repo `live_verify.py`, `live-verify-2026-12-10-v7.tsv`): 269 of the 271 files in `main`
       are byte for byte what GitHub Pages serves. The other 2 are `.github/workflows/*.yml`, which Pages never publishes.
     - **Tags:** `version-tag.yml` tagged `v7` on the merge commit `6753df2`, and `v6` stays on `6f6c557`.
     - **Stage 8 is done except the icon,** which waits for John's symbol (cropped, resized and padded only). The header's slot for
       it is drawn once it arrives.
     - **John's answer (10 Dec):** raise the harness CI limit from 15 to 25 minutes as part of Template #6, not in its own PR.
     - **The Master Chat confirmed v7 live:** 269/269 published files by hash, `v7` on `6753df2`, `v6` on `6f6c557`.
     - **Green Lantern #2 ends here** (10 Dec). Where the next step begins: "Where it stands (10 Dec)", at the top.

## Decisions (John)
- **14 Nov, question forms:**
  1. Master-Repo log and archive for Green Lantern #1: approved.
  2. T1 (per-Lantern CORE through `coreFor`, plus Presence, Importance and Strands columns in the workbook) is done from GL before stage 2, as a template PR John merges. Its exact change is shown to him first.
  3. Canonical events are drafted in GL first, then go to the template's `events/` in one PR at the end of stage 5, with the hashes checked equal.
  4. Going live: after stage 2, then after every stage.
  5. The workbook is generated.
  6. Change reports are pasteable markdown, with the full report in Research-Repo and a private Artifact page for the phone.
  7. The Indigo Tribe and the Star Sapphires are Appearances chips. Tracks exist only where a series does (Red Lanterns, Larfleeze, Sinestro).
  8. Collected In goes in each arc's ⓘ blurb, with no template change.
- **14 Nov, John's reply to the plan:** T3, below.
- **15 Nov:** the plan approved.
- **15 Nov, John's stage-1 review:**
  - Sub-eras and ratings approved, and six corrections asked for (volumes named; the Tales one-shots; one canonical name per creator; stories split; GL (2023) #19–27 and the Starbreaker Supremacy; Green Lantern Dark).
  - T0 approved as its own template PR first.
  - T1 approved, with T2 "Lead only", as its own PR after T0.
  - Every template PR is pasted to John before he merges it.
  - The standing order-check rule (`CLAUDE.md`, "Green Lantern's own rules").
- **15 Nov, question forms:**
  - The Grand Comics Database is a second on-sale source, for ordering only.
  - Only true Elseworlds leave the spine: Green Lantern Dark moves to stage 7; the Flashpoint minis, Futures End, Future State and Blackstars stay.
- **15 Nov, after T0 merged:** push stage 0 and confirm CI; finish the GCD pass; the revised report lists every same-month pair and what settled it, every row the GCD moved, and every DC Database/GCD disagreement with the date kept; the final order is committed as JSON beside the cached pages.
- **16 Nov:**
  - The order must be rebuildable from Research-Repo alone (every GCD response, `gcd.json`, the before-GCD and final orders), and is checked by a script that isn't Claude's.
  - The clean-checkout test builds from a fresh clone of this repo at the commit the README names.
  - The "not settled" questions are grouped: same-day pairs with no shared story answered once; linked pairs one question each.
  - Research-Repo #5 being merged doesn't approve the order. No new Research-Repo pull request until John says.
- **18 Nov, question form:** the 36 same-day pairs keep their provisional order; Green Lantern (2005) #25 before the Ion one-shot; Green Lantern (2023) #18 before the World's Finest Special; Blackest Night #0 first (replaced by the decision below).
- **18 Nov, three decisions:**
  1. Blackest Night (2009) #0 opens the Blackest Night era, just before Green Lantern (2005) #43; its cover stays June 2009. Its on-sale date is 2 May 2009 (ComicList's Free Comic Book Day 2009 list); the World's Finest Special's is 18 Dec 2024 (dc.com).
  2. Placement notes settle same-month order (`CLAUDE.md`, "Green Lantern's own rules").
  3. Two orders: release order and story order; across months, template change T6, with its design note shown first and its own template PR after T1 + T2.
- **19 Nov:**
  - Linked pairs 1–4 answered (pair 3: Green Lantern Corps (2006) #39 before Blackest Night #2, because Blackest Night #2 ends with the Corps "fighting for its life against the Black Lanterns on Oa", the battle GLC #39 starts).
  - Decision 1 changed: Blackest Night (2009) #0 goes just after Green Lantern (2005) #43, before Blackest Night #1; its cover stays June 2009.
  - The method (`CLAUDE.md`, "Green Lantern's own rules"): story links need evidence; interleaved collections are an event's chapter order; open pairs are shown with the synopsis ends.

- **21 Nov:**
  - Stage 1's order approved; John merged Research-Repo#6 (`a43c300`).
  - #13 held for two changes:
    - the depths must nest with a character chosen (a bug);
    - John's decision: "if none of the chosen characters has any core picks (for Green Lantern: Green Arrow, the Indigo Tribe, the Star Sapphires), ★ and Barebones fall back to the overall core, as with no character chosen. With several chosen, only those with picks count."
  - Both merged (Research-Repo#6, template #13): "Copy T1 + T2 into Green-Lantern, record the template commit, and start stage 2. Send each sub-era's report to me before its rows are committed."
  - Sub-era 1 (Rebirth), question form:
    - per-Lantern picks, "5 only": a Lantern's picks are the CORE-path issues they're in, plus their lead arcs rated 5;
    - the interim icons, "Use them";
    - "Approved: commit".
- **22 Nov:**
  - Sub-era 2 (the Sinestro Corps War): "Approved: commit".
  - "On per-Lantern picks: keep 5 only, and for a Lantern left with few picks (Simon Baz, Jessica Cruz), propose their best arcs by hand, with sources, in that sub-era's report for me to approve."
  - The Mark range fix: "Template change T7". Sub-era 3: "Approved: commit after fix".
  - T7 merged (#14, `d5c1585`). "T6 after stage 2's sub-eras is fine, but it must be merged before go-live v1."
- **23 Nov:**
  - sub-eras 4 (Blackest Night), 5 (Brightest Day), 6 (War of the Green Lanterns), 7 (The New 52) and 8 (Lights Out to Godhead): "Approved: commit";
  - event-timeline versions in presence (Flashpoint, Futures End, Future State): "Count them". Counterparts from other worlds stay listed, not counted.
- **26 Nov:**
  - sub-era 11: "Commit after one fix": Season Two #10 loses Guy Gardner's cameo (a counterpart linked to the generic Guy Gardner page); add a check that every presence tag comes from a main-world or event-timeline link, and run it on all committed rows;
  - the standing rule for stage 2's sub-eras (`CLAUDE.md`, "Green Lantern's own rules");
  - the end-of-stage-2 form: Green Lantern (2023) #41 is held, to be checked again in the pass before go-live; the gap note sits in June 2025;
  - later the same day, five instructions: the fix (already made); work back to back, committing clean sub-eras (up to three together) without waiting; three checks in every sub-era report; questions together at four or the end of stage 2; stop before the go-live PR.
- **25 Nov:**
  - sub-era 9 (Renegade and the Lost Army): "Approved: commit";
  - adding seven hosts to environment "1" for the hand-picks' sources (approved);
  - sub-era 10: "Approved: commit now", the hand-picks to follow as a separate, reported change;
  - the hand-picks' sources: "I'll name the arcs". He named them: A Day in the Life (#15), Ghosts of the Past (#44–47), The First Ring (#22–26) and The Phantom Lantern (#9–14), "the four highest-rated arcs by Comic Book Roundup's critic averages, weighted by review count". "Record them as my decision with that source."
- **20 Nov:**
  - Answers: New Guardians #20 before Red Lanterns #20; for T6, Hal Jordan and the GLC: Rebirth #1 just before Green Lanterns: Rebirth #1.
  - T6's design note approved, with the four recommendations.
  - A fix: Green Lantern (2005) #48 comes before Blackest Night #5 (wrongly given the Group A rule).
  - The reading step (`CLAUDE.md`, "Green Lantern's own rules").
- **26 Nov (Green Lantern #2):**
  - Question form: the Master-Repo log and archive for Green Lantern #2 are approved.
  - The session's five steps:
    1. T6 with his four choices, as a template PR with bug-back proofs, pasted to him before he merges;
    2. after the merge, copy it in and apply the placements whose issues are in the tracker, plus the release order from the GCD dates. The rest wait for their stage; Green Lanterns #14 and #50 and the hedged Green Lantern Corps (2025) #1–3 note stay listed;
    3. the pass before go-live (Green Lantern (2023) #41's page, the current status);
    4. a Research-Repo PR for stage 2's work;
    5. stop before the go-live PR and send its summary.
- **27 Nov:**
  - John merged T6, ASIMKARD/Pull-List-template#15, as `e21c338`.
  - Green Lantern (2023) #41, question form: "Add it". The page lists the story and the appearances. Its on-sale date is the wiki's derived day, as for #40, and the GCD orders it.
  - The go-live summary, checked by John:
    - go-live is v1, rebuilt against `main` (which has no `data.js`);
    - open a Research-Repo PR for this session's folder;
    - open the go-live PR. After his merge he turns on Pages, and every file is verified live by hash.
  - He merged the go-live PR, ASIMKARD/Green-Lantern#1 (`7e5301e`, tagged `v1`).
- **28 Nov:**
  - Open the two record PRs; carry on with stage 3 the way stage 2 did.
  - Apply Tales of the GLC: Guy Gardner #1 just before Green Lantern Corps (2025) #13.
  - Stop before the go-live PR (v2).
- **29 Nov:**
  - Merged Green-Lantern #2 and Research-Repo #9: "push stage 3 on top of the new main".
  - Placement: Edge of Oblivion #6 just before Hal Jordan and the GLC: Rebirth #1, from three online reading orders (DC U Guide, CBR, Comic Book Wire). Publication order keeps its release date.
  - Rebuild as v2 and send the v2 go-live summary.
  - The summary approved: open the go-live PR and Research-Repo's stage-3 PR; after the merges, verify every live file by hash against build `b6c6e936c967`, confirm the `v2` tag, update the Master-Repo log, and send the plan for stage 4 before starting it.
- **30 Nov:**
  - John merged Green-Lantern #3 (`e921623`, tagged `v2`) and Research-Repo #10.
  - "Go: stage 4 approved as planned." The three unapplied notes are recorded in his wording. "If the strand chips don't fit at 320 px, stop and ask me."
  - Stage 4 approved; the go-live PR waits for two presence fixes in rows already live:
    - the heading with trailing markup (a bug);
    - the team line: "Cameo, like the team". A character listed under a team's line takes that line's cameo or no-tag markers; a character listed under another character keeps his own grade.
  - The fixes go in stage 4's copy of appearances.py, with every committed row re-graded and folded into go-live v3. The changed rows go to him before the PRs.
  - "Your fix checks out." The scene label: "Cameo". A plain-text line under a heading passes its cameo or no-tag markers to the lines under it, like a team line; a character's line still passes nothing. If everything passes with exactly that change, open the go-live PR and Research-Repo's stage-4 PR.
  - Merged Green-Lantern #4 (`40d78ea`, tagged `v3`) and Research-Repo #11: "verify live by hash and confirm the v3 tag".
- **30 Nov – 3 Dec, stage 5:**
  - Q1 "T8 template fix"; Q2 "All 66"; Q3 tag only `green-lantern`; Q4 "Latest change wins"; T3 timing "iPhone test first".
  - Merged Pull-List-template#16 (T8): "Copy it into Green Lantern."
  - 3 Dec, after the iPhone test: "Park it". No T3 for now; an import version when a second tracker shares issues.

## Decided, not yet built
- **T3, cross-tracker progress for shared issues: parked (John, 3 Dec, "Park it").** John's iPhone test showed each Home Screen app keeps its own storage, so the shared-storage design below works only between Safari tabs.
  - When a second tracker shares issues with Green Lantern, an import version is built instead: one tracker imports another's backup or code and marks the shared issues by `issueId`.
  - The original decision (John, 14 Nov): built at stage 5, in its own template PR, which John approves first, like T1.
  - "An issue marked read (or skipped) in any of my trackers counts as read in every tracker that has the same issueId."
  - Each tracker writes only its own storage. It reads the others' saved progress on asimkard.github.io and never writes to them.
  - The design is in `PLAN.md`, "T3":
    - each tracker publishes `<key>:v3:shared` keyed by `issueId`;
    - the latest mark wins, or "read always wins" if John picks it in the design note;
    - Undo and Clear all act on this tracker's own marks only;
    - backups and codes carry only the tracker's own marks.
  - Tested in Chromium with two trackers sharing an event; then the iPhone steps (Safari tabs and two home-screen apps).
  - Absolute's own skin and every existing tracker stay unchanged until each is updated, and 47-frame-v9 stays green.
- **T5:** the ring colours (Settings → Look → Ring colour): merged as template `608372e` (10 Dec) and copied in; live with go-live v7.
- **Template #6** (John, 8 and 10 Dec): rearranging signature skins, then Green Lantern's lantern layout in its own step; the
  MIGRATING.md §5 fix; `.nojekyll`; the harness CI limit 15 → 25 minutes. The moving "charging" effect is only an idea, not a
  decision. Details: "Where it stands (10 Dec)", above.
- **The icon, v8** (John, 10 Dec): waits for John's symbol, used by crop, resize and pad only; then the header's slot. Steps: "Where
  it stands (10 Dec)", above.
- **Stage 5, collections as chapter order** (John, 20 Nov): judge interleaving around the pair, meaning both series alternate near the two issues, not anywhere in the book.
  - A book that interleaves one story but prints others as blocks shouldn't count as chapter order for the blocks. Example: Green Lantern by Geoff Johns Omnibus Vol. 1 interleaves the Sinestro Corps War but prints Recharge #1–5 before Green Lantern (2005) #1–20.
  - Write it into `collections.py`'s rule at stage 5 (in that stage's own research folder); nothing in stage 1 changes.
- **T6** (John, 18 Nov): a row placed after or before another issue by a cited note, keeping its true date; Publication order ignores it; a placement that crosses its own series isn't applied but listed. The design note (`t6-design.md` in the Research-Repo session folder) also gives a clean release order. **Approved, 20 Nov**, with its four recommendations: "between A and B" lands nearest the row's own date; the release date is `date.order` with a citation; "before the epilogue of" places the row before the whole issue; the "Placed after …" line shows. Its own template PR, after T1 + T2. **When (John, 22 Nov):** after stage 2's sub-eras, and merged before go-live v1.

## Stages (from `PLAN.md`)
| # | Stage | State |
|---|---|---|
| 0 | Setup | done and pushed (15 Nov) |
| 1 | Arc spine | approved (20 Nov); Research-Repo#6 merged (`a43c300`, 21 Nov) |
| 2 | Core spine (goes live as v1) | **live as v1 (27 Nov)**: 382 issues; T6 applied; Green Lantern (2023) #41 added; every file verified live by hash |
| 3 | Green Lantern Corps and New Guardians | **live as v2 (30 Nov)**: 205 rows in 11 sub-eras; every file verified live by hash |
| 4 | Spectrum spin-offs | **live as v3 (30 Nov)**: 91 rows in 8 sub-eras; the presence fixes in live rows; every file verified live by hash |
| 5 | Canonical events (T3 parked, 3 Dec) | **live as v4 (4 Dec)**: 34 rows in 3 sub-eras and the nine events (304 chapters, 126 the tracker lacks); T8 and T9; every file verified live by hash |
| 6 | Pre-2004 landmarks | **live as v5 (6 Dec)**: 55 landmarks in 4 sub-eras; two tagging fixes; every file verified live by hash |
| 7 | Elseworlds (ALT) | **live as v6 (8 Dec)**: 27 ALT rows in the Elseworlds era and 2 landmarks; every file verified live by hash |
| 8 | The look, then the signature skin's deploy | T5 merged (`608372e`) and copied in; the Lantern skin (E + L1) built; go-live v7 rebuilt against `main` (`43dab02c4f7b`), **live as v7 (10 Dec)**: the Lantern skin (E + L1), the ring colours (T5) and no Paper row in Lantern (T10); every file verified live by hash, `v7` tagged; done but the icon, which waits for John's symbol (v8) |
