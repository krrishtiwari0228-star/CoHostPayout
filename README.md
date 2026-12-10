# CoHostPayout — Tester v0.1

A browser-only owner statement calculator for short-term rental co-hosts.

## Input modes

- **Import CSV:** upload an Airbnb/Vrbo-compatible CSV, map the columns, and keep the mapping in this browser's localStorage.
- **Manual entry:** add booking rows without uploading a file.
- **Quick summary:** enter monthly gross revenue, cleaning fees and platform host fees without booking-level details.

All modes use the same commission and expense calculation and feed the same owner statement preview/PDF export.

## Run locally

Open `index.html` in a modern browser. An internet connection is needed to load the CDN libraries and Google Fonts. No application server or backend is required.

## GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then Save.
4. Once the repository is public (required for GitHub Free Pages), the published URL will appear in the Pages settings.

## Privacy and limitations

- CSV parsing and calculations run in the browser. Files are not sent to a CoHostPayout backend.
- Column mappings and theme preference are stored in localStorage on the current device.
- This tester uses third-party CDN dependencies (Tailwind, PapaParse, jsPDF, AutoTable and Google Fonts); those providers receive ordinary network requests when assets load.
- Financial figures must be checked against the source platform export and the owner agreement. The app is not accounting or tax advice.
- This is an early tester, not a production-verified accounting product. Validate real Airbnb/Vrbo exports and edge cases before relying on statements.

CoHostPayout is an independent utility and is not affiliated with or endorsed by Airbnb or Vrbo.
