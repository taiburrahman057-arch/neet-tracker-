# NEET Tracker app

`www/` holds your tracker (index.html) plus PWA files. `icon-source.png` is the app icon.

## Easiest: get the Android APK with no setup (GitHub)
1. Make a free GitHub account, create a new repository, upload ALL files in this folder (keep the .github folder).
2. Open the repo > Actions > "Build APK" > Run workflow.
3. After ~5 minutes, open the finished run and download "NEET-Tracker-apk". Unzip it, send app-debug.apk to your phone and install it (allow "install unknown apps").

## Android with Android Studio
npm install
npx cap add android
npx cap sync android
npx cap open android      (then Build > Build APK(s))

## iPhone (needs a Mac with Xcode)
npm install
npx cap add ios
npx cap sync ios
npx cap open ios          (pick your iPhone, press Run; free Apple ID apps expire after 7 days)
For TestFlight or the App Store you need the $99/year Apple Developer account.

## No Mac? Install on iPhone as a web app
Upload the `www` folder to a free host (Netlify Drop, GitHub Pages), open the link in Safari, tap Share > Add to Home Screen. It opens full screen and works offline.

## Notes
- Your data is stored inside the app. Use Settings > Export to back it up before uninstalling.
- Re-run `npx cap sync` after you change anything in www/.
