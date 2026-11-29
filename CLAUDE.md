# CLAUDE.md: working agreements for this repository

## What this is
A static web app (TypeScript, Vite, React, `satellite.js`) that plans **family
radio-club events** around **clusters of FM amateur-radio satellite passes**.
It is a **planner, not a tracker**. Read `README.md` first; it documents how
passes are counted, the policy constants, the data sources and the limits.

## Agreed scope (do not expand without explicit approval)
In scope: FM repeaters only, cross-band 2 m / 70 cm, both V/U and U/V; location,
timezone, date range (default 28 days, max 42), minimum peak elevation
(default 40°), maximum cluster span (2 / 2.5 / 3 h), minimum passes (default 3,
1 to 10; 1 = single-pass mode, where each qualifying pass is its own result and the maximum span is hidden), weekly Sun–Sat × Morning/Midday/Evening availability; cluster
finder and user-selected sorting (Date default, Elevation, Pass count); saved events re-checked against fresh data.

Out of scope (deferred): SSTV, linear transponders, packet/APRS/telemetry/beacon
activities, mutual visibility, live tracking/globes/ground tracks, Doppler,
radio or rotator control, QSO logging, setup-gap settings, notifications,
email, accounts, date-specific availability, recurrence rules, multiple
availability profiles. Keep internal types extensible, but do not build these.

No Firebase, database, authentication, paid prediction API, LLM API, or secrets
in frontend code. Use `satellite.js` for orbital mechanics; do not hand-roll it.

## Rules that must not be weakened silently
* **Never fabricate or substitute data.** Missing orbital data = a visible
  "Data unavailable" state. Test fixtures (`tests/fixtures/`) are real but
  frozen and must stay clearly labelled; they are never used by the app.
