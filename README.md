# Screen Translator Pro â€” Official Android Releases

Distribusi rilis resmi & auto-update **Screen Translator Pro Mobile** (Â© 2026 Create By MasTomi).

- **Versi Terbaru:** `v1.1.2` (`versionCode = 8`)
- **Tanggal Rilis:** `2026-12-08`
- **Download Langsung APK:** [Screen-Translator-Pro-v1.1.2.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.2.apk)
- **Manifest Auto-Update:** [update.json](update.json)

## Perubahan Terbaru
- Cakupan penuh anti-thinking untuk SEMUA 12 provider + Custom OpenAI: GLM (thinking.type=disabled), Gemini 3+ (thinkingLevel=minimal -> low), Gemini 2.5 Pro (thinkingBudget=128), Groq & HuggingFace (reasoning_effort=none -> low), SambaNova & NVIDIA Kimi (chat_template_kwargs), OpenRouter (none -> minimal), 9Router, Alibaba, ModelScope
- Tangga fallback HTTP 400 otomatis 2-tahap sehingga model dengan forced-thinking / enum khusus tetap langsung jalan cepat tanpa gagal
- Penalti prioritas varian thinking-only (-20) & dukungan deteksi Vision Qwen/Gemma/Kimi di Groq/SambaNova + kalibrasi cache v7

> Install/Update langsung menimpa versi sebelumnya tanpa perlu menghapus aplikasi â€” seluruh data, pengaturan, riwayat, dan API key Anda tetap aman.
