---
outline: deep
---

# Master Risiko

Menu: **Eksternal → Lainnya → Master Risiko** (judul halaman: **Master Tingkat Risiko**)

Daftar tingkat risiko untuk **pekerjaan**, **kewarganegaraan**, **kabupaten/kota**, dan **mata uang**. Angka ini menjadi dasar skor pada [Matriks Resiko](/pelanggan/skrining/tingkat-resiko) dan menentukan pelanggan mana yang wajib mengisi [Formulir CDD / EDD](/transaksi/cdd-edd).

## Cara kerjanya

Setiap isian diberi satu tingkat, dan tingkat itu menjadi skor:

| Tingkat | Skor |
|---|---|
| **Tinggi** | 3 |
| **Menengah** | 2 |
| **Rendah** | 1 |

Skor ini mengisi empat dari enam parameter penilaian risiko pelanggan:

| Tab | Parameter di Matriks Resiko |
|---|---|
| **Pekerjaan** | **PEP** (bersama status PEP pelanggan) |
| **Kewarganegaraan** | **NEG** |
| **Kabupaten/Kota** | **KOTA**, yaitu kabupaten/kota cabang tempat transaksi terjadi |
| **Mata Uang** | **VALAS**, yaitu mata uang yang ditransaksikan pelanggan bulan itu. Bila lebih dari satu, dipakai yang tertinggi. |

Dua parameter lainnya (nominal dan frekuensi) dihitung otomatis dan tidak diatur di sini.

## Nilai bawaan

Tingkat bawaan pekerjaan, kabupaten/kota, dan mata uang mengikuti hasil penilaian risiko sektoral TPPU dan TPPT Bank Indonesia untuk KUPVA Bukan Bank. Bila suatu profil atau wilayah dinilai berbeda pada TPPU dan TPPT, yang dipakai tingkat yang lebih tinggi.

- **Pekerjaan.** Tinggi: Karyawan Swasta, Wiraswasta, Pedagang, Perdagangan, dan pejabat negara (misalnya Anggota DPR-RI, Gubernur, Bupati). Menengah: TNI, Polri, PNS, Karyawan BUMN/BUMD, Pensiunan, Pegawai Bank/Money Changer, dan Mengurus Rumah Tangga. Pekerjaan lain Rendah.
- **Kabupaten/Kota.** Penilaian BI berlaku per provinsi, jadi seluruh kabupaten/kota di provinsi itu mendapat tingkat yang sama. Tinggi: DKI Jakarta dan Kepulauan Riau. Menengah: Jawa Barat, Banten, Jawa Timur, Sumatera Utara, dan Papua. Provinsi lain Rendah.
- **Mata Uang.** Tinggi: SGD dan USD. Menengah: EUR, AUD, dan MYR. Mata uang lain Rendah.

Kewarganegaraan mengikuti daftar negara berisiko tinggi FATF.

## Melihat daftar

1. Buka **Eksternal → Lainnya → Master Risiko**.
2. Pilih tab **Pekerjaan**, **Kewarganegaraan**, **Kabupaten/Kota**, atau **Mata Uang**.
3. Ketik di kolom **Cari …** untuk mencari satu isian.
4. Klik **Semua**, **Tinggi**, **Menengah**, atau **Rendah** untuk menyaring. Angka di tombol adalah jumlah isian pada tingkat itu.

Jabatan yang bukan Super Admin hanya melihat tabel, tanpa pilihan untuk mengubah.

## Mengubah tingkat

Hanya **Super Admin** yang bisa mengubah. Yang lain mendapat pesan akses ditolak bila memaksa.

1. Di tab yang dituju, ubah **Tingkat Risiko** pada baris yang perlu. Perubahan baru tersimpan setelah langkah 2.
2. Klik **Simpan [nama tab]**, misalnya **Simpan Pekerjaan**.

Muncul pesan seperti *"Pekerjaan: 3 tingkat risiko diperbarui."* Setiap tab disimpan sendiri, jadi simpan satu tab dulu sebelum pindah ke tab lain. Perubahan di tab yang belum disimpan tidak ikut terkirim.

Bila tidak ada yang berubah, jumlah yang diperbarui adalah 0. Setiap perubahan tercatat di [Log Aktivitas](/staff/log-aktivitas) lengkap dengan tingkat lama dan barunya.

::: warning Berlaku untuk seluruh pengguna ValasPro
Daftar pekerjaan, kewarganegaraan, kabupaten/kota, dan mata uang dipakai bersama oleh semua perusahaan di ValasPro. Mengubah tingkat di sini mengubah penilaian **Nasabah Beresiko** dan pemicu formulir EDD untuk semuanya, bukan hanya perusahaan Anda. Ubah dengan hati-hati dan hanya bila kebijakan risiko Anda memang berubah.
:::

## Aturan

- **Hanya mengubah skor ke depan.** Penilaian yang tampil mengikuti tingkat saat ini, jadi bulan lalu pun ikut berubah bila dilihat ulang.
- **Tidak ada penambahan atau penghapusan isian.** Daftar pekerjaan, negara, kabupaten/kota, dan mata uang sudah tersedia. Yang diatur hanya tingkatnya.
- Menu ini muncul bagi jabatan yang punya akses menu Master Risiko. Atur di [Daftar Akses](/staff/daftar-akses).

## Terkait

- [Matriks Resiko](/pelanggan/skrining/tingkat-resiko): hasil penilaian per pelanggan
- [Formulir CDD / EDD](/transaksi/cdd-edd)
- [PEP](/pelanggan/skrining/pep)
- [Alur Kerja Kepatuhan](/alur-kerja/kepatuhan)
