# Job application tracker

A small job tracker for phone and laptop. Static page on GitHub Pages, sign-in and data in Firebase.

## Setup

1. Create a project at https://console.firebase.google.com (free Spark plan).
2. Authentication > Sign-in method: enable Email/Password.
3. Authentication > Users > Add user: your email and a new password.
4. Authentication > Settings > User actions: turn off "Enable create (sign-up)".
5. Firestore Database > Create database (production mode). In Rules, paste `firestore.rules` with your User UID, then Publish.
6. Project settings > Your apps > Web: register an app and copy its values into `firebase-config.js`.
