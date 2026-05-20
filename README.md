# Desktop Browser

A tiny Android browser that loads every site as if you were on a desktop Chromium. Because the WebView **is** the browser (not an iframe inside a page), there's no X-Frame-Options to fight, no UA spoofing limit, and no scaling tricks — sites just load like they would on a laptop.

## What it does differently

- **Real desktop User-Agent** — set on the WebView itself via `setUserAgentString`, not via JS spoofing. Sites that decide layout by UA serve the desktop site.
- **Wide-viewport + overview mode** — the WebView reports the natural page width to CSS, so responsive sites also serve the desktop layout.
- **No iframe** — no `X-Frame-Options` / `frame-ancestors` blocking. Google, YouTube, banks, Twitter/X — all just work.
- **Cookies persist** across launches. Logins survive.
- **Native pinch-zoom** and back-gesture history.

## Three ways to get an APK

### 1. GitHub Actions (no local tools needed)

1. Create a new GitHub repo (public or private — both work on the free tier).
2. Push the contents of this folder to it. From a desktop with git installed:
   ```bash
   cd DesktopBrowser
   git init
   git add .
   git commit -m "initial"
   git branch -M main
   git remote add origin git@github.com:YOU/desktop-browser.git
   git push -u origin main
   ```
   Or upload via the GitHub web UI ("Add file → Upload files").
3. Open the **Actions** tab → wait ~2 minutes for the build to finish.
4. Click the green run → scroll to **Artifacts** → download `desktop-browser-debug-apk`.
5. Unzip, transfer `app-debug.apk` to your phone, install (you'll need to allow installation from unknown sources).

### 2. Android Studio

1. Open Android Studio → **File → Open** → select the `DesktopBrowser` folder.
2. Wait for Gradle sync to finish.
3. Plug in your phone with USB debugging on, or start an emulator.
4. **Run → Run 'app'**.

### 3. Command line (if you have the Android SDK installed)

```bash
cd DesktopBrowser
gradle wrapper --gradle-version 8.5
./gradlew assembleDebug
# APK lands at: app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

You need:
- JDK 17
- Android SDK platform-tools + platform 34 + build-tools 34
- Either `ANDROID_HOME` set or a `local.properties` with `sdk.dir=/path/to/sdk`

## Tweaks

- **UA string** — edit `DESKTOP_UA` in `MainActivity.kt`. Bump the Chrome version every few months if sites start nagging.
- **Homepage / search engine** — `HOMEPAGE` and `SEARCH_PREFIX` constants, same file.
- **Theme colours** — `app/src/main/res/values/colors.xml`.
- **Mobile UA fallback** — the overflow menu (⋮) toggles it per-session.

## Why this works where the HTML version didn't

| Limitation in HTML version | How the APK avoids it |
|---|---|
| JS can't change the User-Agent header | `WebSettings.userAgentString` *is* the header the WebView sends |
| `X-Frame-Options` blocks framing | There's no frame — the page renders directly in the WebView |
| Iframe scaling hack made text tiny | The WebView is full-screen; pinch-zoom is native |
| No cross-session cookies / login | Cookies are stored by Android WebView per-app |
| Cross-origin scripts couldn't run | Same-origin from the page's perspective; everything works |

## Permissions used

Only `INTERNET` and `ACCESS_NETWORK_STATE`. No tracking, no analytics, no ads.

## License

Public domain / do whatever you want.
