# Damdas 3D — APK

Game Damdas 3D (Batu vs Bata) dibungkus WebView Android. Satu file game
di `app/src/main/assets/index.html` (Relay v4, online pakai kode 6 digit
lewat relay MQTT — butuh internet saat main online).

- Nama app: **Damdas 3D**
- Package: `com.heruse.damdaman`
- minSdk 26 (Android 8.0+), targetSdk/compileSdk 34, portrait, fullscreen

## Build via GitHub Actions

Push folder ini sebagai repo GitHub, lalu workflow
`.github/workflows/build-apk.yml` jalan otomatis (atau manual lewat
tab Actions → Build Damdas 3D APK → Run workflow). Hasilnya artifact
`damdas-3d-apk` berisi `damdas-3d-debug.apk` — download, install di HP
(izinkan install dari sumber tidak dikenal). APK debug, belum signed
untuk Play Store.

Update game: ganti `app/src/main/assets/index.html` dengan versi baru,
push lagi.
"# damdaman-apk" 
