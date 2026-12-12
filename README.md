# Screen Translator Pro â€” Official Android Releases

Distribusi rilis resmi & auto-update **Screen Translator Pro Mobile** (Â© 2026 Create By MasTomi).

- **Versi Terbaru:** `v1.1.11` (`versionCode = 17`)
- **Tanggal Rilis:** `2026-12-13`
- **Download Langsung APK:** [Screen-Translator-Pro-v1.1.11.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.11.apk)
- **Manifest Auto-Update:** [update.json](update.json)

## Perubahan Terbaru
- Kalibrasi akurasi Kanji/CJK terverifikasi uji live (Turbo Vision Pipeline): mempertahankan anchor OCR 'original' di dalam skema ringkas agar terjemahan 10/10 akurat pada semua model (termasuk model ringan 4B & Nemotron) sekaligus tetap secepat 1.4â€“2.4 detik untuk bubble pertama lewat Streaming SSE
- Streaming SSE Real-Time: bubble terjemahan muncul bertahap satu per satu (1 â†’ 2 â†’ 3 â†’ dst.) segera setelah AI selesai memproses tiap bubble dengan audit 0 overlap, 0 clip, 0 out-of-bounds
- 1-Pass Fast Image Encoder (1088px JPEG Q=80) + Gemini Native JSON + Smart Adaptive Timeout (14d/25d) & Hedged Request pada mode Auto (hemat kuota & hemat Magicubes)

> Install/Update langsung menimpa versi sebelumnya tanpa perlu menghapus aplikasi â€” seluruh data, pengaturan, riwayat, dan API key Anda tetap aman.
