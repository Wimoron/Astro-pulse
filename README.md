# AstroPulse 🪐

**Learn how astronomers find planets around other stars, using real methods and real NASA data.**

One new star every day. Study its data, decide whether a planet is hiding in it, and see how you did. No astronomy background needed.

[**Try the web version**](https://astro-pulse-ashen.vercel.app) · Android app: *add APK / Play Store link here*

<p align="center">
  <img src="docs/screenshots/home.jpeg" width="190" alt="Home" />
  <img src="docs/screenshots/sky.jpeg" width="190" alt="Sky map" />
  <img src="docs/screenshots/lab.jpeg" width="190" alt="Step-by-step lab" />
</p>


---

## What it does

- **Daily Hunt.** A new star every day, about a minute to analyse. Build a streak, earn XP and climb from Cadet to Legend. Unlimited practice stars.
- **Five ways to find a planet.** Each is its own puzzle type:

  | Method | What you look for |
  |---|---|
  | **Dimming** (transit) | A planet crossing its star makes the star slightly dimmer |
  | **Wobble** (radial velocity) | A planet's pull makes its star sway back and forth |
  | **Flash** (microlensing) | A brief extra flash from a planet's gravity |
  | **Position** (astrometry) | The tiny loop a star traces on the sky |
  | **Photo** (direct imaging) | The planet's own dot, moving between two pictures |

- **Real candidates.** Examine real TESS telescope data for planets NASA has not confirmed yet. Call each a planet or a false alarm, then see later whether NASA agreed.
- **Labs.** Pick any real star and work through a method step by step: clean the data, find the repeat, measure the planet. A beginner mode explains every step in plain words and an expert mode shows the numbers.
- **Sky map and catalogue.** Browse thousands of known planet-hosting stars from the NASA Exoplanet Archive.
- **Progress.** Badges, a streak calendar, a collection of planets you measured, shareable result cards and an optional daily reminder.

Free, no ads, no account. Progress stays on your device.

## How a planet is found (the dimming method)

1. **Raw data.** A star's brightness over 27 days, with the star's own wobble and flares mixed in.
2. **Clean.** Fit a slow trend, drop flares, divide by the trend. The wobble goes flat and the dips stay.
3. **Fold.** Stack the data on a trial repeat time. When the repeat is right, all the dips pile into one notch.
4. **Measure.** Depth = (normal brightness − bottom of the dip). The planet's width compared with its star is √depth, so a 1% dip means a planet one tenth as wide.
5. **Check for false alarms.** Odd and even dips that differ, or a second dip halfway round, point to two stars instead of a planet.

## Tech stack

| Area | Tools |
|---|---|
| App | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Android | Capacitor 8 (native shell around a static export), local notifications |
| Data server | Next.js API routes on Vercel (`/api/catalog`, `/api/lightcurve`, `/api/candidates`, `/api/resolve`, `/api/ogle`) |
| Science code | Savitzky-Golay detrending, Box Least Squares period search, phase folding, odd/even and secondary-eclipse checks, seeded puzzle generators |
| Quality | Vitest unit tests, ESLint (strict React Hooks rules), TypeScript, axe accessibility checks |
| CI/CD | GitHub Actions: type check, lint, tests, then a debug APK and (with a keystore secret) a signed Android App Bundle |

## Project layout

```
src/
  app/            Next.js routes and API endpoints
  components/     UI: Home, Daily Hunt, labs, plots, sky map, progress
  lib/            Science and logic: bls, detrend, physics, simulate,
                  hunt, huntmore, methods, candidates, progress
scripts/          Static build for Android
android/          Capacitor Android project
store/            Play Store listing text and graphics
.github/workflows/android.yml
```

## Run it locally

```bash
git clone <this-repo-url>
cd astropulse
npm install
npm run dev          # http://localhost:3000
```

```bash
npm run check        # type check + lint + tests
npm run build        # production build
```

## Build the Android app

The Android app is a static build of the site wrapped by Capacitor. Live NASA data comes from the hosted server, so the app needs its address at build time.

```bash
export NEXT_PUBLIC_API_BASE=https://astro-pulse-ashen.vercel.app
npm run android:sync     # static build + cap sync
cd android && ./gradlew assembleDebug
```

The debug APK is written to `android/app/build/outputs/apk/debug/`.

In CI, set a repository **variable** `API_BASE` (with `https://`). For a signed release bundle also add the secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` and `ANDROID_KEY_PASSWORD`. See [ANDROID.md](ANDROID.md) and [PLAY_STORE.md](PLAY_STORE.md).

## Data sources and credits

- [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/): known planets and TESS Objects of Interest
- [MAST](https://archive.stsci.edu/): TESS and Kepler light curves
- [OGLE](https://ogle.astrouw.edu.pl/): microlensing events

AstroPulse is an independent project. It is **not affiliated with or endorsed by NASA**. Daily puzzles use simulated data, and a "discovery" in the app is a learning exercise, not an official finding.

## What I learned building it

- A one-line Gradle parsing mistake (`versionCode (...).toInteger()`) failed the whole Android build. `Integer.parseInt(...)` fixed it.
- "Not connected to NASA" was a missing `https://` in an environment variable. The code now normalises the address.
- Real scientific data is slow and unreliable, so every request needs a timeout, a fallback and a clear offline state.
- Testing on a real phone exposed layout and tap-target problems that a desktop browser never showed, and led to a much simpler home screen.
- I built this with AI-assisted development. My part was the product decisions, the design, real-device testing and chasing down the real cause of each bug.

## Roadmap

- [ ] Public Play Store release
- [ ] Short guided first puzzle for new users
- [ ] More real-data candidates and a "NASA ruled on your call" notification
- [ ] iOS build

## License

MIT. Add a `LICENSE` file with your name and year before publishing.

---

Built by **Jagreet (Wimoron)**, B.Tech AI & CS, Pune. Feedback and ideas are welcome: open an issue or reach out on LinkedIn.
