# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A hobby project: one self-contained Swedish web page, `index.html`, that compares the 51 preschools (förskolor) within 2 km of a home in Bandhagen, Stockholm. It is AI-assisted and **not an official source**: a one-line `.shortdisc` under the tabs (on every tab) and the full `.disclaimer` in the Om tab say so. Both must stay.

Live at https://jca374.github.io/forskolor-bandhagen/ (GitHub Pages, branch `main`, root).

There is no build step, no dependencies to install and no tests. Open `index.html` in a browser, or serve the folder (`python3 -m http.server`). Leaflet comes from cdnjs. Map tiles come from Esri World_Street_Map.
- Do not switch to tile.openstreetmap.org: it blocks pages opened from `file://` ("Access blocked").
- Do not switch to CARTO either: it needs an API key.

Everything (HTML, CSS, JS and data) is in `index.html`. Verify changes by opening the page at desktop width and at about 390 px phone width. Every tab must still work, with no horizontal page scroll except inside tables.

## Page structure

The tabs are hash-routed: `showTab(id)` shows the `<section class="panel" id="p-<id>">` and hides the rest. The map needs `map.invalidateSize()` when the Översikt tab is shown again.

| Tab | id | Built from |
|---|---|---|
| Översikt (map with "Välj på kartan" bar, filters, ranking list) | `oversikt` | `DATA`, rendered by JS |
| Jämför (the five side by side) | `jamfor` | **static HTML** |
| Nöjdhet (sortable table of all 51) | `nojdhet` | `DATA`, rendered by `njRender()` |
| Five preschool tabs | `skogen`, `bandangen`, `lillstrumpa`, `onskeringen`, `fyrtiofyra` | **static HTML** |
| Om & inställningar (full disclaimer, "Utgångspunkt" box, ranking method, sources) | `om` | static HTML |

