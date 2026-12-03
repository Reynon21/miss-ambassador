# MISS AMBASSADOR — Android APK project

This project rebrands the uploaded GownVision Version 9 pageant scoring interface as MISS AMBASSADOR and includes a GitHub Actions workflow to build an installable Android debug APK in the cloud.

## Build using an Android phone and GitHub
1. Extract this ZIP on your phone using Files or ZArchiver.
2. Create a GitHub repository (private is recommended) named `miss-ambassador`.
3. Upload the **contents inside** the `MISS_AMBASSADOR_Android` folder to the repository root. Make sure `.github/workflows/build-apk.yml` is included. If GitHub's mobile upload view hides dot-folders, create the workflow file manually in GitHub using that exact path and copy its contents.
4. Open the repository's **Actions** tab and select **Build MISS AMBASSADOR APK**.
5. Tap **Run workflow**. Wait for the run to finish successfully.
6. Open the completed run, find **Artifacts**, and download `MISS-AMBASSADOR-APK`.
7. Extract the downloaded artifact ZIP and install `app-debug.apk`. Android may ask you to allow installs from your browser or Files app.

## Included app behavior and limitations
- 51 country/candidate records in the supplied source.
- Seven judge scorecards and weighted scoring criteria.
- Candidate photo upload, rotation, ranking, saved records and CSV export.
- Data is currently stored in this browser/app installation using localStorage and IndexedDB. It does not provide secure judge accounts, cross-device cloud sync, or admin-only score visibility. This is a rebranded prototype wrapper, not a secure production competition system.
- The generated APK is a debug APK. A signed release APK requires a signing key and additional release configuration.
