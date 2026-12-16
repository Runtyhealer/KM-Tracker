# KM Tracker

A browser-based kilometer registration tool for tracking business and private mileage. Built as a single HTML file — no installation or build step required.

## Features

- **Import trips** from CSV, XLSX, or XLS files (exported from IBS via Submit Expenses → KM & HW)
- **Dashboard** showing total km, business km, actual private km, budget progress, and remaining private km/day
- **Charts** — monthly private km bar chart and running total vs budget line chart
- **Odometer at the top** — update your km-stand in one step; it is also logged as a reading for accurate monthly figures
- **Safe re-import** — importing the same IBS export again skips trips that are already in the list
- **Export** your data as CSV or JSON
- **EN/NL language toggle**
- All data stays in the browser (localStorage) — nothing is sent to a server
- **Autosave to a file** (Edge/Chrome): pick a JSON file once (e.g. in OneDrive) and every change is saved there, so clearing browser data no longer loses your settings and odometer log. Other browsers get a backup reminder.

## Usage

Open `km-tracker.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/km-tracker.html
```

### Importing trips

1. In IBS, go to **Submit Expenses → KM & HW**
2. Export your trips as a `.csv` file
3. Drag and drop the file onto the upload zone in the tool (or click to browse)

The tool will parse the file and add the trips to your overview automatically.

### Exporting data

Use the **CSV** or **JSON** buttons in the trips list to download your data.

## No dependencies to install

The only external dependency is [SheetJS](https://sheetjs.com/) for Excel file support, loaded via CDN. Everything else is vanilla HTML/CSS/JS.
