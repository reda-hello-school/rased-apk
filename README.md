# رصد الدرجات — Android app

A Trusted Web Activity (TWA) wrapper around the gradebook at
https://reda-hello-school.github.io/rased/ .

- Package: com.reda.rased, version 1.2 (versionCode 3)
- Label: رصد الدرجات; launcher icon is the app's own icon
- Only permission: INTERNET (normal, no prompt); minSdk 21, targetSdk 34
- It loads the live URL, so site updates reach installed copies without a rebuild.

## Releases

The signed APK is published as a release asset:
https://github.com/reda-hello-school/rased-apk/releases

## Rebuilding

1. JDK 17, Android SDK platform 34 and build-tools 34.0.0.
2. The release signing key is held by the project owner and is not published in
   this repository. A signed build needs that key supplied locally by the owner.
3. Build: `gradle :app:assembleRelease` with your own signing configuration.

## Source

The app source tree (Gradle files, manifest, resources, launcher icons) is in
`rased-apk-source.zip` in this repo.
