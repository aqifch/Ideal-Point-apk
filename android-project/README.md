# Ideal - Android WebView App

This is a native Android application wrapper for `https://app.mooco.pk`, built using Kotlin and modern Android standards.

## Features

- **Full-Screen WebView:** Loads the target URL directly.
- **Navigation Handling:** Standard links stay in the app; external links (other domains) open in the system browser.
- **Intent Support:** Supports special schemes like `tel:`, `mailto:`, and `geo:` to open dialers, email apps, and maps.
- **Back History:** Pressing back navigates previous pages within the WebView before closing the app.

## Project Setup

1. **Open Android Studio**.
2. Select **Open** and navigate to the folder containing these files.
3. Wait for Gradle Sync to finish.
4. Connect an Android device or start an Emulator.
5. Click **Run** (Green Play Button).

## Configuration

- **Target URL:** Defined in `MainActivity.kt`.
- **Package Name:** `app.mooco.pk`.
- **Theme Color:** Defined in `colors.xml` (`#2563EB`).

## Requirements

- Android SDK 34 (UpsideDownCake)
- JDK 17 or higher