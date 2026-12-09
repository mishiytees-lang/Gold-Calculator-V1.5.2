GOLD CALCULATOR V1.5.2

Upload ALL FIVE application files directly to the ROOT of the new GitHub repository (main branch):
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png

You may also upload this README. Do not put the files inside another folder.

GitHub Pages: Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save.
Wait for the Pages deployment to complete before opening the Pages URL.

V1.5.2 PATCH:
- Physical calculator result now exposes both `w` and `weight` as aliases for total weight. This guards receipt/preview code paths that read either property name.
- Service worker cache key changed to gold-calculator-v1-5.2 so this version does not reuse the previous app cache.

Important:
- This package is based on the uploaded V1.5.1 source. No customer data is included in the ZIP.
- Test physical preview, image/PDF/share, pawn preview, saving and history before live customer use.
- A new GitHub Pages origin has separate browser local storage. Export/backup records from the old app before relying on the new URL.
