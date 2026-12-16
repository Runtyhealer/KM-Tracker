# KM Tracker — Claude context

Single-file Dutch/English kilometer registration web app. **Do not read km-tracker.html unless making a targeted edit — all architecture is documented here.**

## File structure

```
km-tracker.html   — entire app (HTML + CSS + JS, ~2100 lines)
README.md
CLAUDE.md
```

## Git workflow

- Branch: `main` (only branch)
- Remote: `https://github.com/Runtyhealer/KM-Tracker.git`
- Push: `git push origin main` — if 403, use PAT via credential helper
- **Always bump `APP_VERSION` in km-tracker.html with every push:**
  - Patch `x.x.1` — bug fixes, minor tweaks
  - Minor `x.1` — new features or visible changes
  - Major `1.x` — breaking changes or full redesigns

## Architecture — km-tracker.html

### Design (v2.0, "road signage")

Light UI with a dark variant via `prefers-color-scheme`. Tokens are CSS variables at the top of `<style>`: sign blue `--sign`, asphalt ink `--ink`, mist page `--page`, plate yellow `--plate` (focus ring + attention only), status `--over` / `--under`, chart `--chart` / `--chart-proj`. Type: Barlow (UI) + Barlow Semi Condensed (figures, headings). No ALL-CAPS labels, no card grid: the hero is a motorway distance sign, the rest are panels with label-left / figure-right ledgers.

### Layout (top → bottom)
1. `<head>` — SheetJS CDN, Google Fonts (Barlow), all CSS
2. Top bar (brand, date, version/update chip, NL/EN, IBS help)
3. Notices: `#updateBanner`, `#readingReminderBanner`, `#backupBanner` (`.notice`, shown with `.visible`)
4. Hero: `#sign` (`renderSign()`) + `#road` lease-timeline SVG (`renderRoad()`: car = share of whole-lease private budget used, post = share of lease time passed; the car animates in once)
5. Two panels: `#ledgerNow` (`renderLedger()`) and `#forecastRow` + `#insightsCard` (`renderForecast()`, `renderInsights()`)
6. `#sec-monthly`: bar chart, line chart, table view (`renderMonthly()`)
7. `#sec-trips`: drop zone + trips grouped per month in `<details>` (`renderTable()`)
8. `#sec-readings`: odometer log
9. `#sec-settings`: lease dates, odometer, backup/autosave, clear-all
10. `<script>` — all JS

### Data model (localStorage)

```js
// Key: 'km_tracker_v2'  Lang key: 'km_lang'
{
  settings: { leaseStart: 'YYYY-MM-DD', leaseEnd: 'YYYY-MM-DD', totalKm: '24500' },
  trips: [{ id: string, date: 'YYYY-MM-DD', km: number }],
  readings: [{ id: string, date: 'YYYY-MM-DD', km: number }],
  updatedAt: number   // ms, set by save(); used to pick the newer copy when syncing with the data file
}
// Key: 'km_backup_meta' → { lastBackup: ms, snoozeUntil: ms }
// IndexedDB 'km_tracker_fs' / store 'handles' / key 'datafile' → FileSystemFileHandle of the autosave file
```

### Autosave / backup (v1.8)

localStorage is wiped with browser data, so `save()` also calls `scheduleAutosave()`, which writes the full dataset (same JSON as `exportJson()`) to a user-picked file via the File System Access API (Edge/Chrome only, also on `file://`). After a browser restart the permission usually has to be re-granted with one click ("Hervatten"). `syncWithFile(preferFile)` picks the newer copy; an empty side never overwrites a filled one, and a browser copy with fewer trips+readings than the file asks for confirmation. `clearAll()` disconnects autosave first so the file is kept. Other browsers get a backup reminder banner (`renderBackupBanner()`, after 14 days without backup, snooze 3 days).

Core constants: `STORAGE_KEY = 'km_tracker_v2'`, `DAILY_PRIVATE = 41` (km/day budget)

### Key functions

