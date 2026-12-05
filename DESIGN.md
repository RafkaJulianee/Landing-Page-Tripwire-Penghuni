# DESIGN.md: KosinAja Landing Page Calon Penghuni Kos

## Design Read
Reading this as: free onboarding guide and live demo landing page for prospective boarding-house tenants (mahasiswa baru dan pekerja perantau), in a warm welcoming residential-companion language, dial ENERGY 2 / RHYTHM 3 / MOTION 1.

## Dial
Dial: ENERGY 2 / RHYTHM 3 / MOTION 1

- **ENERGY 2 (Balanced):** Ramah, menenangkan, dan jelas bagi mahasiswa baru atau pekerja perantau yang sedang mencari tempat tinggal pertama di kota baru.
- **RHYTHM 3 (Varied):** Enam bagian memakai struktur berbeda sesuai isi materi (hero asimetris dengan simulasi dashboard penghuni, lembar perbandingan kekhawatiran perantau, jalur 4 tahap panduan dengan indeks samping, penyusun kriteria kamar interaktif, akordeon tanya jawab calon penghuni, dan kartu langkah lanjut ke WhatsApp).
- **MOTION 1 (Calm):** Hanya perubahan warna hover, penanda fokus keyboard, dan perpindahan tab/status tanpa animasi berulang.

## Identitas & Motif Khas (Identity Motif)
- **Motif Utama:** *Plakat Pintu Kamar Siap Huni & Arsip Kontrak Penghuni*. Setiap bagian menonjolkan label pintu kamar, rincian tata tertib hunian (bertamu, kebersihan, jam malam), serta kartu arsip kontrak sewa digital yang memberi rasa aman bagi perantau.
- **Logo:** Wordmark teks murni `KosinAja` tanpa ikon buatan.

## Palet Warna (Terverifikasi WCAG AA pada Mode Siang & Malam)

### Mode Siang (Default)
- **Kanvas Utama (`--bg-canvas`):** `#FAF6F0` (Krem Linen Hangat)
- **Permukaan Kartu (`--bg-surface`):** `#FFFFFF` dan `#F2EAE0` (Plester Hangat)
- **Teks Utama (`--text-primary`):** `#1F1A17` (rasio 16.01:1 di atas `#FAF6F0`)
- **Teks Sekunder (`--text-secondary`):** `#4F433B` (rasio 8.87:1 di atas `#FAF6F0`, 8.02:1 di atas `#F2EAE0`)
- **Warna Inti Brand (`--brand-green`):** `#1E4635` (Hijau Teduh Halaman Kos, rasio 9.84:1 di atas `#FAF6F0`; teks putih di atas `#1E4635` rasio 10.59:1) dengan latar `#E6F0EB`
- **Satu Aksen Sengaja (`--accent-cta`):** `#B84324` (Terakota Genteng Kos, teks putih `#FFFFFF` rasio 5.43:1; hover `#99351A` rasio 7.30:1), khusus untuk tombol konsultasi WhatsApp utama
- **Garis Batas Kontrol (`--border-strong`):** `#78695B` (rasio 4.91:1 di atas `#FAF6F0`, melampaui batas 3:1 non-teks)

### Mode Malam
- **Kanvas Utama (`--bg-canvas`):** `#171412`
- **Permukaan Kartu (`--bg-surface`):** `#221D1A` dan `#2C2521`
- **Teks Utama (`--text-primary`):** `#F5EFE8` (rasio 16.06:1 di atas `#171412`)
- **Teks Sekunder (`--text-secondary`):** `#CFC3B6` (rasio 9.64:1 di atas `#221D1A`)
- **Warna Inti Brand (`--brand-green`):** `#8CD1AF` (rasio 9.42:1 di atas `#221D1A`)
- **Satu Aksen Sengaja (`--accent-cta`):** `#E86F4B` dengan teks gelap `#171412` (rasio 5.94:1)
- **Garis Batas Kontrol (`--border-strong`):** `#9E8E80` (rasio 5.27:1 di atas `#221D1A`)

## Tipografi & Skala Responsif
- **Tajuk (`Fraunces`):** Serif humanis hangat yang memberi kesan akrab dan terpercaya seperti panduan hunian, bukan layar korporat kaku.
- **Isi & Kontrol (`Plus Jakarta Sans`):** Sans-serif berdaya baca tinggi untuk layar ponsel perantau dengan `font-variant-numeric: tabular-nums` pada angka anggaran dan tanggal jatuh tempo.
- **Ukuran Fluid:** Menggunakan `clamp()` dengan 3 rentang tata letak (`<640px`, `640px-1023px`, `>=1024px`).

## Alasan Satu Baris untuk Setiap Keputusan Utama (R-31)
- **Warna:** Kombinasi krem linen, hijau halaman, dan aksen terakota menciptakan suasana kamar kos yang hangat dan menenangkan bagi perantau baru.
- **Tata Letak:** Urutan bagian mengikuti kekhawatiran nyata calon anak kos mulai dari ragu cari online, menjajal dashboard penghuni, membaca 4 agenda panduan gratis, menyusun kriteria kamar, hingga konsultasi ke WhatsApp.
- **Tipografi:** `Fraunces` menghadirkan karakter hunian yang ramah sementara `Plus Jakarta Sans` menjaga kejelasan bacaan tata tertib dan rincian fasilitas.
- **Spasi:** Kepadatan ruang dibedakan antara bagian naratif dan bagian alat bantu interaktif agar sesuai dengan dial RHYTHM 3.
- **Radius Sudut:** Tiga ukuran sudut tegas (`6px` untuk tombol dan label aturan, `12px` untuk kartu kamar, `16px` untuk panel utama) membedakan fungsi elemen tanpa bentuk pil seragam.
- **Bayangan:** Bayangan lembut hanya digunakan pada panel pratinjau dashboard penghuni dan kartu penutup utama untuk menandai titik interaksi.
- **Ikon:** Hanya memakai ikon fungsional yang berkaitan langsung dengan maknanya (matahari/bulan untuk mode tema, pintu/rumah untuk kamar kos, dan garis menu seluler).
