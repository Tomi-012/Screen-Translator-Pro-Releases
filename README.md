# Screen Translator Pro â€” Official Android Releases

Distribusi rilis resmi & auto-update **Screen Translator Pro Mobile** (Â© 2026 Create By MasTomi).

- **Versi Terbaru:** `v1.1.4` (`versionCode = 10`)
- **Tanggal Rilis:** `2026-12-08`
- **Download Langsung APK:** [Screen-Translator-Pro-v1.1.4.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.4.apk)
- **Manifest Auto-Update:** [update.json](update.json)

## Perubahan Terbaru
- Perbaikan tuntas ModelScope (Global .ai & China .cn): tidak lagi salah mengira API key ditolak akibat error 401 upstream model pihak ketiga (invalid_model / msgCode A0211)
- Saring namespace terbatas Qwen-Ambassador/* & prioritaskan model publik cepat Qwen/Qwen3.5/3.8/4 (~3.8-4.4 detik) langsung di Gelombang 1
- Dukungan penuh pembacaan respons choices[0].delta.content pada VisionHttpClient agar semua model ModelScope bebas error respons kosong (HTTP 502) + kalibrasi cache v8

> Install/Update langsung menimpa versi sebelumnya tanpa perlu menghapus aplikasi â€” seluruh data, pengaturan, riwayat, dan API key Anda tetap aman.
