# Site Diary – install on iPhone (free)

Files: index.html, manifest.json, sw.js, icons/ (all must be uploaded together, same folder).

## Why hosting is needed
iPhone only runs a service worker (offline mode) and a proper Home Screen app from an HTTPS address.
Opening index.html from Files or from a local-network http:// address will NOT give you offline/PWA mode.

## Free HTTPS hosting: GitHub Pages
1. Create a free account at github.com, then New repository (e.g. site-diary).
2. Add file > Upload files: upload index.html, manifest.json, sw.js and the icons folder. Commit.
3. Settings > Pages > Source: Deploy from branch, main, / (root). Save.
4. After about a minute your app is at https://YOURNAME.github.io/site-diary/
(Cloudflare Pages and Netlify free plans work the same way.)

## Install on iPhone
1. Open the URL in Safari (not Chrome). Wait for it to fully load once while online.
2. Share button > Add to Home Screen > Add.
3. Open it from the Home Screen icon. Check Settings for backup options.
4. Switch on Airplane Mode and reopen it to confirm offline mode on your own phone.

## Limitations
- First load needs internet (to fetch the app and 3 libraries, which are then cached).
- Safari and the Home Screen app keep SEPARATE data. Install first, then enter data. Move data with Backup ZIP / Restore.
- Free repos are public: the app code is visible, your site data is not (it never leaves the phone).
- Data lives only on the phone. Deleting the app or clearing Safari website data erases it. Back up weekly.
- After you change files, bump V in sw.js (sitediary-v2 > v3) so phones refresh. Data is never touched by updates.

## Backup / restore
Settings > Backup ZIP > Save to Files (or AirDrop/iCloud). Restore: Settings > Restore > choose the .zip. It is validated before anything is replaced, and you must confirm.
