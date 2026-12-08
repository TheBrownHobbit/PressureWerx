# Interactive Map Viewer v6 — Design Document

**Status:** Built: steps 1–7 of §6 complete in `pressure_map_interactive_v06.html` (8 Dec 2026) · **Date:** 8 Dec 2026
**Target file:** `pressure_map_interactive_v06.html`. This is a new file, built in steps. `v05` is left untouched as the reference.
**Builds on:** `pressure_map_interactive_v05.html` (pressure viewer) and `course_comp.html` (multi-rider playback)

---

## 1. Purpose

v6 merges the v05 pressure viewer with the course-comparison page, so a session can be replayed
over time and, occasionally, compared against a second rider.

### Guiding principle: 90 / 10

- **About 90% of use:** a single rider viewing their own pressure session. This must stay exactly as
  good as v05: same layout, same speed, same exports, no extra clutter.
- **About 10% of use:** adding **one** second rider to compare tracks and pressures over the same
  stretch of time.

Every decision below favours the single-rider case. Comparison features appear **only after a
second rider is added** and disappear again when it is removed.

---

## 2. Scope summary

| In v6 | Not in v6 (for now) |
|---|---|
| Primary rider from FIT / ZIP / CSV (as v05) **plus GPX** | Custom rider names (filename is the name) |
| "Add rider" for **one** second rider (FIT / ZIP / CSV / GPX) | More than 2 riders |
| Playback: play/pause, scrubber, speeds (from `course_comp.html`) | Comparing sessions from different days |
| Time offset controls for rider 2 | Rider comparison on mobile |
| Heat-mapped trail per rider (LE sensor) | Per-rider colour-range sliders |
| Local-time display from GPS location | Archive CSV for rider 2 |
| "Export all" ZIP | |

---

## 3. Decisions

Letters and numbers match the decision list from the 8 Dec 2026 design discussion. (That list had no
I or J. Those letters were skipped when it was drafted; nothing is missing.)

### A. Riders and loading

| # | Decision |
|---|---|
| **A1** | **The first rider is the primary rider.** It owns the session stats, the Archive CSV, the default map view and the colour-range slider labels. Rider 2 is an add-on. |
| **A2** | One **"Add rider"** button, grouped with **"Load different file"** in the header. "Load different file" clears **both** riders and returns to the landing page (as v05). When rider 2 is loaded, "Add rider" becomes **"Remove rider 2"**. |
| **A3** | No naming UI. **The rider name is the filename without its extension.** To rename a rider, rename the file before loading it. |
| **A4** | **At most 2 riders** (primary + one). |

### B. Time alignment

| # | Decision |
|---|---|
| **B5** | Riders must overlap in time. **If both files have real timestamps and they do not overlap, refuse rider 2 with a clear error** (for example: "Rider 2's activity (10:02–11:40) doesn't overlap the primary session (13:39–15:39)"). Real timestamps are always used when present. |
| **B6** | Rider 2 gets an **offset row**, which moves it forwards or backwards relative to the primary rider. This works as in `course_comp.html`, which is "good enough". |
| **B7** | **GPX with no timestamps:** assume **1 point per second**. Mark the rider as **estimated** everywhere it appears: an "est." badge next to the name, the offset row note, and the export column header. With no time information, **align its start to the primary rider's start** and let the user adjust. Offset buttons: **±1 h, ±1 m, ±10 s, ±1 s, ±0.5 s**, plus Reset. (`course_comp.html` has no ±1 h; add it, since with no times a rider could be hours off.) |
| **B8** | **Show local time, using the GPS location to pick the timezone.** See §4.3. |

### C. Map rendering

