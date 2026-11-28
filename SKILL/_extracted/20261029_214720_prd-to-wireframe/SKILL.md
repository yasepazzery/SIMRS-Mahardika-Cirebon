---
name: prd-to-wireframe
description: Mengubah dokumen PRD aplikasi web (termasuk berbasis Google Apps Script/GAS) menjadi prompt wireframe lengkap dan siap pakai untuk Google Stitch AI atau alat prototyping lainnya. Gunakan saat pengguna ingin membuat wireframe dari PRD, menyusun prompt desain grayscale/layout, atau merancang struktur antarmuka UI/UX.
---
# PRD to Wireframe Prompt Generator

Skill ini mengubah dokumen PRD aplikasi web (terutama berbasis GAS/Google Apps Script, namun berlaku untuk aplikasi web apa pun) menjadi prompt wireframe lengkap dan siap pakai untuk dimasukkan ke Google Stitch AI atau tools prototyping lainnya.

## Alur Kerja Skill

### Langkah 1 — Baca & Ekstrak PRD
Sebelum menulis prompt, ekstrak informasi berikut dari PRD yang tersedia (baik dari percakapan, file yang diunggah, atau memori):
- Nama & tujuan aplikasi — apa fungsi utamanya?
- Daftar role pengguna — siapa saja yang menggunakan? (publik, anggota, admin, operator, dll.)
- Daftar halaman/modul — semua halaman yang disebutkan (publik + admin/operator).
- Fitur kunci per halaman — komponen, form, tabel, tombol utama.
- Alur navigasi — halaman mana terhubung ke mana?
- Dua wajah aplikasi — apakah ada pemisahan portal publik vs. admin panel?

Jika PRD belum tersedia atau tidak lengkap, tanyakan terlebih dahulu sebelum melanjutkan:
> "Apakah ada dokumen PRD atau deskripsi fitur yang bisa saya gunakan sebagai dasar? Atau ingin saya bantu buat PRD-nya dulu?"

### Langkah 2 — Susun Prompt Wireframe
Tulis prompt dalam **bahasa Inggris** dengan struktur berikut:

#### Bagian 1: Context & Style Header
```text
Create detailed wireframes for [NAMA APLIKASI].
Use grayscale/black-and-white wireframe style only — no colors, no images,
just layout structure, placeholder boxes, labels, and navigation flow.

## Application Context
[Deskripsi singkat aplikasi dan tujuannya — 2-3 kalimat]
Has [N] main sections: [daftar section utama]

## Wireframe Pages Required
```

#### Bagian 2: Halaman-Halaman (per section)
Untuk setiap halaman, tulis dengan format:
```text
--- PAGE W-[XX]: [NAMA HALAMAN] ---
Layout: [deskripsi layout utama — sidebar/navbar/columns]
- [Komponen 1]: [deskripsi detail elemen dan labelnya]
- [Komponen 2]: [deskripsi detail]
- [dst...]
```

Urutan halaman yang disarankan:
1. Halaman publik (dari yang paling umum dikunjungi)
2. Halaman autentikasi (login, register, lupa password)
3. Halaman member/user (dashboard, profil, fitur user)
4. Halaman admin (dashboard admin, CRUD, laporan)
5. Halaman pengaturan (khusus super admin)

#### Bagian 3: Wireframe Style Notes
Selalu sertakan blok ini di akhir prompt:
```text
## Wireframe Style Notes
- Use only grayscale: white, light gray (#EEEEEE), medium gray (#AAAAAA), dark gray (#333333), black
- Text placeholders: Use actual representative labels, not "Lorem Ipsum"
- Buttons: Show shape and label clearly — primary buttons filled dark, secondary outlined
- Images/covers: Show as plain box with X through it (standard wireframe placeholder)
- Charts: Show as empty chart frames with axis labels and chart type label inside
- Icons: Show as simple labeled squares [icon: name]
- Number badges: Show on nav items where relevant (pending counts, notifications)
- Show mobile breakpoint for at least the HOME page as additional frame
- Add flow arrows between key pages (Login → Dashboard, Upload → Pending → Admin Review → Published)
```

### Langkah 3 — Sajikan Output
Sajikan respons akhir dengan urutan:
1. Prompt utama dalam blok kode (agar mudah disalin).
2. Ringkasan halaman yang dicakup dalam format tabel markdown.
3. Tips penggunaan singkat (jumlah halaman yang dibuat, cara input ke Google Stitch).
4. Penawaran langkah lanjutan ke tahap UI/UX visual penuh (`wireframe-to-uiux`).

## Panduan Pola Komponen Per Tipe Halaman

- **Homepage / Landing Page**: Fixed top navbar, hero section (H1 headline, subtitle, search/CTA), stats row (kartu angka/metrik), feature grid, footer kolom.
- **Data Table / List Page (Admin)**: Layout sidebar + top bar. Header halaman dengan tombol aksi (+ Tambah), bar filter/pencarian, tabel data (checkbox, kolom data, status pill badge, tombol aksi per baris), pagination di bagian bawah.
- **Form Page (Add/Edit)**: Breadcrumb/kembali link, judul form, seksi form berurutan (field label + jenis input), sticky action bar di bawah (Batal, Simpan Draft, Submit).
- **Login / Auth Page**: Kartu tunggal di tengah layar, logo/nama aplikasi, field input, link lupa password, tombol submit utama lebar penuh, divider, opsi pendaftaran/alternatif.
- **Dashboard (Admin)**: Sidebar kiri permanen (logo, menu bernavigasi dengan icon dan badge jumlah), top bar (judul, notifikasi, profil), main area (kartu ringkasan statistik, placeholder grafik/chart, mini tabel data terbaru).
- **Approval / Review Page (Split Layout)**: Layout terbelah dua panel. Panel kiri (55%) untuk pratinjau dokumen/berkas (PDF embed), panel kanan (45%) untuk detail metadata dan tombol keputusan (APPROVE penuh warna gelap, REJECT outline dengan modal catatan penolakan).
- **Profile / Card Print Page**: Tampilan kartu cetak terpusat (layout kartu vertikal/horizontal dengan logo, foto placeholder, identitas, QR code) diikuti tombol cetak dan download PDF.

## Checklist Kelengkapan Prompt

Pastikan sebelum prompt diserahkan:
- Semua halaman dari PRD sudah terpetakan tanpa ada yang terlewat.
- Setiap halaman memiliki deskripsi layout yang jelas (posisi navigasi, sidebar, grid).
- Komponen penting (form fields, tabel data, action buttons, status pills) sudah disebutkan secara spesifik.
- Alur navigasi antar-halaman utama (flow arrows) sudah tercantum.
- Minimal satu tampilan mobile breakpoint disertakan.
- Blok Wireframe Style Notes lengkap ada di akhir prompt.
- Prompt ditulis penuh dalam bahasa Inggris.

## Catatan Penting

- **Bahasa Prompt**: Selalu gunakan bahasa Inggris pada isi prompt agar alat AI desain (seperti Google Stitch) menghasilkan interpretasi antarmuka yang paling akurat.
- **Batas Halaman**: Idealnya 8–15 halaman per prompt. Jika sistem sangat besar (>15 halaman), pecah menjadi 2 prompt terpisah: (1) Portal Publik & Auth, (2) Admin Panel & Pengaturan.
