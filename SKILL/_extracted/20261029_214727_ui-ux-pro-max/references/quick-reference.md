# Quick Reference: UI/UX Rules & Guidelines

Daftar ringkas prioritas dan panduan UX utama berdasarkan 10 kategori prioritas.

---

## Priority 1: Accessibility (CRITICAL)
- **Contrast**: Rasio kontras minimal 4.5:1 untuk teks normal dan 3:1 untuk teks besar (WCAG AA).
- **Keyboard Navigation**: Semua elemen interaktif harus dapat diakses via keyboard (Tab, Enter, Space).
- **Focus Indicators**: Jangan pernah menghapus `outline: none` tanpa menyediakan visual focus ring pengganti.
- **Aria Labels**: Setiap tombol hanya berupa ikon (icon-only button) WAJIB memiliki `aria-label`.
- **Alt Text**: Semua gambar informatif wajib memiliki `alt` deskriptif.

---

## Priority 2: Touch & Interaction (CRITICAL)
- **Touch Target**: Minimal ukuran area sentuh 44x44px (iOS HIG) atau 48x48px (Material Design).
- **Spacing**: Jarak antar elemen klik minimal 8px untuk mencegah salah sentuh.
- **Feedback**: Berikan feedback visual instan saat elemen ditekan (active state / ripple / scale).
- **No Hover-Only**: Jangan sembunyikan fungsi vital di balik hover karena tidak berfungsi di perangkat sentuh.

---

## Priority 3: Performance (HIGH)
- **Cumulative Layout Shift (CLS)**: Jaga CLS < 0.1 dengan selalu menyertakan `width` & `height` atau `aspect-ratio` pada gambar dan media.
- **Image Formats**: Gunakan format modern seperti WebP atau AVIF.
- **Lazy Loading**: Gunakan `loading="lazy"` untuk gambar di luar viewport pertama.

---

## Priority 4: Style Selection (HIGH)
- **Konsistensi Visual**: Jangan mencampur gaya Flat, Skeuomorphic, Neumorphic, atau Brutalism secara acak.
- **Ikon Vektor**: Gunakan SVG icons (Lucide, Heroicons, Feather) alih-alih emoji sebagai ikon antarmuka resmi.

---

## Priority 5: Layout & Responsive (HIGH)
- **Mobile-First**: Tulis CSS/layout dari layar terkecil menuju breakpoint lebih besar (`min-width`).
- **No Horizontal Scroll**: Hindari overflow horizontal yang tidak disengaja (`max-width: 100%`).
- **Viewport**: Selalu sertakan `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.

---

## Priority 6: Typography & Color (MEDIUM)
- **Base Font**: Ukuran teks body minimal 16px untuk keterbacaan optimal di mobile.
- **Line Height**: Gunakan rasio 1.5 hingga 1.6 untuk teks paragraf.
- **Design Tokens**: Gunakan variabel warna semantik (`--color-primary`, `--color-surface`, `--color-text`), hindari hardcode nilai hex di seluruh komponen.

---

## Priority 7: Animation & Motion (MEDIUM)
- **Durasi**: Animasi mikro-interaksi ideal antara 150ms – 300ms.
- **Motion with Meaning**: Animasi harus menunjukkan hubungan spasial atau hierarki, bukan sekadar hiasan.
- **Performance**: Animasikan hanya properti `transform` dan `opacity` (hindari mentransisikan `width`, `height`, `top`, `left`).
- **Reduced Motion**: Hormati preferensi pengguna via media query `@media (prefers-reduced-motion: reduce)`.

---

## Priority 8: Forms & Feedback (MEDIUM)
- **Visible Labels**: Jangan gunakan placeholder sebagai pengganti label form.
- **Inline Error**: Tempatkan pesan error validasi langsung di bawah input terkait dengan warna dan ikon peringatan yang jelas.
- **Progressive Disclosure**: Pecah formulir panjang menjadi multi-step wizard atau collapsible accordion.

---

## Priority 9: Navigation Patterns (HIGH)
- **Bottom Navigation**: Batasi 3 hingga 5 item menu utama pada mobile bottom-nav bar.
- **Predictable Back**: Tombol kembali harus mengembalikan user ke keadaan logis sebelumnya tanpa merusak history.

---

## Priority 10: Charts & Data Visualization (LOW)
- **Legenda & Tooltip**: Sertakan tooltip nilai presisi saat di-hover/tap.
- **Color Independence**: Jangan mengandalkan warna saja untuk membedakan data (gunakan pola garis, tekstur, atau label langsung).
