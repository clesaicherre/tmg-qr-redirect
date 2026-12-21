# tmg-qr-redirect

Sends `https://qr.themorangroup.com/<code>` to the TMG QR Codes web app as `…/exec?qr=<code>`.
GoDaddy's forwarding can't do this, because it drops everything after the domain.

- `index.html` and `404.html` are the same page. GitHub Pages serves `404.html` for every path that
  isn't a file, so `/wnt336` loads it and the script reads the code from the address.
- `CNAME` sets the custom domain. In GoDaddy DNS: **CNAME `qr` → `clesaicherre.github.io`**.
- If the web app URL ever changes (a *new* deployment instead of a new version), update `APP` and
  the link in **both** HTML files.

The app itself, and all its data, lives in the private `tmg-qr` repo and the Google Sheet. This repo
holds only this page.
