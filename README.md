# Runner Live

Game runner untuk live TikTok. Tim Maju (ikon kiri) vs Tim Mundur (ikon kanan), 25.000 m.
Ikon gift bisa disentuh manual tanpa efek sentuhan, jadi terlihat seperti ikon biasa.

## Build APK lewat GitHub Actions
1. Upload seluruh isi folder ini ke repo GitHub (branch `main`).
2. Buka tab **Actions** -> workflow **Build Runner Live APK** (jalan otomatis saat push, atau klik *Run workflow*).
3. Setelah selesai, unduh APK di bagian **Artifacts** (`RunnerLive-debug` / `RunnerLive-release`).

## Struktur
- `app/src/main/assets/` : seluruh game web (index.html, Run/, map/, assets/)
- `app/src/main/java/.../MainActivity.java` : WebView fullscreen landscape
- `.github/workflows/build-apk.yml` : workflow Gradle

Edit game cukup di `app/src/main/assets/index.html`.