| Decision |
|---|
| **The heat map covers the whole time window by default** (exactly v05's look), up to the playhead. **On load the playhead sits at the end of the window**, so the whole window is coloured, as in v05; pressing Play starts from the window start. A single **"Shorten tails"** checkbox (off by default) limits the coloured part to the **last 5 minutes** behind the playhead. Track outside the coloured part is drawn faintly: **grey for the primary rider** (red next to the pressure gradient read as a third colour; decided 8 Dec 2026 while building step 3), rider colour for rider 2. Decided in Q1. |
| The trail colour comes from each rider's **leading-edge (LE) sensor**. Strut/DS never colours the map (same as v05). |
| **Keep the single colour-range slider.** It is shown in the primary rider's LE PSI, and **applies to every sensor as the same percentage of that sensor's own data range**. This is exactly how v05 already maps LE onto Strut/DS (`renderVisualization`, around line 1704). Each sensor therefore keeps its own scale (different wings run different pressures) while one control moves them all. **Rider 2's LE trail** is instead anchored to its own default range (10th–90th percentile), with slider moves carried over in proportion to each rider's default span: scaling by the min–max range let outliers push most of rider 2's trail off the blue end (decided 9 Dec 2026). |
| **Riders with no pressure data** (GPX, or FIT without a sensor) draw their trail in **solid rider colour**. |

### D. Time graph and time window

| # | Decision |
|---|---|
| **D9** | **All sensors appear on the time graph:** rider 1 LE (+ Strut/DS), and rider 2 LE (+ Strut/DS). One **"Show strut"** toggle (existing control) applies to **both riders**. Once rider 2 is added, a **"Show rider 2"** toggle appears. It hides rider 2 on **both the map and the graph**. |
| **D10** | **Hovering the time graph shows every rider's position** at that moment on the map (v05's hover cursor dot, one per rider, in rider colours). |
| **D11** | **One time window** (start/end) applies to **all riders**, on the shared clock. |
| **D12** | **The time window is a hard limit.** Track outside the window is greyed out, as in v05. The coloured trail can only exist **inside** the window. The playhead is limited to the window. |

### F. Readouts

| # | Decision |
|---|---|
| **F13** | Session stats in the header (date, time, duration, distance, mean pressure) are for the **primary rider only**. |
| — | When rider 2 is present, add the comparison readouts from `course_comp.html`: **live speed (kn) per rider** and **distance apart (m)**. A **"Line" toggle** next to "Apart" (on by default) draws a medium-grey line joining the two riders' dots on the map, with the distance apart labelled at its midpoint as plain text, no box (added 9 Dec 2026). A **"Follow rider(s)"** checkbox in the playback row (off by default): with one rider on the map it keeps that rider centred without changing zoom; with two it centres between them and zooms out to keep both in view, zooming back in as they close up but never past the zoom you last chose yourself. |
| **F14** | **One set of settings for everyone:** smoothing, interpolation highlight, strut toggle. |

### G. Export

| Decision |
|---|
| **Single rider:** exports are unchanged from v05 (Export CSV, Export Archive CSV). |
| **With rider 2:** **Export CSV** exports the primary rider (unchanged). A new **"Export all (ZIP)"** downloads one CSV per rider in a ZIP. JSZip is already loaded in v05. |
| Rider 2's CSV uses the **timestamps derived from the offset and alignment**. When they are estimated (untimed GPX) or shifted by an offset, **say so in the column header**, e.g. `timestamp_utc_estimated` or `timestamp_utc_offset_+12.5s`. |
| **Archive CSV stays primary-rider only.** Wing, sensor IDs and weather belong to one session. |

### H. Other

| Decision |
|---|
| **Keep both keyboard shortcut sets:** v05's R / T / F and the comparison page's Space, ←/→, [ / ]. They don't clash. R / T / F act on the shared slider and window. |
| **Landing-page examples stay single-rider.** |
| **No rider comparison on mobile.** Hide "Add rider" on small or touch screens (see §4.6). |

### K. Performance

| Decision |
|---|
| Show **LE pressure for both riders** when present. Some slowdown is acceptable for the comparison case (5–10% of use, and only two overlapping file sets exist today). **The single-rider case must not get slower than v05.** |

---

## 4. Proposed approach

### 4.1 Rider model

Turn v05's single `DATA` / `_vis` into a list of riders (length 1 or 2):

```js
rider = {
  id: 0 | 1,
  name,              // filename without extension (A3)
  color,             // rider colour: primary = brand red #E8291C, rider 2 = blue #2fb4ff
  data,              // output of processRecords() (segments, ranges, means …)
  records,           // raw records for export
  t0Ms,              // absolute start time (Unix ms), after the offset is applied
  offsetS,           // user offset, seconds (rider 2 only)
  estimatedTime,     // true for untimed GPX (B7)
  hasPressure,       // !data.noPressure
  visible,           // "Show rider 2" toggle (D9)
  layers: { ghost, trail, marker, hoverDot }
}
```

