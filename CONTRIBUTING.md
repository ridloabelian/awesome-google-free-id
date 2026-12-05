# Panduan Kontribusi 🤝

Terima kasih sudah mau berkontribusi di **Kitab Google (Stack Nol Rupiah)**! Repo ini ada untuk membantu solopreneur & developer Indonesia menemukan *tools* dan template gratisan di ekosistem Google.

## Cara Menambahkan Tools/Template

1. **Fork** repositori ini.
2. Tambahkan entri Anda ke kategori yang sesuai di `README.md` dengan format tabel (sertakan badge bintang dan label status kurasi `` `Official` `` / `` `Community` `` / `` `Experimental` ``):
   ```markdown
   | [owner/repo](https://github.com/owner/repo) ![](https://img.shields.io/github/stars/owner/repo?style=flat&label=%E2%98%85&color=4285F4) `Community` | Deskripsi singkat berbahasa Indonesia. |
   ```
3. Perbarui juga tabel di `CATALOG_AUDIT.md` pada PR yang sama (status, jumlah stars, tanggal *last push*, dan ketersediaan README upstream).
4. Pastikan proyek yang Anda tambahkan memenuhi **Kriteria Kurasi**:
   - Masih aktif, bisa diakses (bukan 404), dan bukan repositori *archived*.
   - Berjalan di *free tier* ekosistem Google (Apps Script / Firebase Spark / AI Studio / Gemini API / GCP Free).
   - Membantu automasi bisnis, SaaS, atau produktivitas.
   - *Open-source* dan idealnya masih aktif di-*maintain*.
   - Relevan untuk konteks solopreneur & UMKM Indonesia.
5. Buat **Pull Request** dengan judul jelas, contoh: `add: [nama-tool] ke kategori AI & Gemini`.

## Aturan Deskripsi, Transparansi & Keamanan
- Gunakan Bahasa Indonesia yang jelas dan ringkas.
- Jelaskan **manfaat**-nya, bukan sekadar menyalin judul repo.
- Cantumkan catatan tegas bila layanan/fitur membutuhkan **paket Firebase Blaze**, **akun billing GCP / kartu verifikasi**, atau punya batas kuota/region khusus.
- Untuk contoh kode atau template Apps Script, **jangan pernah menanam (*hardcode*) API key, token bot, atau secret** di dalam kode; selalu gunakan `PropertiesService.getScriptProperties()`.

Terima kasih! 🚀