**`DATA`** is one inlined `const DATA = [...]` array with one object per preschool. The main fields:
- identity and place: `name`, `addr`, `lat`, `lon`, `org` (Kommunal / Fristående / Föräldrakooperativ), `url` (the city's page), `web`
- distance from the default home: `dist` (straight line, metres), `walk` (metres), `walkmin` (minutes) and `bikemin` (cycling minutes, OSRM `routed-bike`)
- facts: `platser`, `grupp`, `ped`, `leg`
- survey 2026, as % agreeing (4–5):
  - `kf` (satisfied), `kf25` (satisfied 2025)
  - `helt` (% who gave a 5), `trygg` (child feels safe)
  - `trygg_helt` (% who gave a 5 on safety), `fys` (daily physical activity), `mat` (information about the food), `led` (leadership available) with `fys_ve`/`mat_ve`/`led_ve` (% "vet ej"), `matkval` (varied and nutritious food; optional question, `null` for 27 of 51)
  - `utv`, `normer`, `samverkan`, `kost` (the four city indices; shown nowhere now, kept for reference)
  - `svar` (answers), `frek` (response rate)
- counts: `n_nojd`, `n_neutral`, `n_missnojd`, `ejsvar`, `inv` (children invited)
- ranking: `score`, `rank`
- survey PDF link: `report` (PDF base name) and `district` (`EAV` / `Farsta` / `HA`)

**Ranking formula** (keep the "Så har rankingen räknats" text in the Om tab in sync):
- `base = 0.25·kf + 0.10·helt + 0.25·trygg + 0.10·trygg_helt + 0.15·fys + 0.10·mat + 0.05·led` (the owners' priorities: satisfied parents and a safe child most, then physical activity, then food, leadership least; distance is a filter, never part of the score)
- `score = (svar·base + 10·M) / (svar + 10)`, where M ≈ 82.9 is the mean `base` over the 51. This pulls preschools with few answers towards the average. Rank on the unrounded score.
- The weights were reviewed by the Codex and Gemini experts (2026-12-09).

**Default home and per-user home:**
- `DEFAULT_HOME` and `DEFAULT_LABEL` set the starting point. In the public file it is a deliberately approximate point labelled "Hemma".
- `DEFAULT_ORIGIN` is the `origin=` part of the Google Maps links. It is empty in the public file, so links start from the viewer's own location.
- Visitors can set their own home in the "Utgångspunkt" box (Om tab) or with "Välj på kartan" (`#home-pick`, Översikt; picking is cancelled when leaving the tab). It is stored in `localStorage` (`forskola-home-v1`). `applyHome()` refetches walking distances and cycling times for all 51 from the OSRM foot and bike routers, `routing.openstreetmap.de/routed-foot/table/v1/driving/...` and `routed-bike/...`, which allow CORS. It then updates every element that has `data-wk="<exact DATA name>"`, with `data-fmt` set to `kpi` or `min`.
- **Do not publish anyone's real home address or exact coordinates.**

## Changing the five selected preschools (the common task)

The five tabs and the Jämför tab are hand-written. Changing one of the five touches all of these places, so update them together:

1. **Tab bar:** the `<nav class="tabs">` links (`<a href="#<id>" data-tab="<id>">Short name</a>`). Ids are lowercase ASCII.
2. **The tab itself:** a `<section class="panel" id="p-<id>" hidden>`. Copy an existing one and keep its layout:
   - h1 and lede (driftsform, address)
   - `.kpis`: Placering, Poäng, Gångväg, Nöjda föräldrar, Instämmer helt, Barnet tryggt. The Gångväg `<b>` keeps `data-wk="<DATA name>" data-fmt="kpi"`.
   - `.custom-note`, then `.verdict` (2–3 sentences), an optional `.note` for viewings, and `.pm` with Styrkor and "Att tänka på" lists
   - the question table `.qt`: 11 questions with 2024/2025/2026 values plus the comparison average. The 2026 cell is `<b class="pos|neg">`, compared with the baseline in the last column.
   - `.facts`, `.about` (dl), `.contacts`, and links to the walking route in Google Maps, the city page and the survey PDF
3. **`MINE` in the JS** (used by Nöjdhet): `{'<exact DATA name>': '<tab id>', ...}`.
4. **Jämför tab (static):** one column per preschool, in the same order in every row:
   - the header link
   - the meta rows: Gångväg (with `data-wk`/`data-fmt="min"`), Plats, Driftsform, Enkätsvar
   - the 11 question rows. Each cell is `<td data-sig data-n data-diff data-cls class title>`:
     - `data-diff` = the preschool's value minus the stadsdel average
     - `data-cls` = the colour class: `c-up2` ≥ +6, `c-up` ≥ +2, `c-eq` within ±1, `c-dn` ≤ −2, `c-dn2` ≤ −6
     - `data-sig` = 1 when the stadsdel average lies outside the preschool's 95 % Wilson interval, computed on `n` = answers minus "vet ej" for that question (`title` shows the interval)
   - the "Största avvikelser" summary cards, where only differences of 2 or more are listed
5. Check that the five tab ids, the `MINE` values and the Jämför column links all match.

**Where the content comes from:**
- **The city's page for the preschool** (`url` in `DATA`): description, profile, food, opening hours, viewings and contacts. Rewrite these briefly in Swedish.
- **The preschool's survey PDF** (the link at the bottom of each tab). Read values from the bar charts.
  - Prefer `pdftotext -bbox` with word positions over `-layout`. With `-layout`, a preschool name that wraps onto two lines makes it easy to read the 2025 row as 2026; this happened in this project.
  - Check the numbers by rendering the chart pages (`pdftoppm`) and looking at them.
- **Comparison baseline:** a kommunal preschool's report compares with *kommunala förskolor i stadsdelen*; a fristående one compares with *alla förskolor i stadsdelen*. Label it in the tab ("kommunalt snitt" or the column header). The Jämför tab always uses all preschools in the stadsdel.

**Writing conventions** (these come from a review of the five interpretations by two other AI models):
- Say what the comparison baseline is.
- Mention the "vet ej" share where it is large, especially for the leadership question.
- Flag small samples (fewer than about 35 answers, where one answer moves the % by 3 or more points).
- Do not call a difference a strength or weakness when the numbers are within noise.
- Write "föräldrarna uppger…" rather than stating outcomes as facts.

## Refreshing the data (for example, a new survey year)

There are no scripts in the repo. The sources are:
- **Preschool list with coordinates:**
  - `https://forskola.stockholm/api/serviceunitsapi/serviceunits?page[limit]=500&page[offset]=0&filter[servicetype.id]=2` (JSON:API, about 870 units, two pages; driftsform via `filter[organizationalForm.id]=930|931|932`)
  - `location.east/north` are SWEREF99 18 00 (Gauss-Krüger, GRS80, lon0 = 18°, false easting 150000)
- **Facts for each preschool:** the labels "Antal platser", "Antal platser per barngrupp", "Antal pedagoger per barngrupp" and "Andel legitimerade förskollärare" on `https://forskola.stockholm/hitta-forskola/forskola/<furl>/`.
- **Survey PDFs:** `https://ssan.stockholm.se/anonym/webdokument/Delade%20dokument/F%C3%B6rskolor/<år>/<Stadsdel>/<Namn> - Vårdnadshavare Förskola.pdf`. List a folder through the SharePoint page `.../Delade%20dokument/Forms/AllItems.aspx?RootFolder=/anonym/webdokument/Delade dokument/Förskolor/<år>/<Stadsdel>`.
- **Name matching:** the API names differ from the PDF file names (some end in a 6-digit unit code). Match them by hand.
- **Walking distances and cycling times:** one OSRM `table` call each (`routed-foot`, `routed-bike`) with the home as `sources=0`.
- After a refresh:
  - recompute `score`, `rank` and the counts
  - then update the static tabs, the Jämför table (including the `data-sig` intervals) and the method text