What can be reused as is: `parseFit`, `parseCSVFile`, `processRecords`, `_savgol`, `_fillZeros`,
`buildDataCsvRows` (pass it a rider instead of `_vis`), and `posAt` / `idxAt` / `speedKn` /
playback / offsets from `course_comp.html`.

**The main effort** is splitting the 550-line `renderVisualization` closure into:
- one-off setup: map, sliders, graph frame;
- per-rider layer building;
- a single `render(now)` that redraws every rider.

### 4.2 GPX parsing

`parseGpx(text)` → records in the same shape as the FIT and CSV parsers
(`{timestamp (FIT epoch s), lat, lon}`, with no pressure fields):

- Use `DOMParser`. Read every `trk/trkseg/trkpt` and join the segments together.
- If `<time>` is present, use it (round to whole seconds, as `processRecords` expects).
- If not (Strava export of someone else's activity), give point *i* the time `primaryStart + i` s
  and set `estimatedTime = true`.
- **An untimed GPX as the *primary* rider** has nothing to align to. **Allow it, with a warning**
  (e.g. "This GPX has no timestamps. Assuming 1 point per second; times shown are elapsed time.").
  The whole session then switches to **elapsed time** (0:00:00…) for **both** riders. A timed rider 2
  is placed by its own elapsed time, starting at 0, and adjusted with the offset row. The overlap
  check (B5) is skipped. Decided in Q2.

Also update the file picker's accepted types, the drag-and-drop check, the landing-page text, the
error messages, and the export filename pattern (`/\.(fit|zip|csv|gpx)$/i`).

### 4.3 Local time from GPS (B8)

**Yes, this is reasonably easy.** Browsers can show any IANA timezone (`Intl.DateTimeFormat` with
`timeZone: 'Pacific/Auckland'`, daylight saving included). The only problem is getting from
latitude/longitude to a zone name. Options:

| Option | Pros | Cons |
|---|---|---|
| **Open-Meteo with `timezone=auto`** | v05 already calls Open-Meteo for weather (currently `timezone: 'UTC'`, line ~2057). The response includes the IANA `timezone` | Needs a network call. Sends the location, as the weather lookup already does |
| Offline lookup library (e.g. `tz-lookup`, ~70 KB) | No network | Adds a dependency |
| Viewer's own browser timezone | Zero effort | Wrong when viewing someone else's session from another zone |

**Recommendation:** call Open-Meteo for the timezone when a session loads. If that fails, fall back
to the browser's timezone. Show the zone abbreviation next to times (e.g. "13:39 NZDT") so it is
never ambiguous. Exports stay in UTC.

### 4.4 Map layers per rider (C, D12)

From bottom to top:

1. **Faint full track**, low opacity: **grey for the primary rider**, rider colour for rider 2. Outside the time window it is the same grey as v05 (thinner and fainter than the in-window preview).
2. **Trail**, inside the window only, ending at the playhead. Each piece is coloured by that rider's
   LE pressure, using `_colorFor(p, vminRider, vmaxRider)`. `vminRider` / `vmaxRider` come from
   the slider percentage applied to that rider's LE data range. No pressure → solid rider colour.
3. **Marker + name label**: the primary rider's dot is **grey** (with no label while it rides alone); rider 2's is in rider colour (labels on opposite sides, as in `course_comp.html`). The marker is hidden while the playhead sits at the window end, so the default view matches v05.

**Trail length:** whole window by default; the "Shorten tails" checkbox limits it to 5 minutes (`TAIL_S = 300`, one constant so it is easy to tune). Decided in Q1.

**Speed (K):** v05 makes one Leaflet line per segment (about 3,500 per 2-hour session) and restyles
all of them whenever a slider moves. For the trail, keep that per-segment approach (a 5-minute trail
is only about 150 segments), but only touch the segments that change each frame. Draw the faint
track as one polyline per rider. Use the canvas renderer (`preferCanvas: true`).

### 4.5 Time graph (D9, D10)

- **Rider 1:** keep v05's styling exactly. That keeps single-rider mode unchanged.
- **Rider 2:** the same graph, **coloured by pressure exactly like rider 1** (its own colour range,
  as on the map), in rider 2's **line style**; rider 1 is always solid. A rider's second sensor
  (Strut/DS) is styled the same as its LE line. Decided 9 Dec 2026 (Q4); this replaced the first
  build's plain rider-colour lines.
- **Rider 2 line style picker** (in the rider row): **Dashed** (default), **Dotted** or **Solid**.
  It applies to rider 2's map trail and graph lines alike. Outlined styles (dark, white, dashed +
  outline) were tried on 9 Dec 2026 and rejected.
