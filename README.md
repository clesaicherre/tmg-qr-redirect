# tmg-qr-redirect

Sends `https://qr.themorangroup.com/<code>` to its destination. The page asks the TMG QR Codes web app
(`…/exec?qr=<code>&format=json`) where the code goes, which also logs the scan, then sends the phone there itself.
It has to work this way because Apps Script pages run in a frame, and iPhones won't let a frame send the phone
to another site without a tap. Landing-page codes, and any scan where that request fails, open `…/exec?qr=<code>`.
GoDaddy's forwarding can't do this, because it drops everything after the domain.

- `index.html` and `404.html` are the same page. GitHub Pages serves `404.html` for every path that
  isn't a file, so `/wnt336` loads it and the script reads the code from the address.
- `CNAME` sets the custom domain. In GoDaddy DNS: **CNAME `qr` → `clesaicherre.github.io`**.
- If the web app URL ever changes (a *new* deployment instead of a new version), update `APP` and
  the link in **both** HTML files.

The app itself, and all its data, lives in the private `tmg-qr` repo and the Google Sheet. This repo
holds only this page.
