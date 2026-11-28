# Aplikasi Android Anti-Floating Window (WebView + Kotlin)

Proyek Android siap kompilasi menggunakan **GitHub Actions** untuk membungkus halaman HTML menjadi APK dengan proteksi anti-layar mengambang (*floating window* / *overlay*).

## Cara Build APK di GitHub
1. Ekstrak file ZIP ini di komputer Anda.
2. Buat repositori baru di GitHub (misalnya `aplikasi-terproteksi`).
3. Unggah seluruh isi folder hasil ekstraksi ke repositori tersebut (pastikan folder tersembunyi `.github/workflows/build-apk.yml` ikut terunggah).
4. Buka tab **Actions** pada repositori GitHub Anda dan tunggu proses **Build Android APK** selesai (ikon centang hijau).
5. Unduh file APK pada bagian **Artifacts** (`aplikasi-terproteksi-debug`) di halaman hasil build.

## Mengganti Halaman HTML
Edit atau ganti file `app/src/main/assets/index.html` dengan halaman web Anda. Setiap kali file diperbarui di GitHub, APK versi terbaru akan otomatis dibuat ulang.