- **Map sensor:** the map always uses a rider's LE sensor; a Strut or DS sensor colours the map
  only when it is that rider's only sensor.
- **X-axis:** the shared absolute clock (union of both riders, limited to the time window).
- **Y-axis:** real PSI for both, so different wing pressures are shown truthfully. DS keeps its own
  right-hand axis (as v05).
- **Graph hover:** one dot per visible rider on the map, plus a tooltip listing each rider's values.
- **Playhead:** a vertical line on the graph, kept in sync with the scrubber.

### 4.6 Blocking comparison on mobile

**Easy:** hide "Add rider" with CSS (and check in JS) when the screen is narrow or touch-only:

```css
@media (max-width: 768px), (pointer: coarse) { #addRiderBtn { display: none; } }
```

Also ignore a second-file drop in that case. Phones then behave exactly like v05.
(Tablets in landscape count as "coarse pointer" and are blocked too; see Q5.)

### 4.7 Export all (G)

```
<primary>_export.csv          (unchanged format)
<rider2>_export.csv           (same columns; timestamp header marked estimated/offset as needed)
→ zipped as <primary>_comparison.zip
```

---

## 5. Open questions (to settle before or during the build)

| # | Question | Suggested answer |
|---|---|---|
| **Q1** ✅ | **"Heat map only on the trail" in single-rider mode.** Trail-only would leave a paused single-rider view mostly faint, which conflicts with the 90% principle. | **Decided:** the heat map covers the whole window by default (v05's look). One **"Shorten tails"** checkbox limits it to the last **5 minutes**; the length can be tuned later. |
| **Q2** ✅ | Can an **untimed GPX be the primary rider**? | **Decided:** allow it with a **warning**. Use **elapsed time** for both riders (see §4.2). |
| **Q3** | B5's overlap check can't run when rider 2 is untimed. | Skip the check and align the starts (B7). |
| **Q4** ✅ | Graph line styles with up to 4 lines (2 riders × LE + Strut/DS). | **Decided 9 Dec 2026:** all lines coloured by pressure; rider 1 solid, rider 2 in the picked style, dashed by default (§4.5). |
| **Q5** | Should tablets (iPad landscape) allow comparison? | Block for now; revisit if wanted. |
| **Q6** | Can rider 2 be a pressure-less GPX while the primary has pressure (and vice versa)? | Yes. Pressure-less riders draw in rider colour and add no graph lines. |
| **Q7** | Should the time window also shrink to the overlap of the two riders when rider 2 is added? | No. Keep the primary rider's full window; rider 2 simply has no trail where it has no data. |

---

## 6. Suggested build order

1. **GPX parser** into v05's existing no-pressure path (small and useful on its own; roughly 60–100 lines;
   see Appendix A).
2. **Local time** (B8).
3. **Playback** (scrubber, play/pause, speeds, playhead within the time window) for a **single**
   rider, including the "Shorten tails" checkbox (Q1).
4. **Rider model refactor** of `renderVisualization`. No visible change, verified against v05 with
   the example sessions.
5. **Add rider / Remove rider 2**, the overlap check, the offset row, the estimated badge, the
   mobile block.
6. **Comparison graph** (rider 2 lines, hover dots) and **readouts** (speed, distance apart).
7. **Export all (ZIP).**

**Priority: single-rider functionality must be preserved.** Each step should leave single-rider mode
working exactly as in v05, checked against the example sessions before moving on.

---

## 7. Test data

- `comp/Todd.gpx`: timed (~1 Hz with one 285 s gap, 2 h, 5 Dec 2026 00:39–02:39 UTC).
- `comp/Harry.gpx`, `comp/Scotty.gpx`: **untimed** Strava exports. Use these to test B7.
  Known-good alignments from `course_comp.html`: Harry starts **460 s before** Todd, Scotty
  **93 s before**.
- Landing-page example sessions 1–3: single-rider regression checks.
- Two FIT sessions with pressure and overlapping times: two sets exist (per discussion). Add them
  to `comp/` or the examples when building step 6.

