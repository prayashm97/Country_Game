# Country_Game

Country Game is an Android app I made in 2016. It was my first app published on Google Play:
https://play.google.com/store/apps/details?id=prayashmishra.com.country_game

## How it works

Think of one of the countries in the game. The app shows four screens, each listing a group of
countries, and asks whether your country is on that screen. Each answer sets one bit of a number,
so after four yes/no answers the final screen can name your country and show its flag.

The 15 countries are: Australia, Canada, China, Egypt, Greece, Greenland, Iceland, India, Italy,
Nepal, Poland, South Korea, Spain, Sweden and the USA. Answering "no" on every screen shows a
"not found" result.

## Code layout

- `MainActivity`: start screen; asks for confirmation before exiting on Back.
- `FirstCountry` to `FourthCountry`: the four question screens. Each passes the running value to
  the next screen in an `Intent` extra.
- `FinalActivity`: maps the final value (1–15) to a country name and flag image.
- Layouts are in `app/src/main/res/layout/`; flag images are in `app/src/main/res/drawable/`.

## Stack

- Java, Android Support Library 23.4.0 (appcompat-v7, design)
- `compileSdkVersion` / `targetSdkVersion` 23, `minSdkVersion` 19
- Android Gradle plugin 2.2.3, Gradle wrapper 2.14.1
- ProGuard enabled for release builds

## Build and run

Open the project in Android Studio, or from the command line:

```bash
./gradlew assembleDebug
```

These versions are from 2016; a current Android Studio will need to upgrade the Gradle plugin,
the wrapper and the support libraries (or migrate to AndroidX) before it builds.

A release build needs your own signing configuration; none is stored in this repository.
`app/app-release.apk` is a previously built release APK.

## Tests

`ExampleUnitTest` and `ApplicationTest` are the Android Studio template tests:

```bash
./gradlew test
```

## Status

Published in 2016, last updated in January 2017; not maintained.

- Prayash Mishra
