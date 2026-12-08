# Screen Translator Pro â€” Official Android Releases

Distribusi rilis resmi & auto-update **Screen Translator Pro Mobile** (Â© 2026 Create By MasTomi).

- **Versi Terbaru:** `v1.1.1` (`versionCode = 7`)
- **Tanggal Rilis:** `2026-12-08`
- **Download Langsung APK:** [Screen-Translator-Pro-v1.1.1.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.1.apk)
- **Manifest Auto-Update:** [update.json](update.json)

## Perubahan Terbaru
- Kecepatan translate 2.5x-5x lebih cepat (~4-6 detik per halaman manga): mematikan token reasoning tersembunyi sesuai protokol tiap provider (9Router reasoning_effort=none, NVIDIA chat_template_kwargs, OpenRouter reasoning.exclude, Gemini thinkingBudget=0)
- Prewarm & deteksi model jauh lebih cepat (~5 detik dari sebelumnya >2 menit): paralel 6-jalur, early-stop saat 2 model cepat (<6d) lolos, deduplikasi request in-flight, dan batas probe ketat 14 detik
- Perbaikan filter Vision GLM (mencegah model text-only glm-5-turbo ikut diprobe) & kalibrasi ulang cache kecepatan otomatis (v6)

> Install/Update langsung menimpa versi sebelumnya tanpa perlu menghapus aplikasi â€” seluruh data, pengaturan, riwayat, dan API key Anda tetap aman.
