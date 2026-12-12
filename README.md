# Screen Translator Pro â€” Official Android Releases

Distribusi rilis resmi & auto-update **Screen Translator Pro Mobile** (Â© 2026 Create By MasTomi).

- **Versi Terbaru:** `v1.1.10` (`versionCode = 16`)
- **Tanggal Rilis:** `2026-12-13`
- **Download Langsung APK:** [Screen-Translator-Pro-v1.1.10.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.10.apk)
- **Manifest Auto-Update:** [update.json](update.json)

## Perubahan Terbaru
- Turbo Vision Pipeline (~37%â€“54% lebih cepat selesai & bubble #1 muncul 3.5Ã—â€“5Ã— lebih cepat tanpa turun akurasi): skema output ringkas {"box_2d","translation"} tanpa cetak ulang teks asli + prompt padat + Gemini Native JSON mode
- Streaming SSE Real-Time: bubble terjemahan kini muncul bertahap satu per satu segera setelah AI menyelesaikan tiap bubble (~0.8â€“1.2 detik pertama) tanpa menunggu seluruh halaman selesai
- 1-Pass Fast Image Encoder (1088px JPEG Q=80): menghilangkan alokasi bolak-balik Bitmap/IntArray di HP sembari menjaga BubbleRefinerCore tetap memakai piksel resolusi penuh asli
- Smart Adaptive Timeout (14d/22d) & Hedged Request pada mode Auto: model tercepat hasil auto-detect selalu dijalankan duluan (0 request tambahan jika lancar); cadangan provider lain hanya ditembak bila macet >4.5d tanpa output (hemat Magicubes, tidak pernah hedge ke ModelScope)

> Install/Update langsung menimpa versi sebelumnya tanpa perlu menghapus aplikasi â€” seluruh data, pengaturan, riwayat, dan API key Anda tetap aman.
