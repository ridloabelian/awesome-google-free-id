<a id="top"></a>
<div align="center">

<img src="https://www.gstatic.com/devrel-devsite/prod/v0e0f589edd85502a40d78d7d0825db8ea5ef3b99ab4070381ee86977c9168730/cloud/images/cloud-logo.svg" alt="Google Logo" width="280" />

<h1 align="center">Kitab Google ✨ 🇮🇩<br><sub>(Stack Nol Rupiah)</sub></h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=4285F4&center=true&vCenter=true&width=600&lines=Bangun+SaaS+Modal+Rp+0;Apps+Script+%3D+Backend+Gratis;Sheets+%3D+Database+Gratis;Automasi+Bisnis+Tanpa+Server" alt="Typing SVG" />
</p>

Kumpulan alat, *template*, panduan, dan proyek *open-source* terbaik yang berjalan di atas ekosistem gratis Google — **Apps Script, Google Sheets, Blogger, Firebase, Google AI Studio, Gemini API, dan Google Cloud Free Tier**.
Dibangun untuk membantu solopreneur, operator bisnis, dan *indie hacker* Indonesia membangun automasi, CRM, dan produk SaaS mikro dengan biaya server Rp 0.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Stars](https://img.shields.io/github/stars/ridloabelian/awesome-google-free-id?style=flat&color=4285F4)](https://github.com/ridloabelian/awesome-google-free-id/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/ridloabelian/awesome-google-free-id?style=flat&color=4285F4)](https://github.com/ridloabelian/awesome-google-free-id/commits/main)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat)](LICENSE)

</div>

> **Audit layanan:** Terakhir diverifikasi **2026-12-05**. Kuota dan kebijakan dapat berubah; cek [kuota Apps Script](https://developers.google.com/apps-script/guides/services/quotas), [Firebase Pricing](https://firebase.google.com/pricing), [Google Cloud Free Tier](https://cloud.google.com/free/docs/free-cloud-features), dan [Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing) sebelum implementasi.
>
> **Disclaimer:** Proyek komunitas independen. Tidak berafiliasi dengan atau didukung oleh Google LLC. Google, Firebase, Gemini, dan logonya merupakan merek dagang pemiliknya.

> 🗺️ **Bagian dari seri [Stack Nol Rupiah](https://github.com/ridloabelian/awesome-rp0-id)** — peta lengkap bootstrap gratisan Rp 0 untuk indie hacker Indonesia.

> 🔗 **Seri saudara:** [**Kitab Cloudflare**](https://github.com/ridloabelian/awesome-cloudflare-id) (edge/web) · [**Kitab Supabase**](https://github.com/ridloabelian/awesome-supabase-id) (database/auth) · [**Kitab Telegram**](https://github.com/ridloabelian/awesome-telegram-infra-id) (komunikasi/notifikasi) · [**Kitab Oracle Cloud**](https://github.com/ridloabelian/awesome-oracle-free-id) (compute/self-hosting). **Google melengkapi seri sebagai lapisan automasi bisnis, produktivitas, publishing, dan AI.**

Ekosistem Google punya rahasia yang jarang dimanfaatkan maksimal: **Apps Script**. Ini adalah *runtime* JavaScript gratis milik Google yang bisa jadi *backend*, *cron scheduler*, API, dan *middleware* — semuanya tanpa server, tanpa kartu kredit. Digabung dengan Sheets (database), Firebase (auth & realtime), dan Gemini (AI), Anda bisa membangun sistem bisnis lengkap dengan modal Rp 0.

**Kriteria Kurasi:**
- Berjalan di *free tier* ekosistem Google (Apps Script / Firebase Spark / GCP Free).
- Membantu automasi bisnis, SaaS, atau produktivitas.
- *Open-source* dan (idealnya) masih aktif di-*maintain*.
- Cocok untuk konteks solopreneur & UMKM Indonesia.

**Status kurasi:** `Official` = dikelola vendor/organisasi resmi · `Community` = proyek komunitas · `Experimental` = contoh/POC, audit sebelum produksi · `Archived` = read-only/tidak aktif. Lihat [audit katalog lengkap](CATALOG_AUDIT.md) (status, stars, last push, dan sumber README upstream; diverifikasi 2026-12-05).

---

## 💰 Batas Gratis (Free Tier) Google

Kenali dulu batas gratisnya sebelum membangun. Angka di bawah adalah acuan umum akun gratis — selalu cek [kuota Apps Script](https://developers.google.com/apps-script/guides/services/quotas), [Firebase Pricing](https://firebase.google.com/pricing), [Google Cloud Free Tier](https://cloud.google.com/free/docs/free-cloud-features), dan [Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing) karena kebijakan bisa berubah.

| Layanan | Batas Gratis | Catatan |
|---------|--------------|---------|
| **Apps Script** | 20.000 URL Fetch/hari, 90 mnt total trigger/hari, maks 6 mnt/eksekusi | Backend, cron (*trigger*), & API gratis tanpa kartu (akun Gmail gratis). |
| **Google Sheets** | 10 juta sel/spreadsheet | Database gratis untuk data kecil-menengah. |
| **Blogger** | Hosting blog pada `blogspot.com` tanpa biaya | Custom domain tersedia, tetapi domain dibeli terpisah. Patuhi Content Policy dan Terms. |
| **Gmail (via Apps Script)** | 100 email/hari (akun gratis), 1.500/hari (Workspace) | Untuk notifikasi & email blast ringan. |
| **Firebase Firestore** | 1 GB storage, 50rb baca & 20rb tulis/hari | NoSQL realtime database (paket Spark). |
| **Firebase Hosting** | 10 GB storage, 360 MB/hari transfer | Hosting web statis + SSL gratis. |
| **Firebase Auth** | Kuota gratis tergantung metode login; cek pricing resmi | Sistem login siap pakai. |
| **BigQuery Sandbox** | 1 TiB query/bln, 10 GiB storage (tabel kedaluwarsa 60 hari) | Analitik SQL gratis tanpa kartu kredit; cek [BigQuery Sandbox](https://cloud.google.com/bigquery/docs/sandbox). |
| **Cloud Run (Always Free)** | 2 juta req/bln, 180rb vCPU-detik, 360rb GiB-detik | Container serverless *scale-to-zero*; butuh akun billing GCP (pasang *budget alert*). |
| **Google AI Studio** | Workspace browser tersedia tanpa setup GCP | Eksperimen prompt/multimodal, prompt gallery, dan pembuatan API key. Model serta fitur dapat berbeda menurut akun/region. |
| **Gemini API** | Free tier berbeda menurut model, project, akun, dan region | Akses programatik; cek [pricing](https://ai.google.dev/gemini-api/docs/pricing) dan [rate limits resmi](https://ai.google.dev/gemini-api/docs/rate-limits). |
| **Google Drive** | 15 GB (dibagi dgn Gmail & Photos) | Storage + CDN gambar/file sederhana. |
| **Looker Studio** | Gratis penuh | Dashboard & visualisasi data. |
| **Google Colab** | GPU/TPU gratis (sesi terbatas) | Compute untuk eksperimen ML. |

> ⚠️ **Penting:**
> - **Firebase** punya 2 paket — **Spark (gratis)** dan **Blaze (bayar per pemakaian)**. Fitur seperti **Cloud Functions** dan **Cloud Storage buckets** pada proyek baru memerlukan paket Blaze (tetap ada kuota gratis di dalamnya). Kuota Apps Script berbeda antara akun **Gmail gratis** vs **Google Workspace**.
> - **GCP Free Tier:** **BigQuery Sandbox** gratis tanpa kartu kredit, sedangkan layanan **Always Free** GCP (seperti Cloud Run dan Compute Engine) memerlukan akun billing — selalu pasang *budget alert* dan cek [Google Cloud Free Features](https://cloud.google.com/free/docs/free-cloud-features).

---

## Daftar Isi
- [💰 Batas Gratis (Free Tier) Google](#-batas-gratis-free-tier-google)
- [🛠️ Tooling & CLI (clasp & Workspace)](#️-tooling--cli-clasp--workspace)
- [🗄️ Sheets sebagai Database & API](#️-sheets-sebagai-database--api)
- [🚀 Web App & CRUD (Apps Script)](#-web-app--crud-apps-script)
- [✍️ Publishing & Blog (Blogger)](#️-publishing--blog-blogger)
- [🤖 Bot & Chat (Telegram/WA)](#-bot--chat-telegramwa)
- [🧠 AI, Gemini & AI Studio](#-ai-gemini--ai-studio)
- [🔥 Firebase (SaaS Starter)](#-firebase-saas-starter)
- [☁️ Google Cloud Free Tier (Always Free & Sandbox)](#️-google-cloud-free-tier-always-free--sandbox)
- [🖼️ Drive sebagai CDN & Storage](#️-drive-sebagai-cdn--storage)
- [📊 Data & Notebook (Colab)](#-data--notebook-colab)
- [📚 Referensi & Library](#-referensi--library)
- [📄 Template Siap Pakai](#-template-siap-pakai)

---

## 🛠️ Tooling & CLI (clasp & Workspace)
Kembangkan Apps Script dan kelola ekosistem Workspace layaknya proyek modern: pakai TypeScript, Git, CLI, dan editor lokal Anda.

| Nama | Deskripsi |
|------|-----------|
| [google/clasp](https://github.com/google/clasp) ![](https://img.shields.io/github/stars/google/clasp?style=flat&label=%E2%98%85&color=4285F4) `Official` | CLI resmi Google untuk mengembangkan Apps Script dari lokal (VS Code). Mendukung *push/pull*, versioning, dan deploy. Wajib punya. |
| [howdy39/gas-clasp-starter](https://github.com/howdy39/gas-clasp-starter) ![](https://img.shields.io/github/stars/howdy39/gas-clasp-starter?style=flat&label=%E2%98%85&color=4285F4) `Community` | *Starter template* Apps Script dengan clasp yang siap pakai untuk memulai proyek dengan struktur rapi. |
| [iansan5653/gas-ts-template](https://github.com/iansan5653/gas-ts-template) ![](https://img.shields.io/github/stars/iansan5653/gas-ts-template?style=flat&label=%E2%98%85&color=4285F4) `Community` | Template untuk menulis Apps Script menggunakan TypeScript, lengkap dengan *type definitions*. |
| [googleworkspace/apps-script-samples](https://github.com/googleworkspace/apps-script-samples) ![](https://img.shields.io/github/stars/googleworkspace/apps-script-samples?style=flat&label=%E2%98%85&color=4285F4) `Official` | Koleksi contoh kode resmi Apps Script untuk Sheets, Docs, Gmail, Drive, Forms, dan Calendar. |
| [googleworkspace/cli](https://github.com/googleworkspace/cli) ![](https://img.shields.io/github/stars/googleworkspace/cli?style=flat&label=%E2%98%85&color=4285F4) `Community` | CLI komunitas (`gws`) untuk seluruh Google Workspace API dengan output JSON terstruktur dan *skill* AI agent (proyek komunitas pra-v1; bukan produk resmi berdukungan penuh Google). |

## 🗄️ Sheets sebagai Database & API
Gunakan Google Sheets sebagai penyimpanan data prototipe atau form ringan dengan akses terautentikasi. **Bukan database produksi**: validasi input, batasi akses, dan migrasikan saat kebutuhan transaksi/skalabilitas meningkat.

| Nama | Deskripsi |
|------|-----------|
| [SteinHQ/Stein](https://github.com/SteinHQ/Stein) ![](https://img.shields.io/github/stars/SteinHQ/Stein?style=flat&label=%E2%98%85&color=4285F4) `Community` | Ubah Google Sheets menjadi REST API instan tanpa perlu *coding*. Cocok untuk *prototype*, *no-setup database*, dan aplikasi kecil. |
| [sanket-vekariya/GoogleAppsScriptWithFlutter](https://github.com/sanket-vekariya/GoogleAppsScriptWithFlutter) ![](https://img.shields.io/github/stars/sanket-vekariya/GoogleAppsScriptWithFlutter?style=flat&label=%E2%98%85&color=4285F4) `Community` | Operasi CRUD dasar menggunakan Apps Script (Google Sheet) sebagai backend untuk aplikasi Flutter. |
| [jamiewilson/form-to-google-sheets](https://github.com/jamiewilson/form-to-google-sheets) ![](https://img.shields.io/github/stars/jamiewilson/form-to-google-sheets?style=flat&label=%E2%98%85&color=4285F4) `Community` | Simpan kiriman formulir HTML statis langsung ke Google Sheets lewat Apps Script tanpa backend berbayar. |
| [levinunnink/html-form-to-google-sheet](https://github.com/levinunnink/html-form-to-google-sheet) ![](https://img.shields.io/github/stars/levinunnink/html-form-to-google-sheet?style=flat&label=%E2%98%85&color=4285F4) `Community` | Skrip ringan untuk menghubungkan form HTML ke Google Sheets (diperbarui untuk Apps Script Editor modern). |
| [dwyl/learn-to-send-email-via-google-script-html-no-server](https://github.com/dwyl/learn-to-send-email-via-google-script-html-no-server) ![](https://img.shields.io/github/stars/dwyl/learn-to-send-email-via-google-script-html-no-server?style=flat&label=%E2%98%85&color=4285F4) `Community` | Form kontak HTML tanpa server yang menyimpan data ke Google Sheets sekaligus mengirim notifikasi email via Apps Script. |

## 🚀 Web App & CRUD (Apps Script)
Bangun aplikasi web lengkap (frontend + backend) atau Workspace Add-ons yang di-*hosting* gratis oleh Google.

| Nama | Deskripsi |
|------|-----------|
| [danielemiller/fullstack-gas-sheets-react-template](https://github.com/danielemiller/fullstack-gas-sheets-react-template) ![](https://img.shields.io/github/stars/danielemiller/fullstack-gas-sheets-react-template?style=flat&label=%E2%98%85&color=4285F4) `Experimental` | Template *fullstack* untuk aplikasi web: React sebagai *front-end* dan Apps Script + Sheets sebagai *backend*. |
| [enuchi/React-Google-Apps-Script](https://github.com/enuchi/React-Google-Apps-Script) ![](https://img.shields.io/github/stars/enuchi/React-Google-Apps-Script?style=flat&label=%E2%98%85&color=4285F4) `Community` | Boilerplate modern untuk membangun aplikasi React di dalam Google Sheets, Docs, Forms, dan Web App Apps Script. |
| [googleworkspace/add-ons-samples](https://github.com/googleworkspace/add-ons-samples) ![](https://img.shields.io/github/stars/googleworkspace/add-ons-samples?style=flat&label=%E2%98%85&color=4285F4) `Official` | Sampel resmi untuk membangun Google Workspace Add-ons (Sheets, Docs, Gmail, Calendar). |

## ✍️ Publishing & Blog (Blogger)
Blogger cocok untuk blog, dokumentasi publik ringan, microsite konten, dan validasi niche tanpa mengelola server. Gunakan subdomain `blogspot.com` tanpa biaya atau hubungkan domain sendiri. Blogger bukan backend SaaS, database transaksi, maupun pengganti CMS kompleks.

| Nama | Deskripsi |
|------|-----------|
| [Blogger](https://www.blogger.com/about/) `Official` | Platform publishing Google dengan posts, pages, comments, themes, statistik dasar, integrasi monetisasi, dan dukungan custom domain. |
| [Blogger API v3](https://developers.google.com/blogger/docs/3.0/getting_started) `Official` | JSON API resmi untuk membaca atau mengelola blog, post, page, comment, dan user. Data privat dan operasi tulis memerlukan OAuth. |
| [Blogger Help](https://support.google.com/blogger/) `Official` | Panduan resmi pembuatan blog, akses pembaca, desain, custom domain, komentar, dan kebijakan konten. |

> ⚠️ **Batas penggunaan:** Jangan bergantung pada Blogger untuk aplikasi transaksional atau data sensitif. Ekspor konten secara berkala, gunakan akun terpisah untuk eksperimen, dan patuhi [Blogger Content Policy](https://www.blogger.com/content-policy).

## 🤖 Bot & Chat (Telegram/WA)
Jalankan bot Telegram/WhatsApp 24 jam gratis, ditenagai Apps Script sebagai *webhook* — tanpa VPS.

| Nama | Deskripsi |
|------|-----------|
| [telegrambotindonesia/GAS-Lib-v3](https://github.com/telegrambotindonesia/GAS-Lib-v3) ![](https://img.shields.io/github/stars/telegrambotindonesia/GAS-Lib-v3?style=flat&label=%E2%98%85&color=4285F4) `Community` | Library Apps Script untuk Telegram Bot API buatan komunitas Indonesia. Memudahkan bikin bot Telegram gratis di Apps Script. |
| [xiaomaoJT/TgBot](https://github.com/xiaomaoJT/TgBot) ![](https://img.shields.io/github/stars/xiaomaoJT/TgBot?style=flat&label=%E2%98%85&color=4285F4) `Community` | Bot Telegram fitur lengkap (manajemen grup, filter kata, query data) yang seluruhnya berjalan di Google Apps Script. |
| [sudo-eugene/Connect-Telegram-Bot-to-Google-Sheets-ChatGPT-OpenAI](https://github.com/sudo-eugene/Connect-Telegram-Bot-to-Google-Sheets-ChatGPT-OpenAI) ![](https://img.shields.io/github/stars/sudo-eugene/Connect-Telegram-Bot-to-Google-Sheets-ChatGPT-OpenAI?style=flat&label=%E2%98%85&color=4285F4) `Community` | Hubungkan Bot Telegram ke Google Sheets & OpenAI via Apps Script. Cocok untuk CRM chat & logging otomatis. |
| [abdiu34567/telesun.js](https://github.com/abdiu34567/telesun.js) ![](https://img.shields.io/github/stars/abdiu34567/telesun.js?style=flat&label=%E2%98%85&color=4285F4) `Community` | Framework Telegram Bot API modern yang didesain khusus untuk berjalan di Apps Script. |
| [ocordova/gas-telegram-bot](https://github.com/ocordova/gas-telegram-bot) ![](https://img.shields.io/github/stars/ocordova/gas-telegram-bot?style=flat&label=%E2%98%85&color=4285F4) `Community` | Contoh sederhana Bot Telegram di Apps Script yang membalas dengan kutipan acak. Bagus untuk belajar. |

## 🧠 AI, Gemini & AI Studio
Manfaatkan **Google AI Studio** ([aistudio.google.com](https://aistudio.google.com)) untuk bereksperimen dengan model Gemini dari browser tanpa menyiapkan project GCP secara manual. AI Studio juga menyediakan pembuatan API key dan prompt gallery; ketersediaan model, fitur, dan free tier mengikuti akun serta region.

**Kenapa AI Studio jadi senjata Rp 0:**
- 🔑 **API key & free tier** — kuota berbeda menurut model, project, akun, dan region; cek pricing dan rate limit aktif.
- 🏗️ **Build mode** — bikin app AI dari prompt, langsung dapat kode React siap deploy.
- 🖼️ **Multimodal** — teks, gambar, audio, dokumen, hingga video dalam satu API.
- 🧩 **Ekspor ke Apps Script / Cloud Run** — hasil bisa langsung disambung ke stack Google lain.

| Nama | Deskripsi |
|------|-----------|
| [google-gemini/cookbook](https://github.com/google-gemini/cookbook) ![](https://img.shields.io/github/stars/google-gemini/cookbook?style=flat&label=%E2%98%85&color=4285F4) `Official` | **Wajib buka.** Kumpulan contoh & panduan resmi Gemini API dari Google. Ratusan notebook siap pakai (RAG, function calling, vision, dll). |
| [google-gemini/starter-applets](https://github.com/google-gemini/starter-applets) ![](https://img.shields.io/github/stars/google-gemini/starter-applets?style=flat&label=%E2%98%85&color=4285F4) `Archived` | Arsip *starter app* resmi dari **Google AI Studio** (read-only; cocok sebagai referensi contoh remix). |
| [google-gemini/live-api-web-console](https://github.com/google-gemini/live-api-web-console) ![](https://img.shields.io/github/stars/google-gemini/live-api-web-console?style=flat&label=%E2%98%85&color=4285F4) `Official` | *Starter app* React untuk **Live API** Gemini (suara realtime via websocket). Dasar membangun asisten suara AI gratis. |
| [google-gemini/example-chat-app](https://github.com/google-gemini/example-chat-app) ![](https://img.shields.io/github/stars/google-gemini/example-chat-app?style=flat&label=%E2%98%85&color=4285F4) `Official` | Contoh aplikasi chat resmi untuk memulai dengan Gemini API menggunakan Node.js dan Python. |
| [googleapis/js-genai](https://github.com/googleapis/js-genai) ![](https://img.shields.io/github/stars/googleapis/js-genai?style=flat&label=%E2%98%85&color=4285F4) `Official` | SDK TypeScript/JavaScript resmi untuk Gemini & Vertex AI. Fondasi untuk semua aplikasi AI berbasis JS. |
| [googleapis/python-genai](https://github.com/googleapis/python-genai) ![](https://img.shields.io/github/stars/googleapis/python-genai?style=flat&label=%E2%98%85&color=4285F4) `Official` | SDK Python resmi untuk Gemini API (Interactions API, multimodal, structured output, dan Vertex AI). |
| [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli) ![](https://img.shields.io/github/stars/google-gemini/gemini-api-cli?style=flat&label=%E2%98%85&color=4285F4) `Official` | CLI *stateless* resmi (`gemini-api`, masih eksperimental) untuk memanggil model Gemini, analisis file, generasi media, dan managed agents langsung dari terminal/skrip/CI. |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) ![](https://img.shields.io/github/stars/google-gemini/gemini-skills?style=flat&label=%E2%98%85&color=4285F4) `Official` | Kumpulan *agent skills* resmi Google untuk integrasi Gemini API, SDK, dan workflow model terbaru. |
| [genkit-ai/genkit](https://github.com/genkit-ai/genkit) ![](https://img.shields.io/github/stars/genkit-ai/genkit?style=flat&label=%E2%98%85&color=4285F4) `Official` | Framework open-source buatan Google/Firebase untuk membangun aplikasi AI & agentic (JS/TS, Go, Python) lengkap dengan dev UI lokal. |
| [google/adk-python](https://github.com/google/adk-python) ![](https://img.shields.io/github/stars/google/adk-python?style=flat&label=%E2%98%85&color=4285F4) `Official` | Agent Development Kit (ADK) Python resmi Google untuk membangun, mengevaluasi, dan men-deploy sistem multi-agent. |
| [google/adk-js](https://github.com/google/adk-js) ![](https://img.shields.io/github/stars/google/adk-js?style=flat&label=%E2%98%85&color=4285F4) `Official` | Agent Development Kit (ADK) TypeScript/JavaScript resmi Google untuk workflow AI agent di Node/web. |
| [google/langextract](https://github.com/google/langextract) ![](https://img.shields.io/github/stars/google/langextract?style=flat&label=%E2%98%85&color=4285F4) `Official` | Library Python resmi Google untuk ekstraksi data terstruktur dari teks/dokumen menggunakan Gemini/LLM. |
| [tanaikech/GeminiWithFiles](https://github.com/tanaikech/GeminiWithFiles) ![](https://img.shields.io/github/stars/tanaikech/GeminiWithFiles?style=flat&label=%E2%98%85&color=4285F4) `Community` | Library Apps Script untuk memproses file Google Drive dan dokumen langsung via Gemini API. |
| [nghianguyen98/gemini-finance-bot](https://github.com/nghianguyen98/gemini-finance-bot) ![](https://img.shields.io/github/stars/nghianguyen98/gemini-finance-bot?style=flat&label=%E2%98%85&color=4285F4) `Community` | Pelacak keuangan pribadi berbasis AI untuk Telegram, dibangun dengan Apps Script + Gemini API + Google Sheets. Contoh *stack* Google Rp 0 yang lengkap. |
| [fabriceb/GMailAIReplier](https://github.com/fabriceb/GMailAIReplier) ![](https://img.shields.io/github/stars/fabriceb/GMailAIReplier?style=flat&label=%E2%98%85&color=4285F4) `Community` | Sekretaris AI untuk Gmail — otomatis membuat draf balasan email Anda. Kompatibel dengan Apps Script. |

## 🔥 Firebase (SaaS Starter)
Kerangka SaaS, CLI, dan sampel resmi dengan Auth, database realtime, dan hosting dari Firebase (paket Spark gratis).

| Nama | Deskripsi |
|------|-----------|
| [firebase/firebase-tools](https://github.com/firebase/firebase-tools) ![](https://img.shields.io/github/stars/firebase/firebase-tools?style=flat&label=%E2%98%85&color=4285F4) `Official` | CLI resmi Firebase untuk deploy Hosting, aturan Firestore, dan menjalankan Emulator Suite lokal secara gratis. |
| [firebase/quickstart-js](https://github.com/firebase/quickstart-js) ![](https://img.shields.io/github/stars/firebase/quickstart-js?style=flat&label=%E2%98%85&color=4285F4) `Official` | Sampel kode resmi Firebase Web (Auth, Firestore, Realtime Database, Hosting, Messaging). |
| [firebase/firebaseui-web](https://github.com/firebase/firebaseui-web) ![](https://img.shields.io/github/stars/firebase/firebaseui-web?style=flat&label=%E2%98%85&color=4285F4) `Official` | Komponen UI login siap pakai untuk Firebase Auth (email, Google, OAuth). |
| [firebase/flutterfire](https://github.com/firebase/flutterfire) ![](https://img.shields.io/github/stars/firebase/flutterfire?style=flat&label=%E2%98%85&color=4285F4) `Official` | Koleksi plugin resmi Firebase untuk aplikasi Flutter (Android, iOS, Web). |
| [firebase-studio/templates](https://github.com/firebase-studio/templates) ![](https://img.shields.io/github/stars/firebase-studio/templates?style=flat&label=%E2%98%85&color=4285F4) `Official` | Pustaka *starter template* resmi dari tim Firebase Studio. |
| [milliorn/nextjs-firebase-starter](https://github.com/milliorn/nextjs-firebase-starter) ![](https://img.shields.io/github/stars/milliorn/nextjs-firebase-starter?style=flat&label=%E2%98%85&color=4285F4) `Community` | Template *production-ready* untuk aplikasi *full-stack* dengan Next.js dan Firebase. |
| [CreateThrive/react-firebase-admin](https://github.com/CreateThrive/react-firebase-admin) ![](https://img.shields.io/github/stars/CreateThrive/react-firebase-admin?style=flat&label=%E2%98%85&color=4285F4) `Community` | *Starter kit* React + Firebase + Bulma untuk membangun dasbor admin yang sangat lengkap. |
| [kefranabg/bento-starter](https://github.com/kefranabg/bento-starter) ![](https://img.shields.io/github/stars/kefranabg/bento-starter?style=flat&label=%E2%98%85&color=4285F4) `Community` | Solusi *full-stack* untuk membangun aplikasi PWA dengan cepat menggunakan Vue.js dan Firebase. |
| [iamraf/ChatApp](https://github.com/iamraf/ChatApp) ![](https://img.shields.io/github/stars/iamraf/ChatApp?style=flat&label=%E2%98%85&color=4285F4) `Archived` | Arsip aplikasi chat *open-source* berbasis Firebase (read-only; referensi belajar realtime database & auth). |

## ☁️ Google Cloud Free Tier (Always Free & Sandbox)
Bedakan dua jalur gratis GCP: **BigQuery Sandbox** berjalan gratis **tanpa kartu kredit**, sedangkan layanan **Always Free** (Cloud Run, Compute Engine `e2-micro`, Cloud Storage) memerlukan **akun billing aktif** (kartu verifikasi) — selalu pasang *budget alert* dan pantau [Google Cloud Free Features](https://cloud.google.com/free/docs/free-cloud-features).

| Nama | Deskripsi |
|------|-----------|
| [GoogleCloudPlatform/cloud-run-hello](https://github.com/GoogleCloudPlatform/cloud-run-hello) ![](https://img.shields.io/github/stars/GoogleCloudPlatform/cloud-run-hello?style=flat&label=%E2%98%85&color=4285F4) `Official` | Contoh container minimal untuk deploy cepat ke Cloud Run (*scale-to-zero*, kuota Always Free 2 juta request/bulan). |
| [GoogleCloudPlatform/cloud-run-samples](https://github.com/GoogleCloudPlatform/cloud-run-samples) ![](https://img.shields.io/github/stars/GoogleCloudPlatform/cloud-run-samples?style=flat&label=%E2%98%85&color=4285F4) `Official` | Kumpulan pola dan contoh aplikasi resmi Cloud Run (webhook, scheduled job, microservice). |
| [GoogleCloudPlatform/bigquery-utils](https://github.com/GoogleCloudPlatform/bigquery-utils) ![](https://img.shields.io/github/stars/GoogleCloudPlatform/bigquery-utils?style=flat&label=%E2%98%85&color=4285F4) `Official` | Skrip, UDF, view, dan utilitas resmi BigQuery (bisa dieksplorasi gratis di BigQuery Sandbox tanpa kartu). |
| [GoogleCloudPlatform/generative-ai](https://github.com/GoogleCloudPlatform/generative-ai) ![](https://img.shields.io/github/stars/GoogleCloudPlatform/generative-ai?style=flat&label=%E2%98%85&color=4285F4) `Official` | Koleksi notebook dan sampel kode resmi Generative AI di Google Cloud (Gemini, RAG, evaluasi). |

## 🖼️ Drive sebagai CDN & Storage
Manfaatkan 15 GB Google Drive sebagai penyimpanan dan publikasi file sederhana. **Google Drive bukan CDN produksi** dan dapat membatasi akses/traffic.

| Nama | Deskripsi |
|------|-----------|
| [tas33n/Google-drive-cdn-worker](https://github.com/tas33n/Google-drive-cdn-worker) ![](https://img.shields.io/github/stars/tas33n/Google-drive-cdn-worker?style=flat&label=%E2%98%85&color=4285F4) `Community` | Ubah Google Drive menjadi CDN cepat. Upload file via API, lalu sajikan sebagai URL publik. |
| [selcukusta/simple-image-server](https://github.com/selcukusta/simple-image-server) ![](https://img.shields.io/github/stars/selcukusta/simple-image-server?style=flat&label=%E2%98%85&color=4285F4) `Community` | Host server gambar Anda sendiri dengan pilihan penyimpanan MongoDB, Azure Blob, atau Google Drive. |

## 📊 Data & Notebook (Colab)
Compute gratis (GPU/TPU) dan koleksi notebook untuk eksperimen data & ML.

| Nama | Deskripsi |
|------|-----------|
| [googlecolab/colabtools](https://github.com/googlecolab/colabtools) ![](https://img.shields.io/github/stars/googlecolab/colabtools?style=flat&label=%E2%98%85&color=4285F4) `Official` | Pustaka Python resmi Google Colab untuk integrasi Google Drive, form interaktif, dan utilitas notebook. |
| [amrzv/awesome-colab-notebooks](https://github.com/amrzv/awesome-colab-notebooks) ![](https://img.shields.io/github/stars/amrzv/awesome-colab-notebooks?style=flat&label=%E2%98%85&color=4285F4) `Community` | Koleksi besar notebook Google Colab untuk eksperimen cepat dan mudah di berbagai bidang. |
| [firmai/awesome-google-colab](https://github.com/firmai/awesome-google-colab) ![](https://img.shields.io/github/stars/firmai/awesome-google-colab?style=flat&label=%E2%98%85&color=4285F4) `Community` | Kurasi notebook & repositori Google Colab, banyak fokus ke data science & finance. |

## 📚 Referensi & Library
Pustaka pendukung dan referensi teknis untuk memperkuat proyek Apps Script Anda.

| Nama | Deskripsi |
|------|-----------|
| [googleworkspace/apps-script-oauth2](https://github.com/googleworkspace/apps-script-oauth2) ![](https://img.shields.io/github/stars/googleworkspace/apps-script-oauth2?style=flat&label=%E2%98%85&color=4285F4) `Official` | Library OAuth2 resmi untuk menghubungkan Apps Script ke API eksternal secara aman. |
| [tanaikech/DocsServiceApp](https://github.com/tanaikech/DocsServiceApp) ![](https://img.shields.io/github/stars/tanaikech/DocsServiceApp?style=flat&label=%E2%98%85&color=4285F4) `Community` | Library Apps Script canggih untuk manipulasi Google Docs, Docs API, dan Spreadsheet. Dibuat oleh Kanshi Tanaike (kontributor GAS paling produktif). |
| [tanaikech/ImgApp](https://github.com/tanaikech/ImgApp) ![](https://img.shields.io/github/stars/tanaikech/ImgApp?style=flat&label=%E2%98%85&color=4285F4) `Community` | Library Apps Script untuk memproses gambar (dimensi, resize, crop) langsung di Drive dan Sheets. |
| [oshliaer/google-apps-script-awesome-list](https://github.com/oshliaer/google-apps-script-awesome-list) ![](https://img.shields.io/github/stars/oshliaer/google-apps-script-awesome-list?style=flat&label=%E2%98%85&color=4285F4) `Community` | *Awesome list* rujukan utama (berbahasa Inggris) untuk seluruh sumber daya Google Apps Script. |

## 📄 Template Siap Pakai
Cuplikan kode Apps Script siap tempel untuk kebutuhan paling umum. Buka [script.google.com](https://script.google.com), tempel, simpan rahasia di **Project Settings > Script Properties**, lalu deploy sebagai *Web App*.

### 1. Sheets sebagai REST API (GET & POST)
```javascript
// Demo terautentikasi API key. Deploy Web App (Execute as: Me, Access: Anyone),
// tetapi setiap request WAJIB membawa ?key=... yang cocok dengan Script Properties.
// Untuk data sensitif/produksi gunakan OAuth/IAP/backend dengan kontrol akses lebih kuat.
const SHEET_ID = 'GANTI_DENGAN_ID_SPREADSHEET';
const SHEET_NAME = 'Sheet1';
const API_KEY = PropertiesService.getScriptProperties().getProperty('API_KEY');
const ALLOWED_FIELDS = ['nama', 'email', 'pesan'];

function authorize(e) {
  if (!API_KEY) return false;
  return Boolean(e && e.parameter && e.parameter.key === API_KEY);
}

function sanitizeCell(value) {
  const str = String(value ?? '').slice(0, 1000);
  // Cegah formula injection di Google Sheets bila input diawali karakter formula
  return /^[=+\-@\t\r]/.test(str) ? "'" + str : str;
}

function doGet(e) {
  if (!authorize(e)) return json({ ok: false, error: 'Unauthorized' });
  const sheet = SpreadsheetApp.openById(SHEET_ID).getSheetByName(SHEET_NAME);
  if (!sheet) return json({ ok: false, error: 'Sheet tidak ditemukan' });
  const data = sheet.getDataRange().getValues();
  if (data.length === 0) return json({ ok: true, data: [] });
  const headers = data.shift();
  const rows = data.map(r => Object.fromEntries(headers.map((h, i) => [h, r[i]])));
  return json({ ok: true, data: rows });
}

function doPost(e) {
  if (!authorize(e)) return json({ ok: false, error: 'Unauthorized' });
  if (!e.postData || e.postData.length > 10_000) {
    return json({ ok: false, error: 'Payload invalid' });
  }
  let body;
  try {
    body = JSON.parse(e.postData.contents);
  } catch (err) {
    return json({ ok: false, error: 'JSON invalid' });
  }
  if (!body || typeof body !== 'object' || Array.isArray(body)) {
    return json({ ok: false, error: 'JSON harus berupa object' });
  }
  const sheet = SpreadsheetApp.openById(SHEET_ID).getSheetByName(SHEET_NAME);
  if (!sheet) return json({ ok: false, error: 'Sheet tidak ditemukan' });
  sheet.appendRow(ALLOWED_FIELDS.map(field => sanitizeCell(body[field])));
  return json({ ok: true });
}

function json(value) {
  return ContentService.createTextOutput(JSON.stringify(value))
    .setMimeType(ContentService.MimeType.JSON);
}
```

### 2. Cron / Scheduler Otomatis (Time-driven Trigger)
```javascript
// Jalankan fungsi ini SEKALI untuk memasang jadwal harian jam 08:00.
// Aman dijalankan ulang: trigger lama dengan handler yang sama akan dihapus dulu.
function pasangJadwalHarian() {
  for (const trigger of ScriptApp.getProjectTriggers()) {
    if (trigger.getHandlerFunction() === 'tugasHarian') {
      ScriptApp.deleteTrigger(trigger);
    }
  }
  ScriptApp.newTrigger('tugasHarian')
    .timeBased()
    .everyDays(1)
    .atHour(8)
    .create();
}

function tugasHarian() {
  // Contoh: kirim rekap harian ke email (ganti alamat tujuan)
  MailApp.sendEmail('email@anda.com', 'Rekap Harian', 'Tugas otomatis berjalan ✅');
}
```

### 3. Webhook Bot Telegram (Balas Pesan)
```javascript
// Simpan TELEGRAM_BOT_TOKEN & TELEGRAM_WEBHOOK_SECRET di Project Settings > Script Properties.
// Gunakan string acak panjang untuk TELEGRAM_WEBHOOK_SECRET (misal 32+ karakter).
const PROPS = PropertiesService.getScriptProperties();

function doPost(e) {
  const token = PROPS.getProperty('TELEGRAM_BOT_TOKEN');
  const webhookSecret = PROPS.getProperty('TELEGRAM_WEBHOOK_SECRET');
  if (!token || !webhookSecret || !e || !e.parameter || e.parameter.secret !== webhookSecret) {
    return ContentService.createTextOutput('unauthorized');
  }
  if (!e.postData || !e.postData.contents) {
    return ContentService.createTextOutput('ok');
  }
  let update;
  try {
    update = JSON.parse(e.postData.contents);
  } catch (err) {
    return ContentService.createTextOutput('invalid json');
  }
  if (!update.message || !update.message.chat) {
    return ContentService.createTextOutput('ok');
  }

  const chatId = update.message.chat.id;
  const text = String(update.message.text || '').slice(0, 1000);
  UrlFetchApp.fetch('https://api.telegram.org/bot' + token + '/sendMessage', {
    method: 'post',
    contentType: 'application/json',
    payload: JSON.stringify({
      chat_id: chatId,
      text: text ? 'Anda mengirim: ' + text : 'Pesan non-teks diterima.'
    }),
    muteHttpExceptions: true
  });
  return ContentService.createTextOutput('ok');
}

// Jalankan sekali untuk mendaftarkan webhook (ganti URL Web App deploy Anda):
function setWebhook() {
  const token = PROPS.getProperty('TELEGRAM_BOT_TOKEN');
  const webhookSecret = PROPS.getProperty('TELEGRAM_WEBHOOK_SECRET');
  const webAppUrl = 'URL_WEB_APP_ANDA';
  if (!token || !webhookSecret || webAppUrl === 'URL_WEB_APP_ANDA') {
    throw new Error('Lengkapi TELEGRAM_BOT_TOKEN, TELEGRAM_WEBHOOK_SECRET, dan URL_WEB_APP_ANDA.');
  }
  const webhookUrl = webAppUrl + '?secret=' + encodeURIComponent(webhookSecret);
  const res = UrlFetchApp.fetch(
    'https://api.telegram.org/bot' + token + '/setWebhook?url=' + encodeURIComponent(webhookUrl),
    { muteHttpExceptions: true }
  );
  Logger.log(res.getContentText());
}
```

### 4. Panggil Gemini API (AI) dari Apps Script
```javascript
// Dapatkan API key gratis di https://aistudio.google.com/apikey
// Simpan sebagai GEMINI_API_KEY di Project Settings > Script Properties.
// Cek daftar model & free tier terbaru:
// - https://ai.google.dev/gemini-api/docs/models
// - https://ai.google.dev/gemini-api/docs/pricing
const GEMINI_KEY = PropertiesService.getScriptProperties().getProperty('GEMINI_API_KEY');
const GEMINI_MODEL = 'gemini-4-hydrogen';

function tanyaGemini(prompt) {
  if (!GEMINI_KEY) {
    throw new Error('GEMINI_API_KEY belum diatur di Script Properties.');
  }
  const url = 'https://generativelanguage.googleapis.com/v1beta/interactions';
  const res = UrlFetchApp.fetch(url, {
    method: 'post',
    contentType: 'application/json',
    headers: {
      'x-goog-api-key': GEMINI_KEY,
      'Api-Revision': '2026-05-20'
    },
    payload: JSON.stringify({
      model: GEMINI_MODEL,
      input: prompt
    }),
    muteHttpExceptions: true
  });

  if (res.getResponseCode() >= 400) {
    throw new Error('Gemini API error (' + res.getResponseCode() + '): ' + res.getContentText());
  }

  const data = JSON.parse(res.getContentText());
  const texts = (data.steps || [])
    .filter(step => step.type === 'model_output')
    .flatMap(step => step.content || [])
    .filter(part => part.type === 'text' && part.text)
    .map(part => part.text);

  if (texts.length === 0) {
    throw new Error('Respons Gemini tidak berisi output teks.');
  }
  return texts.join('\n');
}

function contohPakai() {
  Logger.log(tanyaGemini('Tuliskan 1 kalimat motivasi untuk solopreneur.'));
}
```

### 5. Google Forms → Notifikasi Telegram Otomatis
```javascript
// Tempelkan di Apps Script yang terikat dengan Spreadsheet respons Google Forms.
// Simpan TELEGRAM_BOT_TOKEN & TELEGRAM_CHAT_ID di Project Settings > Script Properties.
// Jalankan pasangTriggerForm() SEKALI untuk mengaktifkan notifikasi otomatis.
function pasangTriggerForm() {
  for (const trigger of ScriptApp.getProjectTriggers()) {
    if (trigger.getHandlerFunction() === 'onFormSubmit') {
      ScriptApp.deleteTrigger(trigger);
    }
  }
  ScriptApp.newTrigger('onFormSubmit')
    .forSpreadsheet(SpreadsheetApp.getActive())
    .onFormSubmit()
    .create();
}

function onFormSubmit(e) {
  const props = PropertiesService.getScriptProperties();
  const token = props.getProperty('TELEGRAM_BOT_TOKEN');
  const chatId = props.getProperty('TELEGRAM_CHAT_ID');
  if (!token || !chatId || !e || !e.namedValues) return;

  const lines = Object.entries(e.namedValues).map(
    ([field, values]) => field + ': ' + (Array.isArray(values) ? values.join(', ') : values)
  );
  const message = ('📩 Respons Form Baru:\n\n' + lines.join('\n')).slice(0, 3500);

  const res = UrlFetchApp.fetch('https://api.telegram.org/bot' + token + '/sendMessage', {
    method: 'post',
    contentType: 'application/json',
    payload: JSON.stringify({ chat_id: chatId, text: message }),
    muteHttpExceptions: true
  });
  if (res.getResponseCode() >= 400) {
    Logger.log('Telegram error (' + res.getResponseCode() + '): ' + res.getContentText());
  }
}
```

---

## 🤝 Kontribusi
Jika Anda menemukan *tools* menarik lainnya atau sedang membangun *side project* di ekosistem Google, silakan buat *Pull Request*! Baca dulu [panduan kontribusi](CONTRIBUTING.md) kami.

<a href="https://github.com/ridloabelian/awesome-google-free-id/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ridloabelian/awesome-google-free-id" alt="Contributors" />
</a>

## 📜 Lisensi
Lisensi MIT - [Ridlo Abelian](https://github.com/ridloabelian)

---

<div align="center">

<a href="#top">⬆️ Kembali ke Atas</a>

</div>
