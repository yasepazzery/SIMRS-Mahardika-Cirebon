---
name: gas-instant-ux-pro
description: Edisi REST (fetch + ContentService) dari gas-instant-ux. Panduan arsitektur performa tinggi, ketahanan jaringan HP, caching berlapis, optimasi REST API GAS, dan audit latensi untuk web app Google Apps Script decoupled/headless.
---
# GAS Instant UX PRO — Edisi REST (fetch + ContentService)

Generasi kedua dari `gas-instant-ux`. Prinsip lama (SPA, optimistic UI, CacheService, batch) tetap menjadi fondasi, tetapi seluruh pola di sini dioptimasi khusus untuk arsitektur frontend terpisah + Google Apps Script (GAS) sebagai REST API murni (`fetch()` ke `/exec`, JSON via `ContentService`) — bukan `google.script.run` atau `HtmlService`.

Semua komunikasi, komentar kode, dan penjelasan dalam Bahasa Indonesia kecuali diminta lain oleh pengguna.

---

## 🎯 Kapan Dipakai & Hubungan dengan Skill Lain

| Situasi | Rekomendasi Skill |
| :--- | :--- |
| **Arsitektur, Router, Setup, & Deploy REST** | `gas-pro-api` (publik) |
| **Kecepatan, Latensi, & Ketahanan Jaringan HP** | `gas-instant-ux-pro` (skill ini — lapisan performa) |
| **App HtmlService / google.script.run / iframe** | `gas-instant-ux` / `gas-spa-iframe` |
| **Penyusunan PRD & Wireframe** | `prd-for-gas`, `prd-to-wireframe`, `wireframe-to-uiux` |

### Dua Mode Kerja:
1. **Membangun App Baru**: Terapkan Prinsip 0–10 sebagai konfigurasi default.
2. **Mengoptimasi App Berjalan**: Jalankan *Alur Audit* terlebih dahulu, sajikan temuan berbukti dan prioritas perbaikan, minta konfirmasi pengguna sebelum mengubah kode produksi.

---

## ⏱️ Model Latensi GAS REST

Satu panggilan `fetch(POST /exec)` melewati tahapan berikut:
- **Cold start** (script istirahat): 1–4 dtk
- **Redirect 302** (`script.googleusercontent.com`): 0.2–0.5 dtk (gunakan `redirect: 'follow'`)
- **`SpreadsheetApp.openById`**: 0.1–0.4 dtk (memoize di variabel global)
- **`getDataRange().getValues()`**: 0.1–0.8 dtk
- **Operasi tulis** (`appendRow`, `setValues`): 0.2–0.7 dtk
- **`CacheService.get/put`**: 10–60 ms
- **Notifikasi eksternal** (Email/WA via `UrlFetch`): 0.3–2 dtk (jangan ditaruh di dalam lock)

> **Tuas terbesar**: Kurangi panggilan berurutan, hindari baca/tulis Sheets berulang per request, dan jangan memblokir antarmuka jika data lokal sudah ada.

---

## 🔟 Prinsip Inti GAS Instant UX PRO

### Prinsip 0 — Ukur Dulu (Wajib)
Catat durasi eksekusi di server dan respons total di klien:
- **Backend**: Hitung selisih waktu `res.ms = Date.now() - t0` pada `doPost(e)`. Log jika `res.ms > 3000`.
- **Frontend**: Pasang objek telemetri `Perf` untuk mencatat `total`, `server`, dan latensi jaringan (`net = total - server`).

### Prinsip 1 — SPA dengan Halaman yang "Hidup"
- Gunakan router hash (`#/halaman/param`). Halaman di-render sekali lalu disembunyikan/ditampilkan tanpa merusak DOM atau state.
- Filter, sorting, dan pagination dilakukan secara lokal di sisi klien dengan debounce 250–300 ms.

### Prinsip 2 — SWR (Stale-While-Revalidate) + Freshness TTL
- Tampilkan cache lokal seketika (`Store.get()`), lakukan refresh di latar belakang hanya jika data sudah basi (`freshness TTL`, misal 60 detik).
- Gunakan hash perbandingan agar tabel/DOM tidak di-render ulang dua kali jika data dari server identik.
- Berikan namespace cache per pengguna (`u:{email}:{key}`) dan versi skema (`app:v3:`).
- Untuk tabel besar (seperti DataTables), perbarui baris datanya (`clear().rows.add().draw(false)`), hindari `destroy()` berulang.

