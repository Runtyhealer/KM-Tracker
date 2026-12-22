# KM Tracker: Claude context

Single-file Dutch/English app that tracks business and private km for a lease car. Everything lives in `km-tracker.html` (HTML, CSS and JS, about 140 KB). No build step, no automated tests.

The file is large: grep for the function or id you need and read that range, not the whole file. If this document and the code disagree, trust the code and correct this document.

## Working rules

- Do what I asked. If you notice other work worth doing, list it at the end and leave it alone.
- Check what you changed once, in a desktop browser: no console errors, the changed feature works, NL and EN both render. Don't re-check untouched features.
- Check as much as you need to for changes to stored data, autosave/sync, import or date logic. A mistake there loses or corrupts my data. Test with sample data, never my real file.
- If you couldn't check something, say so.

## Releasing

- `main` is the only branch, and pushing to it is a release: the app compares its `APP_VERSION` with the copy on `main` and offers the update.
- Bump `APP_VERSION` with every push. Fix or tweak: 2.2 → 2.2.1. New feature or visible change: 2.2 → 2.3. Breaking change or full redesign: 2.2 → 3.0.
- If a push gets a 403, stop and tell me. Don't look for or store another credential.
- The repo is public: no real trips, odometer readings, lease dates, tokens, or client or colleague names in files or commits.

## Design

- Keep the v1.8 dark look: animated road with cars in the header, red/green hero card for over/under budget, coloured stat cards. I rejected the light "road signage" redesign (v2.0) because it was less playful and over/under wasn't obvious by colour.
- Desktop only. I never use the app on mobile.
- The odometer card stays at the top because it is updated most often.
- Charts are hand-drawn SVG, no chart library. Y-axes start at 0.

## Business logic

- Private km = odometer (`settings.totalKm`) − sum of all trip km (business).
- Budget = `DAILY_PRIVATE` (41 km/day) × elapsed lease days.
- Fiscal deadline = 30 September each year, or lease end if sooner.
- Penalty = `PENALTY_RATE` (€0.10) per excess private km.

## Data model

```js
// localStorage 'km_tracker_v2'
{
  settings: { leaseStart: 'YYYY-MM-DD', leaseEnd: 'YYYY-MM-DD', totalKm: '24500' }, // totalKm is a string
  trips:    [{ id: string, date: 'YYYY-MM-DD', km: number }],
  readings: [{ id: string, date: 'YYYY-MM-DD', km: number }],
  updatedAt: number // ms, set by save(); decides which copy is newer when syncing
}
// localStorage 'km_lang', 'km_reading_remind_dismiss', 'km_update_dismissed'
// localStorage 'km_backup_meta' → { lastBackup: ms, snoozeUntil: ms }
// IndexedDB 'km_tracker_fs' / 'handles' / 'datafile' → handle of the autosave file
```

## Behaviour that must not break

- **Saving:** always go through `save(d)`. It sets `updatedAt` and triggers autosave.
- **Autosave** (Edge/Chrome, also on `file://`): writes the full dataset to a file I picked. After a browser restart, permission usually needs one click ("Hervatten").
- **Sync** (`syncWithFile`): the newer copy wins, an empty side never overwrites a filled one, and a browser copy with fewer trips + readings than the file asks for confirmation.
- **Clear all:** disconnects autosave first, so the file is kept.
- **Backup reminder:** other browsers get a banner after 14 days without a backup; snooze lasts 3 days.
- **Odometer:** `updateOdometer()` saves `totalKm`, upserts today's reading, and refuses a value below the last earlier reading.
- **Import** (`importRows`): keeps only trips inside the lease period and skips duplicates on date + km, counted per key. Re-importing an export adds nothing, but two identical trips in one file are both kept.
- **Monthly figures** (`getMonthlyData`): private km = odometer at month end − odometer the day before the month − business km. The first month starts from the day before lease start. `interpolateKm()` returns null outside the known range; never show that as 0. Past months add up to `calcStats().actualPrivate`.
- **Dates:** use `isoLocal()` and `parseIso()`, never `toISOString()` (UTC shift in NL). Use `Math.round` for day counts (DST).
- **Text:** strings live in `TRANSLATIONS`; add each key to both `nl` (default) and `en`. Static elements are filled by id in `applyTranslations()`.
