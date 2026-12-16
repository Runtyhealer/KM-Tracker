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

### Design (v2.1: back to the v1.8 look)

v2.0 had a light "road signage" redesign; the user rejected it (less playful, over/under not obvious by colour). v2.1 restores the v1.8 dark UI: animated road with cars in the header, red/green hero card for over/under budget, coloured stat cards. Keep that style.

### Layout (top → bottom)
1. `<head>` — SheetJS CDN, all CSS
2. Header with animated road, date, version/update chip, NL/EN, help
3. Banners: update, `#readingReminderBanner`, `#backupBanner`
4. **Odometer card** (`.odo-card`, `#totalKm` + `updateOdometer()`): at the top because it is updated most often. Saves `settings.totalKm` and upserts today's reading; refuses a value below the last earlier reading. `#odoLast` shows when it was last updated (`renderOdoLast()`).
5. `#sec-dashboard` (hero + 8 stat cards + progress bar, `renderStats()`)
6. `#sec-monthly` (bar + line chart, 6M/12M/48M), `#sec-forecast`, `#sec-insights`
7. `#sec-upload`, `#sec-trips`
8. `#sec-readings` (odometer log, collapsed), `#sec-settings` (lease dates, clear-all, autosave; collapsed, opened automatically when no lease start is set)
9. `<script>` — all JS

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
| `updateOdometer()` / `renderOdoLast()` | Top odometer card: save km-stand + today's reading / "laatst bijgewerkt" |
| `renderStats()` | Hero (red/green, plus "als je vandaag afrekent" penalty pill when over) + stat cards + progress bar (budget marker, overshoot in red) |
| `renderTable()` | Trip list grouped per month (month row with total), hover trash button per trip |
| `renderMonthly()` | Bar + line chart (SVG, no chart library) |
| `renderForecast()` | Lease-end forecast cards |
| `renderInsights()` | Insights list |
| `handleFile(file)` | Entry point for CSV/XLSX/XLS import |
| `parseCsv(text)` | Parses CSV, calls `importRows()` |
| `parseExcel(buf)` | Parses XLSX via SheetJS, calls `importRows()` |
| `importRows(rows, hdr)` | Filters by lease period, skips duplicates (date + km, counted per key: re-importing the same export adds nothing, two identical trips in one file are both kept), saves trips |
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

Two locales: `nl` (default) and `en`. Strings live in `TRANSLATIONS`. `T('key')` looks up current `lang`. `applyTranslations()` sets each static element by id. Add a key to **both** locales.

### Monthly figures

`getMonthlyData('6m'|'12m'|'48m')`: per month, private km = odometer at month end − odometer the day before the month (first month: day before lease start) − business km. `interpolateKm(date, pts)` interpolates over `buildOdoPoints()` = readings + anchors (0 km the day before lease start, `settings.totalKm` today) and returns null outside that range (old bug: months before the first reading showed 0). Past months add up to `calcStats().actualPrivate`. Use `isoLocal()` / `parseIso()` for dates, never `toISOString()` (UTC shift in NL); day counts use `Math.round` (DST).

### Charts (no external library)

SVG drawn in JS (`renderBarChart`, `renderLineChart`) with a fixed viewBox. Y-axes start at 0 with `niceStep()` ticks; legends are HTML (`#barLegend`, `#lineLegend`). Number helpers: `nfmt(n, dec)` (locale decimals), `signed(n)` (real minus sign). Desktop only: the user never uses the app on mobile.

### Collapsible sections

Each section has a `.section-label` toggle div and a `.sec-body` content div. `toggleSection(bodyId)` adds/removes `.collapsed` class on both.

## Business logic notes

- **Private km** = `totalKm (odometer)` − `sum of all trip km (business)`
- **Budget** = `DAILY_PRIVATE (41) × elapsed lease days`
- **Fiscal deadline** = 30 September each year (or lease end, whichever is sooner)
- **Penalty rate** = €0.10 per excess private km
