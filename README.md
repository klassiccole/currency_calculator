## Currency Calculator

I could only find apps on my Android phone that had ads on them when I used their simple multiplication for counting the cash register at night at work. I got fed up with this, so I used Android Studio to make my own.

This is a simple Android app built around counting a cash drawer, with a live-rate currency converter, precious metals reference prices, and a guide section on the way.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/home.png" width="200" /><br /><sub>Home</sub></td>
    <td align="center"><img src="docs/screenshots/counter.png" width="200" /><br /><sub>Counter</sub></td>
    <td align="center"><img src="docs/screenshots/converter.png" width="200" /><br /><sub>Converter</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/metals.png" width="200" /><br /><sub>Precious Metals</sub></td>
    <td align="center"><img src="docs/screenshots/metals-detail.png" width="200" /><br /><sub>Metal detail</sub></td>
    <td align="center"><img src="docs/screenshots/drawer.png" width="200" /><br /><sub>Menu</sub></td>
  </tr>
</table>

## Features

- Home page with tiles for quick access to each tool, plus a navigation drawer available on every screen.
- No ads, no accounts, no tracking.

### Counter

- Count a cash drawer by denomination: 1¢, 5¢, 10¢, 25¢, $1, $5, $10, $20, $50, $100.
- Draggable digit wheels for entering counts, or the quick-entry keypad for fast typing.
- Running total updates as you go, with a clear-all button.

### Converter

- Two live amount boxes: type in either one and the other recalculates instantly.
- One swap button reverses the whole conversion, amounts and currencies together.
- Full-screen searchable picker covering every fiat currency the rate source provides.
- Rates come from [Frankfurter](https://frankfurter.dev), a free and open exchange rate API with no key required.
- The date the rates are from is shown at the bottom of the screen, with a refresh button to force a check for newer rates.
- Rates are cached on device, so the app still works offline using the last known values.
- Adaptive precision: two decimals for normal amounts, four for smaller values, six for very small ones.

### Precious Metals

- Gold (XAU), silver (XAG), platinum (XPT) and palladium (XPD) priced per troy ounce and per gram.
- Reference prices come from the same Frankfurter data, blended across the central banks that report them.
- Tap any metal to see the blended price alongside the individual rate reported by each institution, with its own date.
- A rate that differs substantially from the others is flagged rather than hidden.

### Guide

- A place for reference material: history, rare finds, and collectibles.
- Currently showing a placeholder while the section is designed.

## About the rates

Prices shown in this app are **reference rates**, not live trading quotes. Each source publishes them once or a few times a day, so treat them as accurate to the day rather than to the minute.

Frankfurter aggregates rates published by central banks and monetary authorities. It requires no API key, has no request quotas, and collects no personal data. If a fetch fails, the app falls back to the last saved rates, and then to a small built-in table.

## Requirements

- **Android version**: API Level 21 (Android 5.0) or higher
- **Language**: Kotlin
- **Gradle**: 9.6.0 (wrapper included)
- **Android Gradle Plugin**: 9.5.1
- **Kotlin**: 2.2.10
- **Compose**: Compose UI 1.5.4, Material 3 1.1.2
- **JDK**: 17 or newer

## Installation

1. Open the [Releases](https://github.com/klassiccole/currency_calculator/releases/latest) page.
2. Download the latest `app-debug.apk`.
3. Transfer the APK to your Android device and open it to install.

You will need to allow installs from unknown sources for the app you use to open the file.

## How to use

1. Open the app and pick a tool from the home page or the menu.
2. **Counter**: set the quantity for each denomination; the total updates live.
3. **Converter**: tap either amount box and use the keypad to enter a value. Pick the currencies, and tap the swap button to reverse the direction.
4. **Precious Metals**: tap a metal to see each reporting institution's own rate.

## Development

Built with Jetpack Compose in a single activity, with Navigation-Compose for routing and a small repository layer for rates and preferences.

To build from the command line:

```bash
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/`. To install directly to a connected device:

```bash
./gradlew installDebug
```

### Continuous integration

Every push to `master` builds a debug APK and uploads it as a workflow artifact. Pushing a version tag publishes a GitHub Release with the APK attached:

```bash
git tag v2.2
git push origin v2.2
```

## Roadmap

- Design and populate the Guide section.
- Persist counter sessions and add a count history.
- Unit tests for the conversion math, formatting, and JSON parsing.

## Author

Cole Dorazio