### Prinsip 3 — Satu Panggilan untuk Satu Layar (Bootstrap & Batch)
- **Login mengembalikan bootstrap**: Endpoint login langsung mengembalikan token + data layar pertama (profil, katalog/status), bukan login lalu disusul fetch baru.
- Sediakan endpoint tunggal `memberBootstrap` atau `adminBootstrap`.
- Sediakan endpoint `batch` untuk memproses hingga 8 aksi baca sekaligus dalam 1 round-trip.

### Prinsip 4 — Cache Server Berlapis
- **Memo per eksekusi**: Simpan baris sheet yang sudah dibaca ke dalam objek global `_ROWS[sheetName]` agar sheet tidak dibaca berulang dalam satu eksekusi.
- **CacheService Global & User**: Gunakan prefix versi (`ver_global`, `ver_u_{email}`) untuk invalidasi instan saat ada data baru tanpa perlu menghapus banyak kunci.
- **Chunking**: Batas CacheService adalah 100 KB per nilai. Pecah data string jika melebihi 50 KB menjadi `__chunks:N`.

### Prinsip 5 — Jalur Baca Tidak Boleh Menulis
- Jangan menulis ke Sheets di tengah permintaan data (misal: log view produk atau pembaruan `Last_Login_At` di setiap klik).
- **Log non-kritis**: Masukkan ke antrean cache (`queueLog`), tulis secara massal melalui trigger berkala (`flushLogs`).
- **Throttle**: Perbarui status login user maksimal satu kali per 6 jam.

### Prinsip 6 — Tulis yang Aman & Idempoten
- Jalankan operasi tulis di dalam `LockService` dengan durasi sesingkat mungkin.
- **Idempotensi**: Frontend wajib mengirimkan `reqId` unik untuk setiap aksi tulis. Server menyimpan hasil di cache selama 6 jam (`idem_{reqId}`). Jika koneksi terputus dan HP melakukan retry, data tidak akan terduplikasi.
- **Notifikasi di luar lock**: Jalankan pengiriman email atau notifikasi via antrean `ctx.after` setelah lock dilepaskan.

### Prinsip 7 — Batch Sheets yang Efisien
- Jangan pernah memanggil `appendRow` atau `setValue` di dalam perulangan loop.
- **Batch Update**: Lakukan manipulasi data di memori array 2D, lalu tulis kembali ke range menggunakan satu pemanggilan `setValues()`.

### Prinsip 8 — Tahan Jaringan Seluler (Mobile Resilient)
- Gunakan `AbortController` dengan batas timeout (misal 25 detik untuk read awal, 90 detik untuk write).
- Retry otomatis hingga 3x untuk aksi baca jika terjadi timeout atau status server error (500/429).
- Aksi tulis hanya boleh di-retry jika membawa `reqId` yang sama.
- Deteksi event offline/online (`navigator.onLine`) dan sediakan tombol "Coba Lagi" jika cache kosong dan jaringan gagal.

### Prinsip 9 — Aset Frontend Ringan
- Hindari Tailwind CDN Play di produksi (kompilasi browser membebani HP). Gunakan build CSS mini.
- Gunakan subset ikon SVG (hanya ikon yang terpakai) alih-alih memuat seluruh library ikon CDN.
- Terapkan lazy-loading untuk modul admin, jQuery/DataTables, dan pustaka grafik.
- Sertakan `<link rel="preconnect">` untuk domain `script.google.com` dan `script.googleusercontent.com`.

### Prinsip 10 — Manajemen Kuota & Stateless Auth
- Hindari menyimpan sesi dinamis di `Script Properties` (batas total 500 KB cepat penuh). Gunakan token bertanda tangan **HMAC SHA-256** yang stateless.
- Polling hanya diperbolehkan untuk tampilan dashboard Admin saat tab aktif (`document.visibilityState === 'visible'`) dengan interval bertahap (15s → 30s → 60s). Member tidak perlu polling.
- Update deployment menggunakan: **Deploy → Manage deployments → Edit → New version** agar URL `/exec` tidak berubah.

---

## 🔍 Format Laporan Audit Performa (Existing App)

Gunakan tabel ini saat mengevaluasi aplikasi yang lambat:

| No | Gejala / Bottleneck | File & Fungsi Terkait | Bukti / Metrik | Perkiraan Latensi | Solusi Rekomendasi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Panggilan berurutan | `app.js` (login → loadData) | Console network | ~3.5 dtk | Gabungkan ke payload bootstrap login |
| 2 | Loop setValue | `Kode.gs` (`updateStock`) | Profiling log | ~2.1 dtk | Refactor ke single `setValues()` kontigu |
| 3 | Query Sheets berulang | `Kode.gs` (`getCatalog`) | Cache miss | ~0.8 dtk | Pasang `CacheService` + `ver_global` |
