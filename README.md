# Lara Music / PulsePlay

A Turkish-first audio player website with an optional audio API and a small Android WebView app. The site and APK are public.

## Website

The static website is in `site/`. Enable GitHub Pages with **Settings → Pages → GitHub Actions**. The `Deploy website` workflow publishes it on pushes to `main`.

## Android APK

The `Build public APK` workflow builds a debug APK when code is pushed to `main`, or when manually started from the **Actions** tab. It publishes the APK as `app-debug.apk` in the public `latest` GitHub release. The website's **APK İndir** button links to that download.

The Android app opens the public website, so it requires an internet connection. Debug APKs are unsigned for Play Store distribution; Android may ask users to confirm installation from a browser.

## Audio backend

Search and streaming need an API that accepts `GET /search?q=...` and returns JSON in the form `[{ "title": "...", "artist": "...", "audioUrl": "https://...", "thumbnail": "https://..." }]`. Configure its base URL in **Tema → Ses altyapısı sunucu adresi**. No backend or audio source is bundled.
