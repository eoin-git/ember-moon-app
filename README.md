# Ember Moon app (Android shell)

A thin Capacitor app that opens the live game at https://wolves-vs-dragons.wolfebrogan.workers.dev.
Every "push" of the game updates the app automatically: no reinstall needed.

- Built in the cloud by GitHub Actions (`.github/workflows/android.yml`) on every push to `main`.
- The APK is attached to the **latest** release: open the repo's Releases page on your phone and tap `ember-moon.apk`.
- `keystore/debug.keystore` is a debug key used for every build so new builds install over old ones. It's for sideloading only;
  the Play Store release will need a proper upload key (see the phone app plan).
- Icons/splash come from `resources/` (placeholder red moon).
