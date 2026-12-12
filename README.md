# tenant move-in check for Android

Matches the tenant at move-in to their application. Written in Kotlin, targeting Android.

The agent takes a selfie at handover and compares it with the photo from the application.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Notes

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## See also

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Only tested on the hardware I had around, so your mileage may vary.
