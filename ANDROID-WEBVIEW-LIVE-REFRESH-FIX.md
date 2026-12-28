# Poortopia Android WebView live refresh fix

This branch keeps the existing Android project ZIP files unchanged and adds a reproducible build workflow.

## What changed
- The app starts at the current hosted Poortopia URL instead of restoring an old WebView navigation snapshot.
- The WebView HTTP resource cache is cleared on app start.
- The first page request asks for fresh content; normal HTTP cache validation is restored after the page loads.
- Cookies and origin storage (localStorage / IndexedDB) are deliberately preserved, so the fix does not sign players out or erase player-side data.
- Only HTTPS navigation to poortopia-game.nekohost.id is allowed.

## Build
A GitHub Actions workflow builds the patched APK from the existing source archive. Open Actions and download the artifact named `Poortopia-WebView-Live-Refresh-Fix`.

## Important
This addresses stale WebView entry/content as a likely client-side cause. It does not by itself prove or fix server-side world snapshot replication. Verify the same account/world in Chrome and the built APK after installation.
