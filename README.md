# New Generation

An Android app for a community organisation. It brings live audio and video streams, a recorded media library, books and a songbook, and the organisation's locations together in one app, in three interface languages, with light and dark themes.

**Live on Google Play:** https://play.google.com/store/apps/details?id=lv.ng.app

## Screenshots

| Home (light) | Home (dark) | Media library |
|:---:|:---:|:---:|
| <img src="screenshots/01-home-light.png" width="240"> | <img src="screenshots/02-home-dark.png" width="240"> | <img src="screenshots/03-media-library.png" width="240"> |
| **Books** | **Locations** | **About** |
| <img src="screenshots/04-books.png" width="240"> | <img src="screenshots/05-locations.png" width="240"> | <img src="screenshots/06-about.png" width="240"> |

## What the app does

- **Live audio and video streaming** — a stream player in the app, plus a notification when a live stream starts.
- **Media library** — recorded audio and video, browsable and playable in the app.
- **Books** — in-app reading with saved bookmarks.
- **Songbook** — songs with bookmarks and a built-in audio player.
- **Locations** — each location with its address and schedule, a one-tap call action and a route action.
- **Three languages** — Russian, Latvian and English, switchable inside the app.
- **Light and dark themes** — the full interface in both, including the media and reading screens.
- **No ads, no sign-up, no tracking** — nothing to register for, no advertising SDKs, and the Google Play data-safety declaration states that no data is collected and nothing is shared with third parties.

## Tech

- **Platform:** Android, shipped as an app bundle (AAB) through Google Play, with a 100% rollout in 178 countries.
- **Interface:** a custom design system (cards, full-bleed imagery, a purple brand palette), built out screen by screen rather than assembled from a UI kit.
- **Localisation:** Russian, Latvian and English, with the language switch in the top bar of every screen.
- **Theming:** light and dark variants of every screen.
- **Content:** live streams, audio and video recordings, books, songs and location details are delivered from the organisation's own web infrastructure; there is no user account system.
- **Privacy:** no sign-up, no analytics or advertising SDKs, no tracking.

## How it was built

A solo project, end to end:

1. **Design** — the app's screens, navigation, icons and card layouts were designed first, and the visual language (purple brand colour, full-bleed imagery, large rounded cards) was carried across every section.
2. **Development** — the screens were implemented against the organisation's content and streams, then iterated: layout, typography, loading states and the dark theme were reworked across versions.
3. **Testing** — tested on physical Android devices, including both themes, all three languages and the live-stream notification.
4. **Release** — prepared the store listing, screenshots, content rating and data-safety declarations, took the app through Google Play review, and shipped updates (production rollout in 178 countries).
5. **Maintenance** — release management and updates through Google Play.

## Links

- Google Play: https://play.google.com/store/apps/details?id=lv.ng.app
- Developer page: https://play.google.com/store/apps/developer?id=Pavels+Dubovskis
