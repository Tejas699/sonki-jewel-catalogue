# Sonki Jewel — GitHub Pages

Zero-cost static catalogue site. Upload these files to the root of a **public** GitHub repository and enable GitHub Pages from `main` / root.

## Files
- `index.html` — site structure
- `styles.css` — responsive cream + royal-gold theme
- `app.js` — Google Sheets CSV loader, search, categories, stock filtering, WhatsApp enquiries and click-to-open image gallery
- `config.js` — catalogue CSV URL and contact settings

## Step 1 — Prepare Google Sheets
Spreadsheet ID: `1-j0yR-ApAdLOukHzZjPaCBWOlrpOVH23qWko1V62e5s`

Keep these headers in `Public_Catalogue` row 1:
`Product_ID | Product_Name | Category | Price | Description | Photo_Link | New_Arrival | Availability`

Add `Availability` in column H if missing. Based on the existing Inventory layout shown earlier (A Product_ID, B Product_Name, C Category, D Price, E Description, F Photo_Link, G Stock_Qty, H Availability, I New_Arrival), put this in `Public_Catalogue!H2` and fill down:
`=IFERROR(VLOOKUP(A2,Inventory!A:H,8,FALSE),"Out of Stock")`

Only the availability label is copied to the public tab. Do not publish the Inventory tab or the entire spreadsheet.

### Publish only the Public_Catalogue tab
1. Open the spreadsheet.
2. Choose **File → Share → Publish to web**.
3. Select **Public_Catalogue** (not Entire document).
4. Choose **Comma-separated values (.csv)**.
5. Click Publish and copy the published CSV URL.

Google help: https://support.google.com/docs/answer/183965

## Step 2 — Configure
Open `config.js` and replace `PASTE_PUBLIC_CATALOGUE_CSV_URL_HERE` with the published CSV URL. Optional: add the public Drive collection-folder URL to `DRIVE_FOLDER_URL`.

Every product photo in Drive must be accessible to anyone with the link. The page converts Drive file links to thumbnail URLs.

## Step 3 — GitHub
1. Create a new repository named `sonki-jewel-catalogue`.
2. Set it to **Public** (GitHub Free requires a public repo for Pages).
3. Upload all five files to the repository root and commit.

Do not put passwords, API keys, private customer data, or the private Inventory tab in this repository.

## Step 4 — Enable Pages
1. Repository → **Settings** → **Pages**.
2. Build and deployment → **Deploy from a branch**.
3. Branch `main`, folder `/ (root)` → Save.
4. Wait for deployment. URL format: `https://YOUR-GITHUB-USERNAME.github.io/sonki-jewel-catalogue/`

Official guide: https://docs.github.com/en/pages/quickstart

## Step 5 — Test
Test the link in regular Chrome/Brave, Incognito, another Google account, and a phone browser without signing in. Check product photos, stock visibility, search, categories, gallery previous/next/close, WhatsApp and Instagram.

Notes: Google Sheet updates appear when the site is refreshed; published updates can take a few minutes. This is a catalogue, not an online payment/checkout system. GitHub Pages is free for public repositories on GitHub Free, and the repository source code is public.
