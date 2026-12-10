# Morning Dose Companion

A small installable web app for a daily morning tablet routine:

- **Today**: log the dose with one tap, then a ring counts down the fasting wait. Log the day's weigh-in.
- **Doses**: a month calendar with a month picker. Tap any day to see, add, edit or delete its dose and weigh-in.
- **Weight**: an interactive chart (touch to read any day), latest, change, lowest and highest weights, a goal estimate based on your recent trend, awards, weekly averages, and every weigh-in grouped by month.
- **Settings**: dose, wait time, units, goal, reminders, import (CSV/JSON), CSV export and backup.

## Sync and privacy

Sign in with Google to sync across devices. Entries are stored in Cloud Firestore under `users/{uid}`. The security rules only let a signed-in person read and write their own document. Firestore's offline cache keeps the app working without signal and uploads changes when you're back online. Without signing in, data stays in the browser on that device.

The Firebase web config in `index.html` identifies the project and is meant to be public. Access is controlled by the Firestore rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## Install on a phone

Open the site in Safari (iPhone) or Chrome (Android) and choose **Add to Home Screen**. It opens full-screen and works offline.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript, no build step)
- `sw.js`: service worker that caches the app for offline use
- `manifest.webmanifest` and icons: home-screen install

Self-recorded data only. This app does not give medical advice.
