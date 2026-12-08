---
outline: deep
---

# Saldo Awal

Menu: **Pengaturan → Saldo Awal**

Tempat mengisi saldo awal cabang ketika mulai memakai ValasPro. Ada dua tab:

- **Stok Valas** untuk isi brankas valas.
- **Kas & Bank** untuk uang tunai IDR dan saldo rekening bank.

Keduanya dicatat sebagai setoran modal, jadi tidak perlu membuat jurnal atau transaksi pembelian sendiri.

Saldo awal selalu dicatat di **cabang yang sedang aktif**, yang namanya tertulis di kalimat pembuka halaman. Untuk mengisi cabang lain, pakai [Pindah Cabang](/pengaturan/pindah-cabang) dulu.

::: tip Kapan dikerjakan
Kerjakan setelah valas terdaftar di **Master → Pecahan Valas**, kurs pertama sudah terbit, dan akun kas/bank sudah ada di **Keuangan → Daftar Akun**. Selesaikan sebelum transaksi pelanggan pertama, dan pakai tanggal yang sama untuk kedua tab.
:::

## Stok Valas

1. Buka **Pengaturan → Saldo Awal**. Tab **Stok Valas** terbuka.
2. Isi **Tanggal**, yaitu tanggal mulai memakai ValasPro. Tanggal tidak boleh melewati hari ini.
3. **Lawan akun Modal** sudah terisi akun **Modal**. Ganti bila modal dicatat di akun Ekuitas lain.
4. **Catatan** boleh dikosongkan. Bawaannya *Saldo awal valas*.
5. Di tabel, isi **Qty** setiap pecahan yang ada di brankas. Pecahan yang qty-nya kosong diabaikan.
6. **Kurs beli** sudah terisi dari kurs beli cabang ini. Ganti dengan kurs perolehan yang sebenarnya bila berbeda.
7. Periksa **Subtotal (Rp)** dan baris **Total**, lalu klik **Simpan saldo awal valas** dan **Simpan** di pertanyaan konfirmasi.

Muncul pesan *"Saldo awal tersimpan sebagai faktur …"*. Stok valas cabang langsung bertambah.

::: warning Kurs beli menentukan laba
Kurs yang Anda isi menjadi harga pokok stok tersebut. Pada metode **HPP**, laba setiap penjualan dihitung dari harga ini. Kurs yang terlalu rendah membuat laba penjualan pertama terlihat terlalu besar, dan sebaliknya.
:::

## Kas & Bank

1. Klik tab **Kas & Bank**.
2. Isi **Tanggal**, **Lawan akun Modal**, dan **Catatan** seperti di tab Stok Valas.
3. Isi **Saldo (Rp)** setiap akun kas dan rekening bank, sesuai uang di brankas atau rekening koran pada tanggal itu. Akun yang kosong diabaikan.
4. Klik **Simpan saldo awal kas & bank**, lalu **Simpan**.

Muncul pesan *"Saldo awal kas & bank tersimpan sebagai jurnal SA/…"*.

Akun **Kas Valas** sengaja tidak ada di daftar, karena saldonya terisi dari tab Stok Valas. Rekening yang belum punya akun ditambahkan dulu di [Daftar Akun](/keuangan/daftar-akun#menambah-akun) dengan kategori **Kas & Bank**.

## Riwayat dan membatalkan

Tabel **Riwayat saldo awal cabang ini** memuat saldo awal yang masih berlaku: faktur stok valas dan jurnal kas & bank.

Untuk memperbaiki salah input:

1. Klik **Batalkan** di barisnya, lalu **Batalkan saldo awal** di pertanyaan konfirmasi.
2. Isi ulang dengan nilai yang benar.

Akibat pembatalan:

- **Stok valas.** Pembayaran faktur di-reset, lalu fakturnya dibatalkan. Stok dan jurnalnya ikut hilang. Faktur tetap terlihat di [Transaksi Batal](/transaksi/transaksi-batal).
- **Kas & bank.** Jurnalnya dihapus.

Di mode HPP, membatalkan stok valas yang sudah ikut terjual biasanya ditolak karena penjualannya jadi kekurangan stok. Untuk membetulkan kurs, jumlah, valas, atau tanggal faktur stok valas seperti itu, pakai [Koreksi faktur](/transaksi/daftar-transaksi#mengoreksi-faktur-beli-yang-sudah-lunas-mode-hpp) di Daftar Transaksi. Faktur dibayar ulang dari akun Modal yang Anda pilih.

::: warning Mengisi lagi berarti menambah
Menyimpan saldo awal kedua kalinya **menambah** saldo, tidak menggantinya. Halaman akan mengingatkan *"Cabang ini sudah punya … saldo awal aktif"*. Batalkan entri yang salah dulu, baru isi lagi.
:::

Jurnal kas & bank bernomor **SA/** tampil di [Jurnal](/keuangan/jurnal) dengan jenis **Saldo Awal**, tetapi hanya bisa dibatalkan dari halaman ini.

## Aturan

- **Boleh diisi walau cabang sudah bertransaksi.** Halaman memperingatkan *"Cabang ini sudah punya … transaksi"*, karena saldo awal yang diisi belakangan mengubah stok, HPP dan laporan sejak tanggal yang dipilih.
- **Tanggal yang sudah ditutup buku ditolak**, baik untuk mengisi maupun membatalkan. Ini berlaku untuk tutup buku bulanan, penutupan tahunan, dan Rekonsiliasi Harian.
- Setiap pengisian dan pembatalan tercatat di [Log Aktivitas](/staff/log-aktivitas) dengan modul **Saldo Awal**.

## Pengaruh ke laporan

| Laporan | Pengaruh |
|---|---|
| **Neraca** | Kas Valas, kas IDR dan bank bertambah. Modal bertambah sebesar totalnya |
| **PPATK (LTKT)**, **Laporan KUPVA** | Faktur stok awal tidak dihitung |
| **Laporan Laba** | Saldo awal tidak menghasilkan laba. Laba baru muncul saat valasnya dijual |

## Hak akses

Menu ini hanya tampil bagi jabatan yang punya akses **Saldo Awal**. Awalnya hanya Super Admin. Berikan ke jabatan lain di [Daftar Akses](/staff/daftar-akses) bila perlu.

## Terkait

- [Mengisi Saldo Awal Valas, Kas dan Bank](/alur-kerja/saldo-awal): cara manual lewat jurnal dan transaksi
- [Pindah Cabang](/pengaturan/pindah-cabang)
- [Daftar Akun](/keuangan/daftar-akun)
- [Stok Valas](/inventori/stok-valas)
