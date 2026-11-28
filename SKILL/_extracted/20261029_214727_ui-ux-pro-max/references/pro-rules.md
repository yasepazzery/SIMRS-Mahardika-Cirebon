# Canonical Pre-Delivery UI/UX Checklist

Gunakan checklist ini sebelum merilis atau menyerahkan antarmuka (web atau mobile app).

---

## 1. Icon & Visual Discipline
- [ ] Semua ikon berasal dari satu paket konsisten (misal Lucide Icons atau Feather).
- [ ] Tidak ada penggunaan emoji biasa sebagai ikon navigasi fungsional.
- [ ] Ukuran ikon konsisten (16px untuk inline caption, 20px untuk tombol/form, 24px untuk navigasi utama).

## 2. Interaction Feedback & States
- [ ] Setiap tombol memiliki 5 status visual jelas: `Default`, `Hover`, `Active/Pressed`, `Focus`, dan `Disabled`.
- [ ] Loading state ditampilkan (spinner atau skeleton) saat memproses aksi asinkron.
- [ ] Toast notification muncul untuk konfirmasi aksi penting (Simpan, Hapus, Kirim).

## 3. Light & Dark Mode Contrast
- [ ] Mode gelap bukan sekadar `#000000` hitam pekat murni; gunakan surface bertingkat (misal `#0B0F19`, `#111827`, `#1F2937`).
- [ ] Rasio kontras teks memenuhi standar minimal WCAG AA (4.5:1).
- [ ] Warna border di dark mode dibuat lembut (`rgba(255, 255, 255, 0.08)` sampai `0.15`).

## 4. Mobile & Safe Areas
- [ ] Area sentuh (touch target) tombol dan link minimal 44x44px.
- [ ] Layout memperhitungkan notch dan safe area navigasi HP: `env(safe-area-inset-bottom)`.
- [ ] Input keyboard tidak menutupi tombol submit pada layar mobile.
- [ ] Tidak terjadi horizontal scrolling pada lebar layar 320px–420px.

## 5. Aksesibilitas
- [ ] Focus ring terlihat jelas saat navigasi keyboard (Tab).
- [ ] Semua tombol ikon memiliki `aria-label` deskriptif.
- [ ] Kontras warna teks tidak bergantung pada warna latar dinamis tanpa fallback yang aman.