---

## Appendix A — GPX in v05: where things are

v05 already has a **"no pressure" mode** (`DATA.noPressure`): a FIT file with GPS but no pressure
fields draws the track in solid red, hides the pressure-window and time-window panels, turns off the
R / T / F keys, and shows a message where the graph would be. GPX should go down this same path.
**This mode has not been tested recently with a real file; test it first, using `comp/Todd.gpx`.**

Every input format becomes the same list of records (`{timestamp, lat, lon, …pressure fields}`,
with `timestamp` in **FIT epoch seconds**, i.e. Unix seconds − `FIT_EPOCH` 631065600). This list
goes into `processRecords()` → `renderVisualization()`. `parseCSVFile()` is the model to copy.

Places in `pressure_map_interactive_v05.html` that need changing (line numbers as of commit `b2a5fea`):

| Line | What | Change |
|---|---|---|
| ~596 | Landing text "Drop a .fit, .zip, or .csv file here" | add .gpx |
| ~599 | `<input accept=".fit,.zip,.csv">` | add `.gpx` |
| ~1117–1120 | `extractFit()`: ZIP must contain a `.fit` | optional: allow `.gpx` in ZIP |
| ~1329 | `handleFile()` | add a `.gpx` branch: `parseGpx` → `processRecords` → `renderVisualization` |
| ~1358 | Fallback error "is this a valid FIT or PressureWerx CSV?" | mention GPX |
| ~1799 | `drawNoPressureMessage()`: "No pressure data found — check sensor pairing" | GPX-specific text, e.g. "GPX file — track only, no pressure data" |
| ~1910, ~2035 | Export filename regex (strips `.fit` / `.zip` / `.csv`) | add `gpx` |
| ~2323–2324 | Drag-and-drop extension check and its error message | add `.gpx` |

**Single-rider GPX exports:** Export CSV works, with an empty pressure column. Export Archive CSV
works too (weather only needs GPS). Keep both visible for GPX unless decided otherwise.

## Appendix B — Implementation notes

- **Time axis refactor.** v05's time window (`winStart` / `winEnd`) and graph work in **segment
  indexes** (one segment = 2 GPS points, `DECIM = 2` in `_buildSegs`), not seconds. A shared clock
  across two riders needs the window and playhead in **absolute time (ms)**, mapped to each rider's
  segment index via `seg_seconds`. Do this in build step 4 (rider model), invisibly to the user.
  **Done in step 4 (8 Dec 2026).** Decided then: the graph, time slider and scrubber use **real clock
  time**, so GPS gaps show at their true length (a straight line across the gap). This is a visible
  change only where there are gaps (example session 2 has a 13-minute one near the end), and it fixes
  v05's graph and map-tooltip times, which were wrong after a gap (up to 13 min in session 2). Map
  colours, CSV output and graph colours / y-values are unchanged from v05.
- **v05 shows times in UTC** (`toHMS` in `processRecords`); B8 replaces this with local time.
- **Colour-range slider percentage logic** to reuse: `renderVisualization`, around line 1704
  (LE vmin/vmax → fraction of the LE data range → same fraction of the other sensor's range).
- **Code to lift from `course_comp.html`:** `idxAt` (binary search), `posAt` (interpolated
  position), `speedKn` (knots over 6 s), `distM`, the playback loop (`tick`, `setPlaying`, `SPEEDS`),
  the offset rows (`applyOffset`, `fmtOffset`, 0.5 s steps rounded to 0.1 s), and the rider
  show/hide toggle (`setVisible`). Rider colours: Todd red `#E8291C`, blue `#2fb4ff`,
  yellow `#ffc21a`.
- **`course_comp.html` has its track data built in** (a JSON array in the page). If it ever needs
  editing, edit the HTML directly; the script that generated it was temporary and not kept.
- **Git workflow in this repo:** commit directly to `main`, then push.

## Appendix C — Starting a build session

Prompt to start a fresh session:

> Read `docs/v6_design.md`. We're building `pressure_map_interactive_v06.html` in the steps in §6.
> Start with step N. Don't modify v05. Single-rider behaviour must stay identical to v05.

Before starting step 5 or 6, put two FIT sessions **with pressure and overlapping times** into
`comp/`. They are needed for testing, and are not in the repo yet.

