# learning.abelkrw.my.id

Static page for Abel Kristanto Widodo's portfolio. `index.html` is built from the private repo
`landing-page-profile` with `node tools/build-static.js`; do not edit it by hand.

The page loads its content and the approved, face-blurred Drive photos from the portfolio's Google Apps
Script web app (`/exec?api=content`, `/exec?api=image&id=...`). Those requests carry no Google cookies,
so visitors signed in to several Google accounts no longer get Apps Script's "unable to open the file"
error that the old iframe showed.

- Text or gallery change (`Content.gs`): deploy a new Apps Script version; nothing here changes.
- Layout or script change (`Index.html`, `Styles.html`, `App.html`): rebuild and replace `index.html`.
