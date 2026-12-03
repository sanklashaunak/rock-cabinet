ROCK CABINET - standalone app
=============================

This folder is the whole app. It doesn't use Claude or any account, and all
your rocks and photos are saved on the phone itself.

1. PUT IT ONLINE (free, one time)
   A phone can only install an app from a web address, so upload this folder
   to a free host. Either:

   GitHub Pages
     - Make a free GitHub account and create a new public repository
       (for example "rock-cabinet").
     - Use "Add file" > "Upload files" and drag in everything in this folder
       (not the folder itself, just the files inside it).
     - Go to Settings > Pages, set Source to "Deploy from a branch",
       pick "main" and "/ (root)", then Save.
     - After a minute your app is at https://YOUR-NAME.github.io/rock-cabinet/

   Netlify
     - Make a free Netlify account, open "Netlify Drop" and drag this whole
       folder onto the page. It gives you a https://....netlify.app address.

2. INSTALL IT ON YOUR PHONE
   - Android (Chrome): open the address, tap the menu, then "Install app"
     or "Add to Home screen".
   - iPhone (Safari): open the address, tap Share, then "Add to Home Screen".
   It opens full screen from its own icon and works offline.

3. KEEP A BACKUP
   Everything is stored on that phone only. Uninstalling the app, clearing
   browser data or changing phones erases it. Use the box icon (top right) >
   "Download backup" now and then. Restore the file on a new phone the same way.

   Moving rocks over from the Claude version: download a backup there, then
   restore it here. The files work in both.

UPDATING THE APP LATER
   If you change any file, also change VERSION in sw.js (for example to
   rock-cabinet-v2), then upload the files again. Phones pick up the new
   version the next time the app is opened online.
