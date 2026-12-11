# Bluegleam for Android

An Android app for [Bluegleam](https://github.com/federicocandiago/bluegleam), the desktop in the browser. It wraps the web desktop of any
Bluegleam instance in a native window. It is a twin of [kalban-app](https://github.com/federicocandiago/kalban-app).

- **First launch:** asks only for the address, in Italian or English to match the phone's language. It checks
  the address and reads the instance's web manifest to find the start page and the instance's paths. It never
  asks again. To switch instances, clear the app's data.
- **System bars** take the colour of Bluegleam's own bar (the status bar its top, the navigation bar its bottom), so
  they follow the theme and light and dark mode; on other pages, the colour of the page.
- **Links** inside the instance stay in the app. Anything else opens in the browser or the matching app.
- File uploads, downloads with the session cookies, and the page history for back where there is no desktop.
- **Back on the desktop** works on Bluegleam's windows, by the edge the gesture starts from (Android 14 and later
  tell it): **from the left edge** the window in front is **minimized**, **from the right edge** it is **closed**
  (as its ✕: unsaved changes ask first). Where Android doesn't say the edge — before Android 14, or with the three
  buttons — back minimizes. Whatever is open over the desktop (a question, a menu, the Start menu, a panel) closes
  first. With no window in sight, the left edge does nothing and the right edge reloads the desktop (not while a
  minimized window has unsaved changes): on the desktop, back never leaves the app — the Home gesture does.
  The app only passes the gesture and its edge to the page (`GleamShell.back(edge)`, Bluegleam 1.0.0 from
  December 2026), which decides: a new behaviour comes with Bluegleam, without a new app. Away from the desktop
  (another page), or with an older Bluegleam, back walks the page history, then leaves the app as usual.
- **Camera:** asked only the first time a page of the instance wants it (the Scanner), never at start; only the
  camera, only for the instance's own pages. Said no for good, the Scanner offers photos instead, and a note tells
  where Android turns it back on.
- **Notifications** without Firebase: once the page gives the phone its token, Android asks the instance for news
  every quarter of an hour (WorkManager), even with the app closed.
- **Print:** Bluegleam's «File › Print…» (Sheets, the text editor, Boards) hands the document to Android's print
  service, which also saves it as a PDF.
- **Share:** «Read later» is among the places a link can be shared to, from any app. A small page of the instance
  saves it (one tap), then the app goes back to where the link came from.
- Debug builds let the page be inspected (`chrome://inspect`) and driven by the end-to-end tests.
- Targets Android 17 (API 37). Needs Android 12 (API 31) or later.

## Build

Requirements: JDK 17 and the Android SDK with platform `android-37.0`. Set the SDK path in `local.properties`
(`sdk.dir=…`) or with `ANDROID_HOME`.

```sh
./gradlew assembleDebug        # app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug         # build and install on a connected device
```

## Try it against a local server, over USB

```sh
adb reverse tcp:8000 tcp:8000  # the phone's localhost:8000 is the computer's
```

Then type `http://localhost:8000` on first launch. Being "localhost", the page is a secure context: the service
worker and the installable app work without https, and nothing is exposed to the network.

Release builds are signed when a properties file is found at `~/.android/bluegleam-release.properties` (or at the
path in `BLUEGLEAM_SIGNING`), with `storeFile`, `storePassword`, `keyAlias`, `keyPassword`.

## License

[GNU General Public License v3.0](LICENSE).

It uses these free libraries:

| Library | Authors | Licence |
|---|---|---|
| [AndroidX WebKit](https://developer.android.com/jetpack/androidx/releases/webkit) 1.14.0 | The Android Open Source Project | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [AndroidX WorkManager](https://developer.android.com/jetpack/androidx/releases/work) 2.10.0 | The Android Open Source Project | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| [Kotlin](https://kotlinlang.org) standard library | JetBrains s.r.o. and contributors | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

Inside the app, Bluegleam's own **Licences** page (`/licenses`, under the sign-in page) lists these too.
