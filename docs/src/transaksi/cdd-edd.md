---
outline: deep
---

# Formulir CDD / EDD

Menu: dibuka dari ikon **Cetak CDD** atau **Cetak EDD** di **Transaksi → Daftar Transaksi** (judul halaman: **Formulir CDD** atau **Formulir EDD**)

Formulir data nasabah untuk satu transaksi, siap dicetak dan ditandatangani pelanggan. Formulir ini adalah bukti uji tuntas nasabah yang diminta regulator.

- **CDD** (*Customer Due Diligence*): identifikasi dan verifikasi identitas nasabah, untuk nasabah berisiko biasa.
- **EDD** (*Enhanced Due Diligence*): pemeriksaan lebih mendalam untuk nasabah berisiko tinggi. Biasanya perlu dokumen tambahan, misalnya bukti sumber dana dan tujuan penggunaan.

![Formulir CDD untuk transaksi pembelian](/cdd-edd-formulir.png)

## CDD atau EDD?

Aplikasi memilih jenis formulir dari data pelanggan, bukan dari nilai transaksi:

| Kondisi pelanggan | Formulir |
|---|---|
| Berstatus **PEP**, atau **Pekerjaan**-nya tergolong berisiko tinggi | **EDD** |
| Selain itu | **CDD** |

Label ikon di Daftar Transaksi sudah menunjukkan jenisnya: **Cetak CDD** atau **Cetak EDD**. Status PEP dan pekerjaan diisi di data pelanggan, lewat [Daftar Pelanggan](/pelanggan/daftar-pelanggan). Daftar pelanggan PEP bisa dilihat di [PEP](/pelanggan/skrining/pep).

Contoh formulir EDD:

![Contoh formulir EDD](/edd-preview.png)

## Isi formulir

| Bagian | Isi |
|---|---|
| **A. Informasi Nasabah** | Nama, jenis dan nomor identitas, alamat, jenis kelamin, serta jenis transaksi (pembelian atau penjualan). Diambil dari data pelanggan |
| **B. Informasi Beneficial Owner** | Diisi bila transaksi dilakukan untuk pihak lain. Bagian yang kosong diisi tangan saat dicetak |
| **Sumber Dana**, **Tujuan Transaksi** | Diambil dari isian di form transaksi |
| **C. Pernyataan dan Tanda Tangan** | Pernyataan nasabah bahwa informasinya benar, dengan kolom tanda tangan |

Kalau ada data pelanggan yang salah, perbaiki di [Daftar Pelanggan](/pelanggan/daftar-pelanggan), lalu buka formulirnya lagi.

Tabel di atas menjelaskan tata letak **Standar**. Perusahaan juga bisa memakai tata letak **Tabel Dua Kolom** (kolom Perorangan dan Perusahaan berdampingan, dengan warna dan catatan kaki sendiri) atau **Formulir Bagian A–E** (Data Nasabah, Informasi Keuangan atau Profil Risiko, Dokumen, Pernyataan Nasabah, dan Bagian Khusus untuk petugas). Tata letak ini diatur di [Pengaturan Dokumen](/pengaturan/pengaturan-dokumen#formulir-cdd-edd).

Perusahaan yang sudah punya formulir sendiri di Word bisa memakai **Template Word milik sendiri** (lihat [Pengaturan Dokumen](/pengaturan/pengaturan-dokumen#template-word-milik-sendiri)). Halaman formulir lalu menampilkan tabel **Data**, **Penanda**, dan **Isi** sebagai ganti pratinjau, supaya Anda bisa memeriksa data yang akan diisikan.

### Mengubah alamat di formulir

Kotak **Alamat pada formulir** di atas pratinjau sudah terisi alamat pelanggan. Ubah isinya bila alamat yang harus tercetak berbeda, misalnya alamat domisili yang tidak sama dengan alamat di identitas. Klik **Terapkan** untuk melihatnya di pratinjau, atau **Kembalikan** untuk kembali ke alamat pelanggan.

- Perubahan ini hanya berlaku untuk cetakan tersebut. Data pelanggan tidak ikut berubah.
- Kosongkan kotaknya bila alamat ingin ditulis tangan.
- Kalau **Alamat** dicentang di **Kosongkan untuk Diisi Tangan** pada [Pengaturan Dokumen](/pengaturan/pengaturan-dokumen#formulir-cdd-edd), kotak ini tidak muncul dan alamat selalu dicetak kosong.

## Mencetak atau mengunduh

1. Di **Transaksi → Daftar Transaksi**, klik ikon **Cetak CDD** atau **Cetak EDD** pada baris faktur.
2. Bila perlu, ubah **Alamat pada formulir** (lihat [di atas](#mengubah-alamat-di-formulir)).
3. Klik **Print** untuk mencetak, atau **Download** untuk mengunduh PDF. Alamat yang tercetak adalah isi kotak alamat saat itu.
   Dengan template Word, tombolnya hanya **Unduh Word**. Buka berkas yang terunduh di Microsoft Word, lalu cetak dari sana.
4. Minta pelanggan menandatangani formulir, lalu arsipkan bersama salinan identitasnya.

Ikon ini hanya ada untuk faktur yang tidak batal dengan pelanggan Retail, Corporate, Money Changer, atau Bank.

## Terkait

- [Alur Kerja Kasir](/alur-kerja/kasir#formulir-cdd-edd)
- [Daftar Transaksi](/transaksi/daftar-transaksi)
- [PEP](/pelanggan/skrining/pep)
