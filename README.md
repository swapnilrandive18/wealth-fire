# wealth-fire
Offline-first personal wealth tracker and FIRE retirement planner. Monthly portfolio updates, asset allocation, glide path and stress tests. Installs on a phone as a home-screen app, and all data stays on your device.

FILES
  index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, apple-touch-icon.png   -> upload these to a web host
  my-data-backup-PRIVATE.json  -> YOUR numbers. NEVER upload this to the host. Keep it on your phone / iCloud Drive.

The hosted copy contains only neutral sample numbers, so it is safe to host publicly.

STEP 1 - PUT THE APP ON A FREE HTTPS HOST (needed once)
  Option A  Netlify Drop: open app.netlify.com/drop, drag the 6 app files (NOT the private json) in, copy the https link.
  Option B  GitHub Pages: create a repo, upload the 6 app files, Settings > Pages > deploy from main branch, copy the link.

STEP 2 - INSTALL ON YOUR iPHONE
  1. Open the link in SAFARI (not Chrome).
  2. Tap Share > Add to Home Screen > Add.
  3. Open the app from the home screen once while online (this saves it for offline use).

STEP 3 - LOAD YOUR DATA
  1. Save my-data-backup-PRIVATE.json to iCloud Drive / Files on the phone (AirDrop or email it to yourself).
  2. In the app: Settings > Backup & restore > Import backup > choose that file.

KEEP YOUR DATA SAFE
  Data is stored only inside the app on your phone. Use Settings > Export backup regularly and keep the file in iCloud Drive.
  Deleting the app or clearing Safari data removes it.

UPDATING THE APP LATER
  Replace the files on the host. Edit sw.js and change "wealth-v1" to "wealth-v2" so phones pick up the new version.