* **Operational eligibility requires recent evidence** (`src/domain/policy.ts`,
  `src/eligibility/status.ts`, `src/eligibility/eligibility.ts`). A satellite is considered
  only with a "Heard" report for its exact `_[FM]` entry in the rolling last 72 hours
  (measured from the time of the search or saved-event re-check, one time snapshot each).
  Unknown, stale, negative-only and status-data-unavailable repeaters are **excluded entirely**: never in timelines, pass
  cards, counts or ranking; only listed with a reason in the collapsed diagnostic area,
  worded as missing evidence (never "inactive").
  **Newer misses do not remove a satellite (owner's decision, November 2026).** Every satellite heard in the window has a
  checkbox with its report tally. Corroborated newer misses (at least 2 negative reports from at least 2 stations since
  the last "Heard") add a ⚠ warning: the satellite is then planned only if ticked, starts unticked for a first-time
  visitor, and the warning follows it onto pass cards, events and the calendar entry. One station's miss never warns.
  Do not go back to silent removal, and do not drop the warning or the "Heard" requirement.
  A heard beacon never establishes repeater use. A recent
  report is necessary, not sufficient: sunlight still applies, and the catalog classifies each repeater's
  operating pattern from its own cited source. `interruptible` (ISS, per ARISS: normally full-time, sometimes
  switched off) qualifies on recent evidence. `activation-required` (scheduled, experimental or commanded
  activation: CAS-3H, IO-86, PO-101, RS95S) never qualifies from reports alone and is excluded until an
  activation-confirmation source exists. Do not describe the ISS repeater as available only when astronauts
  operate it. Classify any new satellite individually; when unsure, use `activation-required`.
  **Do not loosen this further to produce more windows.** If a change is proposed, first explain
  the rules and which satellites/opportunities they exclude, then wait for approval.
* The user's satellite selection is stored exactly as chosen and is never edited by
  eligibility (a temporarily ineligible satellite stays selected; unchecked ones are
  never re-selected). Defaults: ISS, SO-50, AO-91 when eligible and not carrying the warning.
* Searching and re-checking saved events re-evaluate eligibility against existing
  reports; they never download new ones. Do not word the UI as if a refresh happened.
* Never silently lower the elevation threshold, add availability hours, or count
  unconfirmed satellites. Empty results explain themselves and only *suggest*.
* Sunlight means sunlight **at the satellite**, never local daylight.
* Minimum elevation **selects a pass by its maximum elevation**; it does not mean only the part above X° is
  operable. A sunlight-dependent repeater must reach it during a sunlit portion. No terrain mask or adjustable
  low-elevation cutoff exists. Do not reintroduce "usable time" wording: use "Duration" (a pass card), "Full pass" (timeline legend), "Sunlit operating
  interval" and "Time above X°" (information only).
* A cluster's bounds are the earliest full-pass AOS to the latest full-pass LOS of the counted passes (by timestamp),
  duration = elapsed time between them. The selected hours are a MAXIMUM span, never padded; no setup/arrival
  buffers. The whole cluster must fit inside one availability block.
* One operating station, conservative: passes whose FULL AOS-to-LOS envelopes overlap conflict; overlapping passes
  are shown as alternatives, never as independent opportunities. Operating time never includes eclipsed time.
* Event headers show clock times to the minute, rounded outward so a header never appears to exclude part of a counted
  pass; the header duration is the exact span rounded to the nearest minute (never above the maximum span). Individual
  pass details keep seconds. Display rounding never feeds a scheduling constraint.
* A search uses the time it runs and never recommends the past: the range starts no earlier than that moment, and a
  pass that has already begun is not recommended. Saved-event re-checks consider only the saved satellite selection
  (records without one fall back to the originally counted satellites).
* Saved events never move; only their evidence is recomputed. New events (`schema: 2`) store the actual cluster
  interval. Older `schema: 1` events are never re-interpreted: leave them untouched in storage; only the user may
  remove them.
* Do not claim second-level accuracy weeks ahead or invent confidence intervals.
* Catalog entries (`src/catalog/catalog.ts`) are manual and sourced; label them
  as such. Only mark a repeater sunlight-dependent if a cited source says so.

## Verification commands (run before every push)
```bash
npm ci               # install exactly from package-lock.json (Node >= 22.18)
npm run typecheck    # tsc --noEmit
npm test             # vitest; needs no network (uses frozen fixtures)
npm run build        # typecheck + production build into dist/ (relative base; published at /planner/)
```
For a working preview with real data: `npm start` (downloads AMSAT data, then
serves http://localhost:5173/). Behind a proxy prefix with `NODE_USE_ENV_PROXY=1`.
Keep the project slim: remove code, scripts and dependencies that nothing uses, and do not add tooling the owner did not ask for.

## Git and review workflow
* **Keep publishing simple.** Work on `main` in this folder. There is no pinned commit, no deploy token and no pull-request
  step. This repository publishes itself to https://sats.k1kfx.com (hub at `/`, planner at `/planner/`) with one workflow,
  `.github/workflows/publish.yml`: on push to `main`, four times a day and on demand it tests, downloads fresh data, builds and
  deploys (see README, "Publishing"). Pushing to `main` publishes. Do not add machinery to this without the owner asking for it.
* **Push finished work yourself (owner's decision, 29 Nov 2026).** When a change the owner asked for is done and the
  verification commands pass, commit it, `git push origin main`, then confirm the publish run succeeded and the live site
  serves it, and say so. Do not hand the owner GitHub Desktop steps.
* **Still ask first** before changing the workflow, force-pushing, deleting branches, or changing repository, Pages or
  DNS/domain settings, and before pushing anything the owner did not ask for.
* The owner's other site repositories (`k1kfx.com`, `pota.k1kfx.com`, the fox-hunting app) are separate; this app never
  reads, writes or overwrites them. `hub/` loads the shared look from `https://k1kfx.com/kit/`. Keep the base path
  configurable (`VITE_BASE_PATH` / `--base`, default relative).
* Install with `npm ci` (locked versions), not `npm install`, unless changing dependencies.
* AMSAT status reports are matched to the exact `_[FM]` entry; other modes and beacon-only
  reports must never establish repeater availability (see README).

## Sorting and freshness
* Sorting (`src/cluster/cluster.ts`) only orders results; it must never change qualification or feasibility, and is applied
  to the complete candidate list BEFORE the display limit. Elevation scores a cluster by its lowest usable maximum
  elevation; candidate generation keeps the (passes, lowest elevation) frontier so the best result is never pruned.
* The results line "Keplers updated ... · Activity reports updated ..." is retrieval time (successful download), not an
  element epoch or a report time, and never implies a live check. A failed download must never advance a timestamp.

## Calendar export (`src/export/calendar.ts` builds the entry title, times and description; `src/export/googleCalendar.ts` makes the "Add to Google Calendar" link shown on saved-event cards; there is no .ics file download)
* The export is the SAVED plan exactly as saved (a static snapshot). It never recomputes or "fills in" details from current
  predictions; details an older saved event did not store are covered by one concise note. It never says or implies that a
  calendar entry updates automatically: the description ends with "Static calendar copy—recheck times and status:" and the
  planner link. The description is kept compact (date and zone once, no UTC, no provenance or eligibility narration); the full
  explanations live in the planner. A lost-eligibility warning supplied by the caller goes first, with a warning sign.
* The calendar entry starts 10 minutes before the first saved AOS (setup time) and ends 5 minutes after the last saved LOS, with
  a 15-minute minimum. These buffers exist ONLY in the exported entry; they never feed a prediction, a cluster, or a saved
  event's stored interval (the "no setup/arrival buffers" rule above still holds for planning). Titles use the full-pass
  maximum elevation and the AOS-to-LOS duration, without buffers.
* No coordinates, callsigns, alarms or network access in the export. The link carries start and end in UTC; the description
  shows times in the saved planning zone, named once. The entry is a one-time copy: Google keeps no link back to the planner.

## Owner and setup notes
* The owner (K1KFX) is a ham radio operator, not a programmer: explain things in plain language.
* This PC has Node but no `gh` CLI and no Python. Git pushes over HTTPS with Git Credential Manager. Check publish runs and
  files with the public GitHub API (no token needed), and confirm a publish via `https://sats.k1kfx.com/planner/version.json`.
* A failed publish makes GitHub email the owner "Run failed"; an occasional one is usually an AMSAT hiccup.
* Hub look: the shared K1KFX kit (white/black, red-orange accent, Archivo Black + Instrument Serif italic + Inter; no
  earth tones). Kids' faces in any photo must be blurred.
* Saved-event cards have no explanatory line under "Add to Google Calendar" (removed at the owner's request).

## Known small items (not urgent)
* GitHub warns that `actions/checkout@v4` and `actions/setup-node@v4` target the deprecated Node 20. They still run.
  Bumping them is a workflow change, so ask first.
* AMSAT's IO-86 element set is months old; the 30-day age limit already skips it, and it is activation-required anyway.
* Calendar entries made before 21 Nov 2026 link to `k1kfx.com/satellites/`, which now returns "page not found". Newer
  entries link to `sats.k1kfx.com/planner/`.

## History (context only)
Built 12–13 Nov 2026. First published into a `satellites/` folder of the k1kfx.com repo by a pinned-commit workflow,
replaced on 13 Nov by a local `publish.bat`. On 21 Nov the repo was renamed `sats.k1kfx.com` and made to publish itself
(hub + planner); the old `k1kfx.com/satellites/` folder was deleted on 25 Nov, when the SatNOGS backup was also added.
On 29 Nov the calendar hint line was removed, the download retry added, and direct pushing agreed.

## Privacy
Treat the owner's identity and location as private. Do not put personal details
in requests to external services; the refresh script uses a generic User-Agent
(`SAT_PLANNER_CONTACT` is an optional, owner-supplied suffix). Test fixtures and
examples use an arbitrary location, never the owner's real one.

## Data sources (see README for details)
AMSAT `nasabare.txt` (TLEs) and the AMSAT status API
`https://status.amsat.org/api/v1/` (poll no more than every 5 minutes; descriptive
User-Agent; reports are CC BY 4.0, attribution shown in the app). Backup for the
TLEs only, used when AMSAT's file fails or is unusable (owner's decision, 25 Nov 2026,
after AMSAT served an empty nasabare.txt): SatNOGS DB `https://db.satnogs.org/api/tle/`
(Space-Track.org elements, CC BY-SA 4.0); same validation, and `elements.json` records the
source actually used. CelesTrak was not used (unreachable when this was added). Frequencies/restrictions come from AMSAT's human-readable FM page and
are hand-maintained.