| Function | Purpose |
|---|---|
| `getData()` | Returns `{ settings, trips }` with defaults |
| `save(d)` | Persists data object to localStorage |
| `calcStats()` | Computes all derived stats (elapsed days, private km, budget, etc.) |
| `render()` | Calls all render* functions |
| `renderSign()` / `renderRoad(s)` | Hero sign + lease-timeline road |
| `renderLedger()` | "Stand van zaken" ledger |
| `renderTable()` | Trips grouped per month (`<details>`, open state kept in `openMonths`) |
| `renderMonthly()` | Bar chart, line chart and table view (SVG, no chart library) |
| `renderForecast()` | "Als je zo doorrijdt" ledger |
| `renderInsights()` | Action list under the forecast |
| `handleFile(file)` | Entry point for CSV/XLSX/XLS import |
| `parseCsv(text)` | Parses CSV, calls `importRows()` |
| `parseExcel(buf)` | Parses XLSX via SheetJS, calls `importRows()` |
| `importRows(rows, hdr)` | Filters by lease period, saves trips (does **not** deduplicate: re-importing doubles trips) |
| `parseDate(raw)` | Normalises ISO / DD-MM-YYYY / Excel serial → YYYY-MM-DD |
| `exportCsv()` | Downloads trips as CSV |
| `exportJson()` / `handleJsonFile(f)` | Full JSON backup / restore; export also records `lastBackup` |
| `initAutosave()` | On load: restore file handle from IndexedDB, sync if permission granted, else state `paused` |
| `setupAutosave()` / `openDataFile()` | Pick a new data file (writes browser data) / open an existing one (loads it) |
| `resumeAutosave()` / `disconnectAutosave()` | Re-grant permission and sync / forget the file (file untouched) |
| `renderAutosave()` | Status row in Settings + `renderBackupBanner()`; called from `render()` |
| `T(key, ...args)` | i18n helper — returns translated string or calls fn |
| `toggleLang()` | Switches NL ↔ EN, re-renders |
| `applyTranslations()` | Pushes all translated strings into the DOM |

### i18n

Two locales: `nl` (default) and `en`. Strings live in `TRANSLATIONS`. `T('key')` looks up current `lang`. Static markup uses attributes that `applyTranslations()` fills: `data-i18n` (text), `data-i18n-html`, `data-i18n-ph` (placeholder), `data-i18n-title` (title + aria-label), `data-i18n-aria`. Add a key to **both** locales.

### Monthly figures

`getMonthlyData('now'|'all')` builds odometer points from the readings plus two anchors that match `calcStats()`: 0 km the day before lease start and `settings.totalKm` today. A month's private km = interpolated odometer at its last lease day − the day before its first lease day − business km. Outside the known points nothing is guessed (old bug: months before the first reading showed 0). Monthly totals add up to `calcStats().actualPrivate`. `source` is `readings` when both ends fall between real readings, else `estimate`. Use `isoLocal()` / `parseIso()` for dates, never `toISOString()` (UTC shift in NL).

### Charts (no external library)

SVG drawn in JS, sized to the container width (re-rendered on resize), styled with CSS classes so dark mode works.
- Bar chart: private km per month (range "Tot nu" / "Hele lease"; future months = forecast in `--chart-proj`), dashed monthly budget reference line, hover/focus tooltip per month.
- Line chart: running private total vs straight budget line, dotted forecast to lease end, crosshair tooltip (arrow keys when focused).
- Table view (`renderMonthTable()`) carries every value for accessibility.

### Import format

CSV/XLSX must have columns `Date` and `Distance` (case-insensitive). Also accepts Dutch aliases: `datum`, `dag`, `afstand`, `kilometers`. Trips outside the lease period are silently skipped.

### Collapsible sections

Each section has a `.section-label` toggle div and a `.sec-body` content div. `toggleSection(bodyId)` adds/removes `.collapsed` class on both.

## Business logic notes

- **Private km** = `totalKm (odometer)` − `sum of all trip km (business)`
- **Budget** = `DAILY_PRIVATE (41) × elapsed lease days`
- **Fiscal deadline** = 30 September each year (or lease end, whichever is sooner)
- **Penalty rate** = €0.10 per excess private km
