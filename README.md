# Firebase setup (required for multi-device secure judging)

1. Create a Firebase project and register an Android app with package ID `com.magentapredators.pageant`.
2. Enable Firebase Authentication (Email/Password) and Cloud Firestore.
3. Deploy `firestore.rules` with Firebase CLI: `firebase deploy --only firestore:rules`.
4. Set Firebase custom claims from a trusted Admin SDK environment: exactly one account gets `{ role: "admin" }`; each judge account gets `{ role: "judge" }`.
5. Do not put Admin SDK credentials or service-account JSON in the Android app.

The included rules make score documents private to the Super Admin. Judges can submit only score documents bearing their own authenticated UID. The existing GownVision HTML has not yet been migrated to these Firestore collections; this is a security/backend scaffold, not a completed live Firebase integration.
