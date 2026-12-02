# FollowCook

An Android app for writing down your own recipes, made for people who are just learning to cook. Each recipe has a name, a photo of the dish, a list of ingredients and step-by-step instructions, and each step can have its own photo. The app works fully offline and the data stays on the phone.

## How to run

You need Node.js 20+, Rust, JDK 17 and the Android SDK and NDK.

```bash
npm install
npm run dev
```

This runs the app in the browser, which is the fastest way to work on it.

To build an APK on Windows:

```bash
powershell -ExecutionPolicy Bypass -File .\scripts\build-apk.ps1
```

The APK will be in the release folder. To run the app on a connected phone with live reload, use `npm run android:dev`.

## Architecture

The app is built with Tauri 2. The interface is React and TypeScript, and the core is Rust.

Recipes are stored in SQLite on the phone. Ingredients and steps are saved as separate rows, so they can be reordered or deleted one by one. Photos are saved as files in the app's private folder. Before saving, they are resized to at most 1400 px and saved as JPEG.

The screens don't talk to the database directly. They use one shared RecipeStore interface. On the phone it works with SQLite, and in the browser it uses localStorage, so the app can be tested without building for Android.

This was a self-study project. I used Claude (AI) as a helper for learning and debugging.
