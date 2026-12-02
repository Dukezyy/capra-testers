# Capra Journal for Android and iOS

A Capacitor 9 app that opens the live journal (`https://caprajournal.up.railway.app/app.html`) in a full-screen web view, with the Capra icon, a dark splash screen and dark system bars.

- App id: `com.capratrade.journal` (Android `applicationId` and iOS bundle id)
- The address it opens is `server.url` in `capacitor.config.json`. Change it there when the domain changes (for example to `https://journal.capratrade.com/app.html`), then run `npx cap sync`.
- `www/offline.html` shows when the phone has no connection.
- The site adds `CapraJournalApp` to the user agent check: inside the app the login page offers email only, because Google blocks sign-in from embedded web views.

## Build

Android needs JDK 21 and the Android SDK (Android Studio installs both):

```
npm ci
npx cap sync
cd android && ./gradlew assembleDebug     # app at android/app/build/outputs/apk/debug/app-debug.apk
```

iOS needs a Mac with Xcode: `npx cap sync ios`, then `npx cap open ios` and Run.

## Mobile agent testers

In the testers workflow use `app_dir` = this folder (`.` when it is the repo root) and `app_id` = `com.capratrade.journal`. The build detects Capacitor on its own.

## Before an App Store or Play Store release

Loading a remote site is meant for testing. Apple usually rejects apps that only wrap a website (guideline 4.2), so a store release needs app-only value first: push notifications for prop firm rule alerts, Face ID lock, home-screen widgets, or the web app bundled inside the app.
