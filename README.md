# Screen Translator Pro — Official Android Releases

Distribusi rilis resmi & auto-update **Screen Translator Pro Mobile** (© 2026 Create By MasTomi).

- **Versi Terbaru:** `v1.2.1` (`versionCode = 4`)
- **Tanggal Rilis:** `2026-12-08`
- **Download Langsung APK:** [Screen-Translator-Pro-v1.2.1.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.2.1.apk)
- **Manifest Auto-Update:** [update.json](update.json)

## Perubahan Terbaru
- Perbaikan koneksi Auto-Update: kini memakai repo rilis publik Screen-Translator-Pro-Releases dengan fallback mirror
- Perbaikan bug overlay tiba-tiba hilang saat menekan translate di luar aplikasi (perbaikan VSYNC Choreographer background & restore layout)
- Kecepatan translate dioptimalkan 2x-3x lebih cepat tanpa mengurangi akurasi bubble & terjemahan
- Kompresi gambar langsung JPEG 86% (1280px) dengan BubbleRefiner lokal tetap resolusi penuh
- Mode thinking internal AI (Gemini/Qwen/GLM) dimatikan otomatis + fallback aman
- Pre-warm cache model di latar belakang + Fast-First discovery & fast-fail saat error

> Install/Update langsung menimpa versi sebelumnya tanpa perlu menghapus aplikasi — seluruh data, pengaturan, riwayat, dan API key Anda tetap aman.
