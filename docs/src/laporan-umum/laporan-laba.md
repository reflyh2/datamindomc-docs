---
outline: deep
---

# Laba Transaksi

Menu: **Operasional → Laba Transaksi**

Laba dari transaksi valas per cabang, per valas, atau per teller. Perusahaan yang memakai laba HPP juga bisa melihat dari stok mana harga pokok itu berasal. Biasa dipakai pemilik dan supervisor untuk melihat cabang, mata uang, atau kasir mana yang menghasilkan laba.

## Isi halaman

Filter dan tombolnya sama dengan [Laporan Transaksi](/laporan-umum/laporan-transaksi#isi-halaman): **Periode** dengan tombol **‹ ›**, **Cabang**, **Terapkan**, **Atur ulang**, dan **Ekspor**.

| Tab | Isi | Filter tambahan | Ekspor |
|---|---|---|---|
| **Per Cabang** | Per cabang: pembelian dan penjualan dalam **IDR**, **Setara USD**, jumlah **Faktur**, dan laba. Bila perusahaan punya beberapa area, cabang dikelompokkan per area beserta subtotalnya | – | Excel, Cetak |
| **Per Valas** | Per mata uang: **Qty beli**, **Beli IDR**, **Qty jual**, **Jual IDR**, dan laba. Bila beberapa cabang dipilih, setiap cabang punya kolomnya sendiri ditambah kolom **Total** | **Tampilkan pecahan** untuk memecah per pecahan (misalnya USD 100 dan USD 50) | Excel, Cetak |
| **Per Teller** | Per teller: pembelian dan penjualan (IDR dan jumlah faktur), laba, dan **Porsi laba**. Kotak ringkasan menampilkan **Teller aktif** dan **Laba tertinggi** | – | Excel |
| **Lapisan HPP** | Sisa stok per valas beserta harga pokoknya, pergerakan kurs pokok, dan HPP setiap penjualan. Hanya untuk perusahaan dengan laba HPP. Lihat [Melihat lapisan HPP](#melihat-lapisan-hpp) | **Valas rincian**. Hanya satu cabang | – |

Laba yang negatif ditulis merah dalam tanda kurung, misalnya **(40.336.000,00)**.

## Cara laba dihitung

Judul kolom menunjukkan cara yang dipakai perusahaan Anda:

| Judul kolom | Rumus | Keterangan di layar |
|---|---|---|
| **Laba** | Penjualan IDR dikurangi pembelian IDR pada periode itu | *jual IDR dikurangi beli IDR* |
| **Laba (HPP)** | Pendapatan penjualan dikurangi harga pokok valas yang terjual | *pendapatan dikurangi HPP* |

Dengan **Laba**, periode yang lebih banyak membeli daripada menjual akan tampak rugi walaupun valasnya masih di stok. Untuk menilai stok yang masih ada, lihat tab **Mutasi Stok** di [Laporan Transaksi](/laporan-umum/laporan-transaksi).

## Melihat laba per teller

1. Buka tab **Per Teller**.
2. Pilih **Periode** dan **Cabang**, lalu klik **Terapkan**.

Baris keterangan menyebutkan siapa yang dianggap teller:

- *teller = pembuat transaksi*: pengguna yang membuat faktur.
- *teller = teller di faktur*: teller yang dipilih di form transaksi. Ini berlaku bila perusahaan memakai pilihan teller manual. Faktur tanpa teller dihitung ke pembuatnya.

Jumlah laba semua teller sama dengan total laba di tab **Per Cabang** untuk periode dan cabang yang sama.

## Melihat lapisan HPP

Tab **Lapisan HPP** menunjukkan dari pembelian mana harga pokok sebuah penjualan diambil.

1. Buka tab **Lapisan HPP**.
2. Pilih **Periode**, **Cabang**, dan **Valas rincian**, lalu klik **Terapkan**.

Isi halaman:

- **Kotak ringkasan**: **Nilai pokok sisa stok**, jumlah **Lapisan tersisa**, **Potensi laba sisa stok**, dan **Metode HPP** perusahaan.
- **Sisa Lapisan per Valas**: grafik satu batang per valas. Pada metode **FIFO**, setiap potongan batang adalah satu pembelian yang belum habis terjual, dan potongan paling kiri yang tertua akan terjual lebih dulu. Arahkan kursor ke potongan untuk melihat fakturnya. Pada metode **Rata-Rata Tertimbang** setiap valas hanya satu kolam. Klik batang untuk membuka rincian valas itu.
- **Rincian**: stok awal periode, jumlah penjualan, HPP, dan **Laba (HPP)** untuk valas yang dipilih. Di bawahnya ada:
  - **Pergerakan kurs pokok dan stok**: kurs pokok dibandingkan dengan kurs beli dan kurs jual setiap transaksi, serta stok sesudah tiap mutasi.
  - **Sisa lapisan** (FIFO): pembelian yang masih tersisa, dengan qty awal dan qty sisanya.
  - **HPP per penjualan**: kurs jual, kurs pokok, HPP, dan laba setiap faktur. Pada FIFO, klik nomor faktur untuk melihat lapisan pembelian yang terpakai. Tabel menampilkan 25 penjualan terbaru; klik **Tampilkan semua** untuk sisanya.

Total HPP di tab ini sama dengan tab **Per Valas** untuk cabang, valas, dan periode yang sama.

**Potensi laba sisa stok** memakai kurs jual yang berlaku saat ini, juga ketika Anda melihat periode lampau. Valas tanpa kurs jual ditandai **—**. Bila muncul peringatan *terjual tanpa stok yang tercatat*, ada penjualan yang melebihi stok, dan HPP bagian itu dihitung 0. Periksa pembelian atau stok awal valas tersebut.

## Aturan

- **Hanya faktur lunas.** Faktur belum dibayar, menunggu, dan batal tidak dihitung. **Per Cabang** dan **Per Teller** juga tidak menghitung transaksi stok awal. **Per Valas** tidak menghitung transaksi antarcabang.
- **Tab Lapisan HPP** hanya muncul bila perusahaan memakai laba HPP, bagi pengguna yang boleh membuka tab **Per Cabang**.
- **Tab Per Teller** hanya muncul bagi pengguna yang punya izin laba per teller. Atur di **Staff → Pengguna & Jabatan**.
- **Ekspor mengikuti layar.** Excel dan cetakan memakai filter yang sedang tampil, termasuk **Tampilkan pecahan**.

## Terkait

- [Laporan Transaksi](/laporan-umum/laporan-transaksi)
- [Laporan Keuangan](/keuangan/laporan-keuangan)
