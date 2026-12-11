# رصد الدرجات — Android app

A Trusted Web Activity (TWA) wrapper around the gradebook at
https://reda-hello-school.github.io/rased/ .

- Package: com.reda.rased, version 1.1 (versionCode 2)
- Label: رصد الدرجات; launcher icon is the app's own icon
- Only permission: INTERNET (normal, no prompt); minSdk 21, targetSdk 34
- It loads the live URL, so site updates reach installed copies without a rebuild.

## Releases

The signed APK is published as a release asset:
https://github.com/reda-hello-school/rased-apk/releases/download/v1.1/Rased-1.1.apk

## Rebuilding

1. JDK 17, Android SDK platform 34 and build-tools 34.0.0.
2. Decrypt the signing key: `signing/keystore.jks.enc` is AES-256-CBC, PBKDF2,
   200000 iterations. The passphrase is in the owner's vault entry
   "Rased APK source archive passphrase" (agent entry) — never in this repo.
   ```
   openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 \
     -in signing/keystore.jks.enc -out signing/keystore.jks -pass stdin
   ```
3. Build: `KS_PASS=<keystore store password> gradle :app:assembleRelease`
   The keystore alias is `rased`; the store and key passwords are the same value,
   held in the vault entry "Rased APK signing keystore".
4. `.github/workflows/build.yml` is the same GitHub Actions build used for the
   other Hello School APKs; it needs the repository secret `KEYSTORE_PASS` set to
   the store password before it will run.

## Source

The full source tree (Gradle files, manifest, resources, launcher icons,
workflow, and the encrypted keystore) is in `rased-apk-source.zip` in this repo.
