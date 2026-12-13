<p align="center">
  <img src="assets/hero-showcase.png" width="100%" alt="Screen Translator Pro v1.1.9 Light Theme Showcase" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Versi-v1.1.9-EA580C?style=for-the-badge&logo=android&logoColor=white" alt="Versi v1.1.9" />
  <img src="https://img.shields.io/badge/Android-8.0%2B-16A34A?style=for-the-badge" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Ukuran-71.43%20MB-D97706?style=for-the-badge" alt="Ukuran 71.43 MB" />
  <img src="https://img.shields.io/badge/BYOK-0%20API%20Key%20Tertanam-1F2937?style=for-the-badge" alt="BYOK 0 API Key Tertanam" />
  <img src="https://img.shields.io/badge/Update-Otomatis%20In--App-2563EB?style=for-the-badge" alt="Auto-Update In-App" />
</p>

<h2 align="center">Download Rilis Resmi Android</h2>

<p align="center">
  <a href="https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.9.apk">
    <img src="https://img.shields.io/badge/Download%20Signed%20APK-v1.1.9%20%2871.43%20MB%29-EA580C?style=for-the-badge&logo=android&logoColor=white" alt="Download Screen Translator Pro v1.1.9" />
  </a>
</p>

<p align="center">
  <sub>Install atau update langsung menimpa versi lama tanpa hapus aplikasi. Data, pengaturan, riwayat, dan API key Anda tetap aman.</sub>
</p>

| Informasi Rilis | Detail |
| :--- | :--- |
| **Nama Aplikasi** | **Screen Translator Pro** (`com.mastomi.mangatranslator`) |
| **Versi Terbaru** | `v1.1.9` (`versionCode = 23`) |
| **Tanggal Rilis** | `2026-12-13` |
| **File APK Resmi** | [Screen-Translator-Pro-v1.1.9.apk](https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.9.apk) (`71.43 MB`) |
| **Arsitektur & OS** | `arm64-v8a` &amp; `x86_64` · Android 8.0 (API 26) ke atas |
| **Manifest Auto-Update** | [update.json](update.json) |
| **SHA-256 APK** | `3C275492E590985D8232C4BAA2C4C2E55677DFCF336DE7FC1B001CDC96C01951` |

---

## Tampilan Aplikasi (Tema Terang)

Tampilan antarmuka bersih bernuansa putih hangat (*Light Mode*) dengan dukungan penuh pergantian tema **Sistem / Terang / Gelap** langsung dari tab **Tampilan**.

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/ui-home.png" width="210" alt="Home Screen Light Theme" /><br/>
      <strong>Beranda (Home)</strong><br/>
      <sub>Tombol Power Floating Bubble, pilihan bahasa &amp; arah baca komik</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/ui-ai-engine.png" width="210" alt="AI Engine Screen Light Theme" /><br/>
      <strong>Mesin AI (AI Engine)</strong><br/>
      <sub>Smart Auto, BYOK 12+ Provider, deteksi model otomatis &lt;25d</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/ui-style.png" width="210" alt="Tampilan Screen Light Theme" /><br/>
      <strong>Tampilan Kompak</strong><br/>
      <sub>Segmented tema 1 baris, slider ramping &amp; perilaku overlay</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/ui-history.png" width="210" alt="Riwayat Screen Light Theme" /><br/>
      <strong>Riwayat Terjemahan</strong><br/>
      <sub>Kartu rapi per sesi, info model &amp; salin cepat 1 ketuk</sub>
    </td>
  </tr>
</table>

---

## Perubahan Terbaru (`v1.1.9`)

- Home Lebih Ringkas: menghapus kartu 'Panduan Gestur Floating Bubble' yang tidak diperlukan agar halaman beranda lebih bersih
- Perbaikan Total UI Riwayat Terjemahan: memperbaiki bug tanggal/waktu yang terpotong vertikal saat nama model panjang, memisahkan provider/model secara rapi, menambah indentasi daftar terjemahan, serta tombol Bersihkan & Salin yang proporsional
- Desain Ulang Halaman Tampilan Lebih Kompak: mengganti kartu tema & slider besar menjadi segmented toggle 1 baris, slider ramping, dan switch kompak tanpa teks penjelasan berlebihan sehingga seluruh pengaturan muat rapi dalam satu layar

---

## Fitur Unggulan

