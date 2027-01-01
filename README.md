# New Generation

An Android app for a community organisation. It brings live audio and video streams, a recorded media library, books and a songbook, and the organisation's locations together in one app, in three interface languages, with light and dark themes.

**Live on Google Play:** https://play.google.com/store/apps/details?id=lv.ng.app

## Screenshots

<p align="center"><b>Media library: the music and live-stream entries</b><br>
<img src="screenshots/03-media-library.png" width="520"></p>

<p align="center"><b>Songbook: the songs of the latest broadcast, each row with its own player</b><br>
<img src="screenshots/04-songbook.png" width="340"></p>

<p align="center"><b>Audio player: shuffle, previous, play, next and the queue</b><br>
<img src="screenshots/05-player.png" width="520"></p>

## What the app does

- **Live audio and video streaming**: a stream player in the app, plus a notification when a live stream starts.
- **Media library**: recorded audio and video, browsable and playable in the app.
- **Books**: in-app reading with saved bookmarks.
- **Songbook**: songs with bookmarks and a built-in audio player.
- **Locations**: each location with its address and schedule, a one-tap call action and a route action.
- **Three languages**: Russian, Latvian and English, switchable inside the app.
- **Light and dark themes**: the full interface in both, including the media and reading screens.
- **No ads, no sign-up, no tracking**: nothing to register for, no advertising SDKs, and the Google Play data-safety declaration states that no data is collected and nothing is shared with third parties.

## Tech

- **Architecture:** a single-page app in plain HTML, CSS and JavaScript, with no framework. All the logic runs in JavaScript, and the same app is packaged for Android and iOS.
- **App files:** `index.html` holds the app, `sw.js` is the service worker that gives offline access and updates, `skin.js` handles the visual theme, `manifest.json` makes it installable, and the content lives in separate JSON data files.
- **Backend:** Cloudflare Workers in JavaScript (the `ngapp` Worker) serve the site and the backend. Push notifications run in a separate Worker, `ng-push`.
- **Android:** a Trusted Web Activity wrapper, so the app runs Chrome inside the package, with no Kotlin or Java code. Shipped through Google Play as an app bundle (AAB), 100% rollout in 178 countries.
- **iOS:** a small Swift wrapper around WKWebView, generated with PWABuilder and then customised (Firebase removed). It opens the same site.
- **One codebase:** a change is deployed once to Cloudflare and appears in the web, Android and iOS apps at the same time, with no new store release.
- **Interface:** a custom design system (cards, full-bleed imagery, a purple brand palette), built out screen by screen rather than assembled from a UI kit.
- **Localisation:** Russian, Latvian and English, with the language switch in the top bar of every screen.
- **Theming:** light and dark variants of every screen.
- **Privacy:** no sign-up, no analytics or advertising SDKs, no tracking.

## How it was built

A solo project, end to end:

1. **Design**: the app's screens, navigation, icons and card layouts were designed first, and the visual language (purple brand colour, full-bleed imagery, large rounded cards) was carried across every section.
2. **Development**: the screens were implemented against the organisation's content and streams, then iterated: layout, typography, loading states and the dark theme were reworked across versions.
3. **Testing**: tested on physical Android devices, including both themes, all three languages and the live-stream notification.
4. **Release**: prepared the store listing, screenshots, content rating and data-safety declarations, took the app through Google Play review, and shipped updates (production rollout in 178 countries).
5. **Maintenance**: release management and updates through Google Play.

## Links

- Google Play: https://play.google.com/store/apps/details?id=lv.ng.app
- Developer page: https://play.google.com/store/apps/developer?id=Pavels+Dubovskis
