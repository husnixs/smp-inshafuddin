# TASK: Implementasi Typography System – SMP Inshafuddin

## 1. Tujuan

Terapkan sistem tipografi profesional pada website SMP Inshafuddin (sekolah terpadu dengan pesantren) di project Next.js yang sudah ada.

Target karakter desain:

- Modern dan minimalis.
- Elegan dan profesional.
- Memiliki identitas pendidikan Islam dan pesantren.
- Ramah, humanis, dan mudah dibaca.
- Konsisten pada desktop, tablet, dan mobile.

**Konsep desain: Modern Islamic Elegant.**

## 2. Google Fonts

Gunakan dua keluarga font berikut:

### A. Plus Jakarta Sans (Primary Font)

Gunakan sebagai font utama untuk seluruh elemen berbahasa Latin:

- Logo dan identitas sekolah.
- Navigasi dan menu.
- Hero headline dan subheadline.
- Judul section.
- Judul program pendidikan.
- Judul kartu berita.
- Deskripsi dan isi artikel.
- Informasi fasilitas dan ekstrakurikuler.
- Metadata, tanggal, tombol, dan footer.
- Seluruh komponen UI.

Weight yang digunakan sesuai kebutuhan: 400, 500, 600, 700, dan 800.

Google Fonts:
https://fonts.google.com/specimen/Plus+Jakarta+Sans

### B. Noto Naskh Arabic (Arabic Font)

Gunakan khusus untuk konten berbahasa Arab:

- Ayat Al-Qur'an.
- Hadis.
- Doa.
- Kutipan dan materi pendidikan berbahasa Arab.

Pastikan dukungan karakter Arab, harakat, dan arah tulisan RTL berjalan dengan benar.

Weight yang digunakan: 400 dan 600.

Google Fonts:
https://fonts.google.com/specimen/Noto+Naskh+Arabic

## 3. Implementasi Font

Gunakan `next/font/google`, bukan CSS `@import`.

Konfigurasikan CSS variables:

- `--font-jakarta`
- `--font-arabic`

Pastikan kedua font tersedia secara global melalui root layout dan dapat digunakan oleh seluruh komponen.

Gunakan subset font yang diperlukan untuk mengoptimalkan ukuran aset dan performa website.

## 4. Typography Scale

Gunakan referensi ukuran berikut untuk desktop:

| Komponen         |  Weight |  Ukuran |
| ---------------- | ------: | ------: |
| Logo sekolah     |     800 | 22–26px |
| Menu navigasi    |     600 |    14px |
| Hero headline    |     800 | 44–56px |
| Hero subheadline | 400–500 | 16–18px |
| Judul section    |     700 | 28–34px |
| Judul program    |     700 | 20–24px |
| Judul kartu      |     700 | 17–19px |
| Isi deskripsi    |     400 | 15–16px |
| Isi artikel      |     400 | 16–18px |
| Metadata/tanggal |     500 | 12–13px |
| Tombol           | 600–700 | 14–15px |
| Tulisan Arab     | 400–600 | 20–28px |

Untuk mobile, gunakan ukuran responsif:

- Hero headline: 32–38px.
- Judul section: 24–28px.
- Judul kartu: 16–18px.
- Deskripsi: 14–16px.
- Isi artikel: 16–17px.

Gunakan CSS `clamp()` apabila diperlukan untuk menghasilkan skala tipografi responsif.

## 5. Readability dan Visual Hierarchy

- Gunakan line-height 1.1–1.2 untuk headline.
- Gunakan line-height 1.3–1.4 untuk judul kartu.
- Gunakan line-height 1.65–1.8 untuk isi artikel.
- Atur letter-spacing secara proporsional.
- Hindari penggunaan bold secara berlebihan.
- Pastikan kontras warna teks dan latar belakang nyaman dibaca.
- Bangun hierarki informasi yang jelas melalui ukuran, weight, dan spacing.
- Pastikan tulisan Arab tampil dengan baik, termasuk harakat dan RTL.

## 6. Identitas Visual

Pertahankan karakter visual pendidikan Islam dengan referensi warna:

- Emerald: `#103F35`
- Gold: `#BC9954`
- Ivory: `#FAF9F6`

Warna tersebut merupakan referensi identitas visual. Jangan mengubah palet warna brand yang sudah ada apabila project memiliki design tokens atau warna resmi yang telah ditetapkan.

## 7. Ketentuan Pengerjaan

Sebelum melakukan perubahan:

1. Audit struktur project Next.js.
2. Periksa App Router atau Pages Router yang digunakan.
3. Periksa global CSS, Tailwind configuration, layout, dan komponen yang sudah tersedia.
4. Identifikasi seluruh penggunaan font saat ini.
5. Pelajari struktur halaman dan komponen yang perlu disesuaikan.

Kemudian lakukan implementasi dengan ketentuan:

- Terapkan typography system secara konsisten di seluruh halaman.
- Gunakan global CSS variables atau design tokens.
- Pastikan kompatibel dengan versi Next.js dan Tailwind yang sedang digunakan.
- Hindari duplikasi deklarasi font dan CSS.
- Gunakan pendekatan yang sederhana, maintainable, dan tidak over-engineered.
- Jangan membuat komponen baru jika tidak diperlukan.

## 8. Batasan Perubahan

**Task ini hanya berfokus pada typography system.**

Jangan:

- Melakukan redesign website.
- Mengubah struktur layout dan susunan section.
- Mengubah konten atau data yang berasal dari WordPress REST API.
- Mengubah routing dan fungsionalitas.
- Mengubah identitas visual atau warna brand yang sudah ditetapkan.
- Menghapus atau mengganti komponen yang sudah berjalan dengan baik.
- Menambahkan library baru yang tidak diperlukan.

Pertahankan seluruh tampilan dan fungsionalitas existing, kecuali penyesuaian tipografi yang memang diperlukan.

## 9. Verifikasi

Setelah implementasi:

1. Periksa pemuatan Plus Jakarta Sans dan Noto Naskh Arabic.
2. Periksa konsistensi font pada seluruh halaman.
3. Uji tampilan desktop, tablet, dan mobile.
4. Periksa keterbacaan headline, deskripsi, dan artikel.
5. Pastikan tulisan Arab dan RTL tampil dengan benar.
6. Periksa tidak ada konflik CSS atau layout akibat perubahan font.
7. Jalankan lint, typecheck, dan production build sesuai script yang tersedia.
8. Perbaiki error yang muncul akibat implementasi.

## 10. Laporan Hasil

Setelah selesai, berikan laporan singkat berisi:

- Hasil audit typography sebelumnya.
- Font yang berhasil diimplementasikan.
- File yang dibuat atau dimodifikasi.
- Komponen dan halaman yang telah disesuaikan.
- Hasil pengujian desktop dan mobile.
- Status lint, typecheck, dan production build.
- Catatan apabila masih ada komponen yang belum menggunakan typography system baru.

---

**INSTRUKSI UTAMA:**

Kerjakan langsung pada project Next.js yang sudah ada. Jangan menebak struktur project, jangan melakukan perubahan di luar ruang lingkup, dan jangan melakukan redesign.

Prioritaskan konsistensi, keterbacaan, performa, dan maintainability.

Hasil akhir harus memberikan karakter visual **Modern Islamic Elegant** yang profesional, minimalis, dan mencerminkan identitas SMP Inshafuddin sebagai lembaga pendidikan terpadu dengan pesantren.