| Fitur | Ringkasan |
| :--- | :--- |
| **Floating Bubble Real-Time** | Terjemahkan manga, manhwa, manhua, dan webtoon langsung di atas aplikasi baca apa pun (Mihon, Webtoon, Browser) hanya dengan 1 ketukan. |
| **Precision Bubble Engine** | Deteksi bentuk balon dialog oval/kotak narasi akurat, anti-bocor border panel, 0-overlap antar bubble, dan ukuran teks proporsional lintas bahasa. |
| **Hold-to-Peek &amp; Stop Instan** | Tahan bubble untuk mengintip teks asli sementara, lepas untuk kembali. Saat proses berjalan, ketuk tombol merah untuk membatalkan seketika. |
| **Hybrid BYOK AI + Offline ML Kit** | Gunakan API key milik sendiri (terenkripsi AES-256 di perangkat) dengan *auto-discovery* model Vision tercepat (&lt;25d) plus fallback otomatis **ML Kit Offline** tanpa internet. |
| **Aman &amp; Tanpa Izin Accessibility** | Menggunakan `MediaProjection` persisten tanpa `BIND_ACCESSIBILITY_SERVICE`, bebas dari izin sensitif yang tidak diperlukan. |
| **Update Otomatis In-App** | Cek pembaruan langsung dari dalam aplikasi via [`update.json`](update.json) tanpa perlu mengunduh manual berulang kali. |

---

## Provider AI yang Didukung

> **Privasi BYOK (Bring Your Own Key):** Aplikasi ini tidak menanamkan API key default apa pun. Seluruh API key yang Anda masukkan disimpan terenkripsi lokal (AES-256) di perangkat dan tetap utuh saat aplikasi diperbarui.

| Kategori | Provider |
| :--- | :--- |
| **Cloud Vision AI** | `Google Gemini` · `9Router` · `OpenRouter` · `NVIDIA NIM` · `Alibaba Cloud (Qwen)` · `Groq` · `SambaNova` · `ModelScope` · `GLM (Global / Coding / China)` · `HuggingFace Router` |
| **Custom Server** | Endpoint `OpenAI-Compatible` mandiri (Ollama, vLLM, LiteLLM, LM Studio, dll.) |
| **Mode Offline** | **Google ML Kit On-Device** (OCR Latin, Jepang, Korea, Mandarin + terjemahan lokal tanpa kuota internet) |

---

## Panduan Install &amp; Persiapan Izin

<table>
  <tr>
    <td width="34%" align="center" valign="top">
      <img src="assets/ui-permission-dialog.png" width="225" alt="Checklist Izin Aplikasi Light Theme" /><br/>
      <sub><strong>Checklist Izin Terpadu</strong></sub>
    </td>
    <td width="66%" valign="top">
      <h4>1. Install Pertama Kali</h4>
      <ol>
        <li>Unduh <a href="https://github.com/Tomi-012/Screen-Translator-Pro-Releases/raw/main/Screen-Translator-Pro-v1.1.9.apk"><strong>Screen-Translator-Pro-v1.1.9.apk</strong></a> lalu buka file APK di HP Android Anda.</li>
        <li>Aktifkan izin <em>Install dari sumber tidak dikenal</em> bila diminta sistem.</li>
        <li>Buka aplikasi, masuk ke tab <strong>AI Engine</strong> untuk mengisi API key (atau langsung pakai mode <strong>Offline ML Kit</strong>).</li>
        <li>Ketuk <strong>Checklist Izin</strong> di Beranda, aktifkan izin <strong>Tampil di Atas Aplikasi Lain</strong> &amp; <strong>Notifikasi</strong>, lalu tekan <strong>HIDUPKAN</strong>.</li>
      </ol>
      <h4>2. Update dari Versi Sebelumnya</h4>
      <ul>
        <li>Cukup ketuk ikon <strong>Update</strong> di pojok kanan atas layar Beranda aplikasi Anda, lalu konfirmasi pemasangan.</li>
        <li>Tidak perlu mencopot versi lama; seluruh pengaturan, riwayat, dan API key tetap tersimpan.</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><strong>Verifikasi Integritas APK &amp; Catatan Google Play Protect</strong></summary>

<br/>

- **SHA-256 APK (`Screen-Translator-Pro-v1.1.9.apk`):**
  ```text
  3C275492E590985D8232C4BAA2C4C2E55677DFCF336DE7FC1B001CDC96C01951
  ```
- **Sertifikat Penandatanganan Resmi (APK Signature Scheme v2 &amp; v3):**
  ```text
  CN=MasTomi, OU=ScreenTranslatorPro, O=MasTomi, L=Jakarta, ST=Jakarta, C=ID
  SHA-256: BA:14:97:2B:00:2B:C7:44:9F:34:5F:81:97:65:4D:FB:CB:89:92:0E:DE:06:98:17:F2:B0:34:6C:35:71:01:F7
  ```
- **Catatan Play Protect:** Karena APK ini didistribusikan langsung via GitHub (di luar Play Store), Android terkadang menampilkan peringatan standar *"Aplikasi tidak dikenal"*. Pastikan checksum SHA-256 di atas cocok, lalu pilih **Tetap instal** (*Install anyway*).

</details>

---

<p align="center">
  <img src="assets/logo.png" width="44" alt="Screen Translator Pro" /><br/>
  <strong>Screen Translator Pro Mobile</strong> · © 2026 Create By MasTomi<br/>
  <sub>Kotlin · Jetpack Compose · Material 3</sub>
</p>
