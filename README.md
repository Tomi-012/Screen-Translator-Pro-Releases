# Screen Translator Pro â€” Official Android Releases

Distribusi rilis resmi & auto-update **Screen Translator Pro Mobile** (Â© 2026 Create By MasTomi).

- **Versi Terbaru:** `v1.1.8` (`versionCode = 22`)
- **Tanggal Rilis:** `2026-12-13`
- **Download Langsung APK:** [Screen-Translator-Pro-v1.1.8.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.8.apk)
- **Manifest Auto-Update:** [update.json](update.json)

## Perubahan Terbaru
- Presisi Penempatan Bubble Lintas Provider: deteksi otomatis koordinat piksel vs normalisasi 0..1000 (auto-coord-fix) sehingga model VLM seperti 9Router/GPT-5 tidak lagi menumpuk bubble di sisi kiri pada layar HP 9:20
- Component-Isolated BFS Anti-Bocor: setiap benih BFS diuji terpisah sehingga kotak VLM yang sedikit melewati border hitam tidak pernah bocor keluar ke gambar atau gagal menempel pada kotak narasi/oval tinggi
- Akurasi Bentuk & Anti-Potong Kata Pendek: kotak narasi persegi & bubble tepi panel tidak lagi salah menjadi oval; kata pendek ('HUH?', 'Mengapa...', 'Makanan') selalu utuh tanpa terpotong tengah huruf; serta status bar & navigasi HP otomatis diabaikan

> Install/Update langsung menimpa versi sebelumnya tanpa perlu menghapus aplikasi â€” seluruh data, pengaturan, riwayat, dan API key Anda tetap aman.
