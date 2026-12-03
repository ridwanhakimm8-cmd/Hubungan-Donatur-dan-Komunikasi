# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## Subsistem Hubungan Donatur dan Komunikasi
**Baitulmal Tazkia (BMTZ)** — Kelompok 11 — Klaster Relasi dan Transparansi

- **Acuan rekayasa kebutuhan:** ISO/IEC/IEEE 29148:2018
- **Versi dokumen:** 0.1 (Draf untuk validasi klien)
- **Tanggal:** 21 Oktober 2026
- **Status:** BELUM DISETUJUI / BELUM BASELINE

> Dokumen kerja berdasarkan WORKBOOK PROYEK “Hubungan Donatur dan Komunikasi”. Seluruh dugaan awal harus dikonfirmasi dengan klien sebelum sign-off.

---

## Daftar Isi (Contents)
- [Kontrol Dokumen](#kontrol-dokumen)
- [Riwayat Perubahan](#riwayat-perubahan)
- [Persetujuan Dokumen](#persetujuan-dokumen)
- [1. Pendahuluan](#1-pendahuluan)
  - [1.1 Tujuan Dokumen](#11-tujuan-dokumen)
  - [1.2 Ruang Lingkup Produk](#12-ruang-lingkup-produk)
  - [1.3 Tujuan Bisnis](#13-tujuan-bisnis)
  - [1.4 Konvensi Penulisan](#14-konvensi-penulisan)
  - [1.5 Referensi](#15-referensi)
  - [1.6 Definisi dan Singkatan](#16-definisi-dan-singkatan)
- [2. Deskripsi Umum](#2-deskripsi-umum)
  - [2.1 Perspektif Produk](#21-perspektif-produk)
  - [2.2 Fungsi Produk pada Tingkat Tinggi](#22-fungsi-produk-pada-tingkat-tinggi)
  - [2.3 Kelas Pengguna dan Karakteristik](#23-kelas-pengguna-dan-karakteristik)
  - [2.4 Lingkungan Operasional](#24-lingkungan-operasional)
  - [2.5 Batasan Desain dan Implementasi](#25-batasan-desain-dan-implementasi)
  - [2.6 Asumsi dan Ketergantungan](#26-asumsi-dan-ketergantungan)
- [3. Lingkup dan Batas Sistem](#3-lingkup-dan-batas-sistem)
  - [3.1 Termasuk dalam Lingkup](#31-termasuk-dalam-lingkup)
  - [3.2 Tidak Termasuk dalam Lingkup](#32-tidak-termasuk-dalam-lingkup)
  - [3.3 Pertanyaan Terbuka yang Harus Diputuskan](#33-pertanyaan-terbuka-yang-harus-diputuskan)
- [4. Model Proses Bisnis](#4-model-proses-bisnis)
  - [4.1 Proses Berjalan (As-Is) — Hipotesis Awal](#41-proses-berjalan-as-is--hipotesis-awal)
  - [4.2 Proses Usulan (To-Be) — Alur Utama](#42-proses-usulan-to-be--alur-utama)
  - [4.3 Proses Usulan Penanganan Keluhan](#43-proses-usulan-penanganan-keluhan)
  - [4.4 Aturan Bisnis](#44-aturan-bisnis)
- [5. Kebutuhan Fungsional per Modul](#5-kebutuhan-fungsional-per-modul)
  - [MOD-01 — Riwayat Komunikasi Donatur](#mod-01--riwayat-komunikasi-donatur)
  - [MOD-02 — Pengelolaan Pertanyaan dan Keluhan](#mod-02--pengelolaan-pertanyaan-dan-keluhan)
  - [MOD-03 — Preferensi dan Berhenti Menerima Kabar](#mod-03--preferensi-dan-berhenti-menerima-kabar)
  - [MOD-04 — Penyusunan dan Pengiriman Kabar Penggunaan Dana](#mod-04--penyusunan-dan-pengiriman-kabar-penggunaan-dana)
  - [MOD-05 — Pengiriman Bukti Donasi dan Rekapitulasi Tahunan](#mod-05--pengiriman-bukti-donasi-dan-rekapitulasi-tahunan)
  - [MOD-06 — Antrean, Status, dan Pemulihan Pengiriman](#mod-06--antrean-status-dan-pemulihan-pengiriman)
  - [MOD-07 — Laporan dan Pemantauan Operasional](#mod-07--laporan-dan-pemantauan-operasional)
  - [MOD-08 — Pengguna, Hak Akses, dan Audit](#mod-08--pengguna-hak-akses-dan-audit)
- [6. Kebutuhan Antarmuka Eksternal](#6-kebutuhan-antarmuka-eksternal)
  - [6.1 Antarmuka Perangkat Lunak / API](#61-antarmuka-perangkat-lunak--api)
  - [6.2 Antarmuka Pengguna](#62-antarmuka-pengguna)
  - [6.3 Antarmuka Komunikasi](#63-antarmuka-komunikasi)
  - [6.4 Format dan Validasi Data](#64-format-dan-validasi-data)
- [7. Kebutuhan Nonfungsional](#7-kebutuhan-nonfungsional)
- [8. Use Case](#8-use-case)
  - [8.1 Daftar Use Case](#81-daftar-use-case)
  - [8.2 Use Case Rinci UC-06 — Mengirim Kabar Kampanye](#82-use-case-rinci-uc-06--mengirim-kabar-kampanye)
  - [8.3 Use Case Rinci UC-02 — Menangani Keluhan](#83-use-case-rinci-uc-02--menangani-keluhan)
- [9. Data dan Informasi yang Dikelola](#9-data-dan-informasi-yang-dikelola)
  - [9.1 Entitas Konseptual](#91-entitas-konseptual)
  - [9.2 Kualitas dan Privasi Data](#92-kualitas-dan-privasi-data)
- [10. Kriteria Penerimaan Sistem](#10-kriteria-penerimaan-sistem)
- [11. Matriks Keterlacakan Kebutuhan (RTM) — Draf](#11-matriks-keterlacakan-kebutuhan-rtm--draf)
- [12. Risiko dan Mitigasi Awal](#12-risiko-dan-mitigasi-awal)
- [13. Operasional, Deployment, dan Dukungan](#13-operasional-deployment-dan-dukungan)
- [14. Verifikasi, Validasi, dan Pengelolaan Perubahan](#14-verifikasi-validasi-dan-pengelolaan-perubahan)
- [15. Lampiran A — Daftar Fungsi per Modul (Ringkasan)](#15-lampiran-a--daftar-fungsi-per-modul-ringkasan)
- [Lampiran B — Checklist Validasi dengan Klien](#lampiran-b--checklist-validasi-dengan-klien)
- [Lampiran C — Catatan Kepatuhan dan Penggunaan Dokumen](#lampiran-c--catatan-kepatuhan-dan-penggunaan-dokumen)
- [Lampiran D — Data Dictionary](#lampiran-d--data-dictionary)

---

## Kontrol Dokumen

| Atribut | Nilai |
| :--- | :--- |
| **Nama dokumen** | SRS — Subsistem Hubungan Donatur dan Komunikasi |
| **Organisasi / klien** | Baitulmal Tazkia (BMTZ) |
| **Tim** | Kelompok 11 — Hubungan Donatur dan Komunikasi |
| **Standar acuan** | ISO/IEC/IEEE 29148:2018 (rekayasa kebutuhan) |
| **Versi / status** | 0.1 — Draf untuk review; belum mendapat sign-off |
| **Pemilik dokumen** | Kelompok 11 (nama anggota diisi tim) |
| **Pemilik kebutuhan / narasumber** | Diisi setelah stakeholder dan narasumber dikonfirmasi |
| **Tanggal** | 21 Oktober 2026 |
| **Klasifikasi** | Dokumen proyek; jangan memuat data pribadi atau kredensial produksi |

## Riwayat Perubahan

| Versi | Tanggal | Penulis | Ringkasan perubahan | Status |
| :--- | :--- | :--- | :--- | :--- |
| 0.1 | 21-10-2026 | Kelompok 11 | Draf awal berdasarkan workbook; kebutuhan perlu divalidasi | Draf |

## Persetujuan Dokumen

| Peran | Nama | Keputusan | Tanggal / tanda tangan |
| :--- | :--- | :--- | :--- |
| Perwakilan klien / narasumber | [Belum diisi] | Setuju / revisi / ditolak | [Belum diisi] |
| Dosen / reviewer | [Belum diisi] | Setuju / revisi / ditolak | [Belum diisi] |
| Ketua kelompok | [Belum diisi] | Draf diajukan | [Belum diisi] |

---

## 1. Pendahuluan

### 1.1 Tujuan Dokumen
Dokumen ini menetapkan kebutuhan perangkat lunak untuk subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia. SRS menjadi acuan bersama bagi klien, analis, perancang, pengembang, penguji, dan tim operasional dalam memahami ruang lingkup, fungsi, batasan, kualitas, antarmuka, serta cara verifikasi sistem.

### 1.2 Ruang Lingkup Produk
Subsistem direncanakan menggantikan layanan pihak ketiga yang alur kerjanya belum dapat disesuaikan dengan proses BMTZ. Fokusnya adalah riwayat percakapan donatur, pengiriman bukti donasi dan rekapitulasi tahunan, penyampaian kabar penggunaan dana per kampanye, pengelolaan preferensi komunikasi termasuk berhenti berlangganan, serta pencatatan pertanyaan/keluhan sampai penyelesaiannya.

### 1.3 Tujuan Bisnis
- Menyatukan riwayat interaksi donatur agar petugas berikutnya memahami konteks komunikasi sebelumnya.
- Mengirim informasi yang relevan kepada donatur sesuai kampanye dan preferensi komunikasi mereka.
- Menghormati permintaan donatur untuk berhenti menerima jenis kabar tertentu.
- Mengurangi risiko pesan ganda ketika pengiriman massal mengalami kegagalan sebagian.
- Mencatat keluhan dan pertanyaan beserta petugas penanggung jawab serta status penyelesaiannya.
- Mendukung pengiriman bukti donasi dan rekapitulasi tahunan berdasarkan data yang disediakan subsistem terkait.

### 1.4 Konvensi Penulisan
Setiap kebutuhan memiliki ID unik. Kata “harus” menunjukkan kebutuhan wajib pada rancangan awal; kata “perlu dikonfirmasi” menunjukkan keputusan yang belum dapat dianggap final. Prioritas awal: Must (M), Should (S), Could (C). Prioritas akan dikunci setelah wawancara dan review klien.

### 1.5 Referensi
- WORKBOOK PROYEK: Hubungan Donatur dan Komunikasi, Kelompok 11 — Baitulmal Tazkia, Gasal 2026/2027, khususnya Bab 2–5 dan pekerjaan per pertemuan.
- ISO/IEC/IEEE 29148:2018, Systems and software engineering — Life cycle processes — Requirements engineering.
- Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (rujukan konteks perlindungan data; penerapan perlu dikaji oleh pihak berwenang).

### 1.6 Definisi dan Singkatan

| Istilah | Definisi |
| :--- | :--- |
| **BMTZ** | Baitulmal Tazkia. |
| **Donatur** | Pihak yang memberikan donasi atau tercatat terkait pemberian donasi. |
| **Kampanye** | Program penggalangan dana yang menjadi konteks donasi dan kabar lanjutan. |
| **Preferensi komunikasi** | Pilihan donatur tentang jenis kabar/komunikasi yang ingin diterima. |
| **Opt-out / berhenti menerima kabar** | Permintaan donatur agar jenis komunikasi tertentu tidak dikirim lagi. |
| **Antrean pengiriman** | Daftar pekerjaan pengiriman yang diproses bertahap agar kegagalan dapat dilanjutkan. |
| **Idempotensi** | Mekanisme agar pengulangan operasi tidak menghasilkan pengiriman duplikat. |
| **API** | Application Programming Interface; kontrak pertukaran data antarsubsistem. |
| **RTM** | Requirements Traceability Matrix; matriks keterlacakan kebutuhan. |
| **UAT** | User Acceptance Testing; pengujian penerimaan oleh pengguna/klien. |

---

## 2. Deskripsi Umum

### 2.1 Perspektif Produk
Subsistem ini adalah aplikasi mandiri yang memiliki penyimpanan dan deployment sendiri sesuai workbook. Subsistem berinteraksi dengan subsistem hulu dan hilir melalui kontrak API. Data donatur dan riwayat pemberian dikelola oleh kelompok Penerimaan Donasi dan Akun Donatur; daftar donatur per kampanye berasal dari Manajemen Kampanye Penghimpunan; status kesediaan donasi berulang berasal dari Donasi Berulang dan Kanal Pembayaran Digital; angka penggunaan dana berasal dari Pelaporan Publik dan Transparansi Dana.

### 2.2 Fungsi Produk pada Tingkat Tinggi
- Mencatat dan menelusuri riwayat komunikasi per donatur.
- Mengelola pertanyaan dan keluhan sampai status selesai.
- Mengelola preferensi jenis kabar dan permintaan berhenti menerima kabar.
- Menyusun dan mengirim kabar penggunaan dana berdasarkan kampanye yang diikuti.
- Mengirim bukti donasi dan rekapitulasi tahunan melalui kanal yang disepakati.
- Memproses pengiriman massal melalui antrean dengan status per penerima.
- Menyediakan laporan status pengiriman, aktivitas komunikasi, dan keluhan.

### 2.3 Kelas Pengguna dan Karakteristik

| Pengguna / aktor | Tanggung jawab utama | Hak akses awal (perlu validasi) |
| :--- | :--- | :--- |
| **Petugas layanan donatur** | Mencatat percakapan, menangani pertanyaan/keluhan, melihat riwayat | Membaca riwayat yang diizinkan; membuat catatan; memperbarui tiket sesuai penugasan |
| **Penyusun komunikasi** | Menyusun kabar, memilih kampanye dan kelompok penerima | Membuat draf pesan dan melihat status draf |
| **Penyetuju / supervisor** | Memeriksa naskah dan kampanye penerima jika proses persetujuan diwajibkan | Menyetujui, meminta revisi, atau menolak pengiriman |
| **Administrator sistem** | Mengelola akun, peran, konfigurasi dan pemantauan | Akses administratif sesuai kebijakan; akses data dibatasi seperlunya |
| **Pimpinan / pelapor** | Memantau indikator dan laporan | Membaca laporan agregat sesuai kewenangan |
| **Donatur** | Menerima informasi dan menyampaikan pilihan/pertanyaan | Interaksi melalui kanal yang disediakan; akses akun mandiri belum diasumsikan |

### 2.4 Lingkungan Operasional
Platform, sistem operasi, penyedia email/pesan, penyedia hosting, dan stack teknologi belum ditetapkan dalam SRS ini. Tim perlu menetapkannya dalam dokumen rancangan/ADR setelah memvalidasi kebutuhan, kontrak API, keamanan, serta ketersediaan layanan pihak ketiga.

### 2.5 Batasan Desain dan Implementasi
- Setiap kelompok mengerjakan satu subsistem utuh dengan database, aplikasi, dan deployment sendiri sesuai workbook.
- Subsistem hilir mengakses data subsistem lain melalui kontrak API; tidak menggunakan foreign key yang melintasi batas subsistem.
- Pengiriman pesan massal harus diproses melalui antrean, bukan hanya tindakan sinkron dari tombol pengguna.
- Status pesan dicatat per penerima: menunggu, terkirim, gagal, atau dibatalkan.
- Pilihan berhenti menerima kabar diperiksa kembali pada saat pengiriman, bukan hanya ketika daftar penerima dibuat.
- Kredensial produksi tidak boleh disimpan di repository. Hingga dokumen pemrosesan data dan perjanjian kerahasiaan ditandatangani, gunakan data sintetis.

### 2.6 Asumsi dan Ketergantungan

| ID | Asumsi / ketergantungan | Status / tindakan |
| :--- | :--- | :--- |
| **ASM-01** | API identitas dan riwayat pemberian tersedia dari kelompok Penerimaan Donasi dan Akun Donatur. | Konfirmasi kontrak, field, autentikasi, dan lingkungan uji. |
| **ASM-02** | API daftar donatur per kampanye tersedia dari Manajemen Kampanye Penghimpunan. | Konfirmasi filter kampanye dan paginasi. |
| **ASM-03** | API status kesediaan donasi berulang tersedia dari kelompok Donasi Berulang dan Kanal Pembayaran Digital. | Konfirmasi makna status dan waktu pembaruan. |
| **ASM-04** | Angka penggunaan dana berasal dari Pelaporan Publik dan Transparansi Dana. | Konfirmasi periode, definisi angka, dan status publikasi. |
| **ASM-05** | Email dan kanal pesan yang digunakan belum dipastikan. | Wawancara klien dan kaji provider, biaya, batas kirim, serta persetujuan. |
| **ASM-06** | Donatur anonim dan preferensi menerima kabar merupakan dua atribut yang berbeda. | Validasi aturan bisnis dengan klien. |
| **ASM-07** | Aturan persetujuan naskah sebelum pengiriman belum dipastikan. | Klien menentukan peran, kondisi, dan alur persetujuan. |

---

## 3. Lingkup dan Batas Sistem

### 3.1 Termasuk dalam Lingkup
- Riwayat percakapan/interaksi per donatur, dengan kanal, waktu, ringkasan, dan petugas.
- Pengiriman bukti donasi dan rekapitulasi tahunan melalui email dan pesan sesuai kanal yang disepakati.
- Pengiriman kabar penggunaan dana kepada donatur menurut kampanye yang diikuti.
- Pengelolaan pilihan jenis kabar dan permintaan berhenti menerima kabar.
- Pencatatan pertanyaan/keluhan, penugasan petugas, tindak lanjut, dan penyelesaian.
- Antrean pengiriman, status per penerima, penanganan kegagalan, serta pencegahan pengiriman ganda.
- Laporan operasional untuk status pesan, riwayat komunikasi, dan penanganan keluhan.

### 3.2 Tidak Termasuk dalam Lingkup
- Pengelolaan identitas utama dan riwayat pemberian donatur; dimiliki subsistem Penerimaan Donasi dan Akun Donatur.
- Penghitungan dan pencatatan angka penggunaan dana; sumber data berasal dari subsistem Pelaporan Publik dan Transparansi Dana.
- Penagihan donasi berulang dan pengelolaan kanal pembayaran digital.
- Pengelolaan media sosial sebagai kanal penggalangan dana.
- Pengembangan sistem pembayaran atau rekonsiliasi transaksi donasi.
- Penentuan angka penggunaan dana atau konten laporan keuangan secara mandiri oleh subsistem ini.

### 3.3 Pertanyaan Terbuka yang Harus Diputuskan

| ID | Pertanyaan untuk klien | Mengapa penting |
| :--- | :--- | :--- |
| **Q-01** | Layanan pihak ketiga apa yang digunakan sekarang dan fungsi apa yang tidak dapat disesuaikan? | Menetapkan gap dan kebutuhan pengganti. |
| **Q-02** | Kanal masuk dan keluar apa yang dipakai (telepon, pesan, email, surat, media sosial)? | Menetapkan integrasi dan cakupan riwayat. |
| **Q-03** | Berapa volume pesan per bulan dan berapa donatur yang meminta berhenti menerima kabar? | Menentukan kapasitas, antrean, dan ukuran operasional. |
| **Q-04** | Siapa menulis naskah kabar dan apakah diperlukan persetujuan? | Menetapkan alur status dan peran. |
| **Q-05** | Apakah donatur anonim tetap dapat menerima kabar? | Memisahkan anonimitas tampilan dari preferensi komunikasi. |
| **Q-06** | Berapa target waktu penyelesaian keluhan dan siapa penanggung jawabnya? | Menentukan SLA dan eskalasi. |
| **Q-07** | Bagaimana definisi bukti donasi dan rekapitulasi tahunan, serta siapa sumber datanya? | Menghindari salah data dan duplikasi tanggung jawab. |
| **Q-08** | Apa aturan retensi, penghapusan, koreksi, dan akses data komunikasi? | Menetapkan privasi dan tata kelola data. |
| **Q-09** | Apakah komunikasi perlu mendukung balasan masuk secara otomatis, atau hanya pencatatan manual oleh petugas? | Mempengaruhi kompleksitas integrasi kanal. |
| **Q-10** | Siapa yang berwenang menyetujui SRS dan perubahan kebutuhan? | Menetapkan baseline dan change control. |

---

## 4. Model Proses Bisnis

### 4.1 Proses Berjalan (As-Is) — Hipotesis Awal
Workbook menyebut hubungan donatur saat ini dikelola melalui layanan pihak ketiga yang alur kerjanya tidak dapat disesuaikan dengan proses BMTZ. Rincian langkah, kanal, waktu, peran, dan masalah aktual belum diverifikasi; oleh karena itu, alur di bawah adalah hipotesis untuk dipakai saat wawancara, bukan fakta final.

- Petugas menerima atau mengirim komunikasi melalui layanan yang sedang digunakan.
- Riwayat komunikasi mungkin tidak seluruhnya tersimpan dalam satu tempat atau tidak sesuai proses petugas.
- Petugas perlu mencari data donatur, kampanye, bukti donasi, atau angka penggunaan dana dari sistem/kelompok lain.
- Pertanyaan dan keluhan ditangani oleh petugas, tetapi status, penanggung jawab, dan waktu penyelesaian perlu diperiksa.
- Pengiriman pesan massal berisiko mengirim kepada donatur yang telah meminta berhenti atau mengirim pesan yang sama lebih dari sekali.

### 4.2 Proses Usulan (To-Be) — Alur Utama
Alur usulan menggabungkan pengelolaan data dari API hulu, penyusunan kabar, pemeriksaan preferensi pada saat pengiriman, antrean per penerima, pencatatan status, dan pembaruan riwayat. Aturan persetujuan pesan serta detail kanal tetap menunggu keputusan klien.

**Alur utama pengiriman kabar penggunaan dana (dan sejenisnya):**
1. Penyusun komunikasi memilih kampanye dan membuat atau meninjau draf kabar penggunaan dana.
2. Sistem mengambil angka penggunaan dana dari API Pelaporan Publik dan Transparansi Dana (bukan dihitung sendiri).
3. Sistem mengambil daftar donatur yang mengikuti kampanye melalui API Manajemen Kampanye Penghimpunan.
4. Jika alur persetujuan diwajibkan oleh klien, draf dikirim ke penyetuju/supervisor untuk review (disetujui, direvisi, atau ditolak).
5. Setelah status memungkinkan pengiriman, sistem membuat pekerjaan antrean (delivery item) untuk setiap penerima.
6. Worker antrean memproses item satu per satu:
   - a. Memeriksa preferensi komunikasi terbaru donatur tepat sebelum pengiriman (BR-01, FR-022).
   - b. Jika diizinkan, pesan dikirim melalui kanal yang dikonfigurasi.
   - c. Status dicatat per penerima: menunggu, terkirim, gagal (dengan alasan), atau dibatalkan (misalnya karena opt-out).
7. Sistem memperbarui ringkasan hasil pengiriman dan menambahkan catatan ke riwayat komunikasi donatur yang relevan.
8. Jika terjadi kegagalan parsial, item yang sudah sukses tidak diulang; item gagal dapat dicoba ulang secara aman (idempotensi).

> **Catatan:** Langkah persetujuan naskah dan pilihan kanal masih menunggu konfirmasi klien (lihat Q-02 dan Q-04).

```text
[Mulai: kebutuhan komunikasi / donatur]
                  │
                  ▼
[Ambil data donatur, kampanye, dan riwayat donasi melalui kontrak API dari subsistem hulu]
                  │
                  ▼
[Petugas menyusun pesan / kabar atau menangani interaksi masuk]
                  │
                  ▼
       <Apakah pesan perlu persetujuan?>
         ├── Ya ──► [Penanggung jawab meninjau naskah dan penerima] ──┐
         └── Tidak ► [Pesan disiapkan tanpa persetujuan tambahan] ──────┤
                                                                       ▼
         <Pada saat pengiriman: apakah donatur masih memilih menerima?>
           ├── Tidak ──► [Batalkan untuk penerima tersebut (status: dibatalkan)] ──┐
           └── Ya ─────► [Masukkan ke antrean pengiriman per penerima]             │
                                       │                                           │
                                       ▼                                           │
                             <Pengiriman berhasil?>                                │
                               ├── Ya ───► [Catat status: terkirim] ───────────────┤
                               └── Tidak ► [Catat status: gagal] ──────────────────┤
                                                                                   ▼
                      [Simpan riwayat komunikasi dan tampilkan status / laporan kepada petugas]
```

### 4.3 Proses Usulan Penanganan Keluhan
**Alur usulan penanganan pertanyaan dan keluhan donatur:**
1. Petugas menerima keluhan atau pertanyaan melalui kanal yang tersedia (atau mencatat dari interaksi masuk/manual).
2. Petugas mencari donatur jika teridentifikasi. Jika tidak teridentifikasi, interaksi dicatat sebagai anonim sesuai aturan yang disepakati (jangan mengarang identitas).
3. Petugas membuat tiket dengan nomor unik, ringkasan, kanal masuk, tanggal, dan prioritas.
4. Sistem mencatat tiket dengan status awal “Baru” dan menyimpan metadata (waktu, petugas pembuat).
5. Tiket ditugaskan kepada petugas penanggung jawab (dapat dilakukan oleh pembuat atau supervisor).
6. Petugas mencatat tindak lanjut secara berkala. Status dapat berubah menjadi Diproses, Menunggu Informasi, Selesai, atau Ditutup (daftar status final dikonfirmasi klien).
7. Setelah solusi disepakati dengan donatur atau internal, petugas mencatat ringkasan penyelesaian.
8. Tiket ditutup. Seluruh riwayat tindak lanjut tetap dapat ditelusuri oleh petugas berwenang.
9. Jika target waktu penyelesaian (SLA) telah disepakati dan tiket melewati batas, sistem menandai tiket untuk perhatian supervisor/eskalasi.

**Alur alternatif:**
- Donatur tidak teridentifikasi → catat sebagai interaksi anonim; jangan mengarang data identitas.
- Perlu eskalasi → supervisor dapat mengambil alih atau menugaskan ulang tiket.
- Informasi tambahan dibutuhkan dari donatur → status “Menunggu Informasi”; petugas menindaklanjuti setelah data masuk.

> **Catatan:** Target SLA, mekanisme eskalasi, dan daftar status final masih menunggu keputusan klien (lihat Q-06).

### 4.4 Aturan Bisnis

| ID | Aturan bisnis | Rasional / verifikasi |
| :--- | :--- | :--- |
| **BR-01** | Preferensi komunikasi harus diperiksa saat pengiriman untuk setiap penerima. | Mencegah pesan terkirim setelah donatur memilih berhenti. |
| **BR-02** | Status pengiriman dicatat per penerima: menunggu, terkirim, gagal, dibatalkan. | Membuat hasil pengiriman massal dapat diaudit. |
| **BR-03** | Pengulangan proses setelah kegagalan tidak boleh mengirim ulang pesan yang sudah sukses. | Mencegah pesan duplikat; perlu uji idempotensi. |
| **BR-04** | Naskah komunikasi tidak boleh memuat data pribadi penerima manfaat yang tidak disetujui untuk dibagikan. | Mencegah kebocoran data pribadi. |
| **BR-05** | Riwayat komunikasi harus dapat ditelusuri per donatur yang teridentifikasi; interaksi anonim ditangani sesuai aturan yang disepakati. | Mendukung kesinambungan layanan tanpa mengasumsikan identitas. |
| **BR-06** | Sumber identitas/riwayat donasi, daftar kampanye, status donasi berulang, dan angka penggunaan dana tetap menjadi tanggung jawab subsistem pemiliknya. | Menjaga batas tanggung jawab antarkelompok. |
| **BR-07** | Pilihan anonim tidak otomatis berarti menolak semua komunikasi, dan pilihan menerima kabar tidak otomatis membuka identitas publik. | Dua pilihan ini harus dikelola terpisah. |
| **BR-08** | Pesan gagal harus menyimpan alasan/status kegagalan yang tersedia dan dapat diproses ulang secara aman. | Mendukung pemulihan dan audit. |

---

## 5. Kebutuhan Fungsional per Modul
Modul berikut diturunkan dari lingkup workbook. Daftar fungsi merupakan baseline awal yang harus dikonfirmasi, bukan klaim bahwa semua detail proses telah disetujui klien.

### MOD-01 — Riwayat Komunikasi Donatur

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-001** | Sistem harus menampilkan riwayat komunikasi yang terkait dengan donatur yang dipilih. | M | Petugas memilih donatur dan melihat catatan komunikasi yang diizinkan. |
| **FR-002** | Sistem harus memungkinkan petugas mencatat interaksi masuk/keluar dengan tanggal, kanal, ringkasan, petugas, dan status tindak lanjut. | M | Catatan tersimpan dan muncul pada riwayat donatur. |
| **FR-003** | Sistem harus mendukung pencarian/penyaringan riwayat berdasarkan donatur, rentang tanggal, kanal, dan status jika data tersedia. | S | Hasil pencarian sesuai filter. |
| **FR-004** | Sistem harus mencatat sumber dan waktu pembaruan catatan yang dibuat di dalam subsistem. | S | Audit metadata tersedia bagi peran berwenang. |

### MOD-02 — Pengelolaan Pertanyaan dan Keluhan

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-010** | Sistem harus memungkinkan petugas membuat tiket pertanyaan/keluhan dengan nomor unik, ringkasan, kanal, tanggal masuk, dan prioritas/status. | M | Tiket dibuat dan memiliki ID unik. |
| **FR-011** | Sistem harus memungkinkan tiket ditugaskan kepada petugas penanggung jawab. | M | Nama/peran penanggung jawab tersimpan. |
| **FR-012** | Sistem harus mendukung pembaruan status tiket, minimal Baru, Diproses, Menunggu Informasi, Selesai, dan Ditutup; daftar final dikonfirmasi klien. | M | Perubahan status tersimpan dalam riwayat. |
| **FR-013** | Sistem harus menyimpan catatan tindak lanjut dan ringkasan penyelesaian tiket. | M | Petugas berikutnya dapat membaca tindakan sebelumnya. |
| **FR-014** | Sistem harus memungkinkan petugas mencari tiket yang belum selesai dan memfilter berdasarkan status, petugas, atau tanggal. | S | Tiket yang cocok tampil. |
| **FR-015** | Sistem sebaiknya mendukung target waktu penyelesaian dan penanda tiket melewati target setelah SLA disepakati. | S | Tiket melewati target dapat diidentifikasi. |

### MOD-03 — Preferensi dan Berhenti Menerima Kabar

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-020** | Sistem harus menyimpan preferensi donatur untuk jenis kabar/komunikasi yang ditentukan BMTZ. | M | Preferensi terbaca dan dapat diperbarui oleh peran yang diizinkan. |
| **FR-021** | Sistem harus mencatat permintaan berhenti menerima kabar beserta jenis kabar, waktu, sumber permintaan, dan statusnya. | M | Permintaan berhenti tercatat dan dapat ditelusuri. |
| **FR-022** | Sistem harus memeriksa preferensi terbaru untuk setiap penerima tepat sebelum pengiriman pesan. | M | Penerima yang telah opt-out tidak dikirimi jenis kabar terkait. |
| **FR-023** | Sistem harus membedakan pilihan anonim dari pilihan menerima/menolak komunikasi. | M | Perubahan satu pilihan tidak mengubah pilihan lainnya. |
| **FR-024** | Sistem harus mencegah petugas mengabaikan preferensi aktif melalui pengiriman massal biasa. | M | Uji negatif menunjukkan pengiriman dibatalkan untuk penerima opt-out. |
| **FR-025** | Sistem sebaiknya mencatat perubahan preferensi dan pengguna/sumber yang melakukan perubahan. | S | Riwayat perubahan dapat diaudit. |

### MOD-04 — Penyusunan dan Pengiriman Kabar Penggunaan Dana

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-030** | Sistem harus memungkinkan penyusunan draf kabar penggunaan dana yang terhubung dengan kampanye tertentu. | M | Draf memiliki kampanye dan isi pesan. |
| **FR-031** | Sistem harus memperoleh daftar penerima yang mengikuti kampanye dari kontrak API subsistem terkait. | M | Daftar penerima berasal dari respons API yang sah. |
| **FR-032** | Sistem harus menggunakan angka penggunaan dana dari subsistem Pelaporan Publik dan Transparansi Dana, bukan menghitungnya sendiri. | M | Sumber data tercatat dan angka tidak dibuat manual tanpa otorisasi. |
| **FR-033** | Sistem harus memeriksa bahwa isi kabar tidak menyertakan data pribadi penerima manfaat yang tidak disetujui untuk dibagikan. | M | Konten diperiksa melalui aturan/proses review yang disepakati. |
| **FR-034** | Sistem harus mendukung status draf dan status persetujuan apabila klien mengonfirmasi alur persetujuan. | S | Status draf/revisi/disetujui/ditolak berjalan sesuai peran. |
| **FR-035** | Sistem harus menempatkan pengiriman massal ke antrean dan memproses penerima satu per satu. | M | Pekerjaan pengiriman dapat dilanjutkan setelah kegagalan parsial. |
| **FR-036** | Sistem harus mencatat status pesan per penerima: Menunggu, Terkirim, Gagal, atau Dibatalkan. | M | Status per penerima dapat dilihat. |
| **FR-037** | Sistem harus mencegah pesan yang telah terkirim terkirim ulang ketika antrean diproses ulang setelah kegagalan. | M | Uji retry tidak menggandakan pesan yang sukses. |
| **FR-038** | Sistem harus menyediakan ringkasan hasil pengiriman per kampanye dan periode. | S | Jumlah status cocok dengan detail penerima. |

### MOD-05 — Pengiriman Bukti Donasi dan Rekapitulasi Tahunan

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-040** | Sistem harus menyediakan proses pengiriman bukti donasi berdasarkan data yang disediakan subsistem pemilik transaksi. | M | Bukti merujuk pada data transaksi dari sumber yang benar. |
| **FR-041** | Sistem harus menyediakan proses pengiriman rekapitulasi tahunan berdasarkan data sumber yang disetujui BMTZ. | M | Periode, cakupan, dan sumber angka jelas. |
| **FR-042** | Sistem harus mengirim melalui email dan kanal pesan yang dipilih setelah ketersediaan dan mekanisme integrasi dikonfirmasi. | M | Pengiriman hanya dilakukan pada kanal yang tersedia dan diizinkan. |
| **FR-043** | Sistem harus mencatat status pengiriman bukti/rekap per penerima dan menyediakan penanganan kegagalan. | M | Status dan error yang tersedia tersimpan. |
| **FR-044** | Sistem harus menghindari pengiriman bukti/rekap duplikat ketika proses diulang. | M | Retry tidak membuat duplikasi pengiriman yang tidak diinginkan. |

### MOD-06 — Antrean, Status, dan Pemulihan Pengiriman

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-050** | Sistem harus membuat pekerjaan antrean untuk pengiriman massal dan memprosesnya secara bertahap. | M | Pengiriman massal tidak bergantung pada satu permintaan sinkron yang panjang. |
| **FR-051** | Sistem harus menyimpan status dan identitas unik pekerjaan per penerima. | M | Setiap penerima memiliki status sendiri. |
| **FR-052** | Sistem harus memungkinkan pekerjaan gagal ditinjau dan dicoba ulang tanpa mengulang penerima yang sudah sukses. | M | Retry hanya memproses item yang memenuhi aturan retry. |
| **FR-053** | Sistem harus mencatat waktu percobaan, status hasil, dan alasan kegagalan yang tersedia. | S | Log dapat digunakan untuk diagnosis. |
| **FR-054** | Sistem harus membatasi laju pengiriman sesuai batas provider dan konfigurasi yang disetujui. | S | Tidak melampaui rate limit yang dikonfigurasi. |

### MOD-07 — Laporan dan Pemantauan Operasional

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-060** | Sistem harus menampilkan ringkasan jumlah pesan terkirim, gagal, menunggu, dan dibatalkan untuk periode tertentu. | S | Angka ringkasan konsisten dengan detail status. |
| **FR-061** | Sistem harus menyediakan daftar tiket keluhan berdasarkan status, petugas, dan periode. | S | Daftar laporan sesuai filter. |
| **FR-062** | Sistem sebaiknya menyediakan ringkasan waktu penyelesaian keluhan setelah target SLA disepakati. | C | Perhitungan memakai definisi waktu yang disepakati. |
| **FR-063** | Sistem harus membatasi laporan dan detail yang mengandung data pribadi sesuai hak akses. | M | Peran tanpa izin tidak dapat mengakses data terbatas. |

### MOD-08 — Pengguna, Hak Akses, dan Audit

| ID | Kebutuhan fungsional | Prioritas | Kriteria penerimaan ringkas |
| :--- | :--- | :--- | :--- |
| **FR-070** | Sistem harus mengautentikasi pengguna internal sebelum mengakses fungsi yang dilindungi. | M | Pengguna tanpa sesi sah ditolak. |
| **FR-071** | Sistem harus mengotorisasi tindakan berdasarkan peran dan kewenangan yang disepakati BMTZ. | M | Akses lintas peran diuji. |
| **FR-072** | Sistem harus mencatat aktivitas sensitif seperti perubahan preferensi, penugasan tiket, persetujuan, dan perubahan konfigurasi. | S | Log audit menyimpan aktor, waktu, dan tindakan. |
| **FR-073** | Sistem tidak boleh menyimpan kredensial produksi atau secret dalam repository kode. | M | Secret scanning tidak menemukan kredensial yang ditanam di kode. |

---

## 6. Kebutuhan Antarmuka Eksternal

### 6.1 Antarmuka Perangkat Lunak / API

| ID | Sistem terkait | Data / fungsi yang dibutuhkan | Ketentuan |
| :--- | :--- | :--- | :--- |
| **IF-001** | Penerimaan Donasi dan Akun Donatur | Identitas donatur dan riwayat pemberian | Gunakan kontrak API; jangan membuat foreign key lintas subsistem; gunakan data sintetis saat kontrak belum tersedia. |
| **IF-002** | Manajemen Kampanye Penghimpunan | Daftar donatur per kampanye | Penerima kabar ditentukan berdasarkan kampanye yang diikuti dan respons API. |
| **IF-003** | Donasi Berulang dan Kanal Pembayaran Digital | Status kesediaan donasi berulang | Gunakan untuk menyesuaikan kabar yang relevan; makna status harus dikonfirmasi. |
| **IF-004** | Pelaporan Publik dan Transparansi Dana | Angka penggunaan dana / informasi laporan yang disetujui | Subsistem ini tidak menjadi sumber kebenaran angka penggunaan dana. |
| **IF-005** | Penyedia email/pesan | Pengiriman keluar dan status hasil, jika didukung provider | Provider, autentikasi, biaya, rate limit, webhook, dan kebijakan retry perlu diputuskan. |

### 6.2 Antarmuka Pengguna
Rancangan tampilan final bukan bagian dari SRS ini, tetapi aplikasi perlu menyediakan akses yang jelas ke riwayat donatur, tiket keluhan, preferensi komunikasi, draf kabar, antrean/status pengiriman, dan laporan. Antarmuka harus menyajikan pesan validasi yang dapat ditindaklanjuti serta menandai status yang berbeda secara jelas.

Mockup antarmuka pengguna awal (mid-fidelity) untuk modul utama direferensikan sebagai bahan diskusi dengan klien (bersifat ilustratif dan dapat berubah sesuai hasil validasi):
- **Gambar 6.2-1 — Dashboard Operasional:** Menampilkan ringkasan metrik harian (Pesan Terkirim: 1.248, Tiket Terbuka: 23, Gagal Pengiriman: 17, Opt-out Baru: 5), daftar Tiket Keluhan Terbaru, dan status pengiriman hari ini.
- **Gambar 6.2-2 — Riwayat Komunikasi Donatur (MOD-01):** Pencarian donatur berdasarkan nama/ID, profil kontak donatur, status Preferensi Komunikasi per jenis kabar, serta tabel Riwayat Interaksi (tanggal, kanal, arah IN/OUT, ringkasan, petugas).
- **Gambar 6.2-3 — Pengelolaan Tiket Keluhan (MOD-02):** Filter tiket berdasarkan status/petugas/periode, daftar tiket keluhan & pertanyaan, serta panel detail tiket beserta riwayat tindak lanjut.
- **Gambar 6.2-4 — Penyusunan Kabar Penggunaan Dana (MOD-04):** Formulir draf kabar (kampanye, jenis kabar, subjek, isi pesan dengan sumber data API Pelaporan Publik) dan daftar calon penerima dari API Kampanye beserta indikator izin/opt-out.
- **Gambar 6.2-5 — Antrean & Status Pengiriman (MOD-06):** Ringkasan pengiriman batch per kampanye, detail status per penerima (Terkirim, Menunggu, Gagal, Dibatalkan), jumlah percobaan, keterangan, serta tombol *Retry Item Gagal* dan *Export CSV*.
- **Gambar 6.2-6 — Preferensi & Opt-out Komunikasi (MOD-03):** Pengaturan jenis kabar yang diizinkan per donatur (terpisah dari status anonimitas tampilan).

### 6.3 Antarmuka Komunikasi
Kanal yang disebut workbook adalah email dan pesan untuk pengiriman bukti/rekap; kanal masuk yang lain (telepon, surat, media sosial) masih perlu dikonfirmasi. Bila sebuah kanal tidak dapat diintegrasikan, petugas dapat memerlukan pencatatan manual ke riwayat, sesuai keputusan klien.

### 6.4 Format dan Validasi Data
- Validasi format kontak dan alamat kanal dilakukan sesuai aturan provider serta data sumber.
- Timestamp disimpan dengan zona waktu yang disepakati dan ditampilkan secara konsisten.
- Pesan dan status pengiriman harus mempunyai identitas unik untuk mencegah duplikasi.
- Kesalahan validasi pengguna harus dibedakan dari kegagalan server/provider.
- Data dari API eksternal divalidasi sebelum digunakan; kegagalan API tidak boleh diam-diam dianggap sebagai data kosong yang valid.

---

## 7. Kebutuhan Nonfungsional

| ID | Aspek | Kebutuhan | Cara verifikasi | Prioritas |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-001** | Keamanan akses | Sistem harus membatasi akses berdasarkan autentikasi dan otorisasi peran. | Uji akses dengan akun berbeda; tindakan tak berizin ditolak. | M |
| **NFR-002** | Kerahasiaan data | Data donatur dan riwayat komunikasi hanya ditampilkan kepada pengguna berwenang. | Uji akses positif/negatif dan pemeriksaan log. | M |
| **NFR-003** | Perlindungan data | Penggunaan data asli hanya setelah dokumen pemrosesan data dan NDA yang diwajibkan workbook ditandatangani; sebelum itu gunakan data sintetis. | Periksa konfigurasi dan dataset pengembangan. | M |
| **NFR-004** | Manajemen secret | Kredensial produksi, token, dan signing key tidak boleh disimpan di repository. | Secret scanning pada pipeline lulus. | M |
| **NFR-005** | Keandalan pengiriman | Pemrosesan antrean harus dapat dilanjutkan setelah kegagalan parsial tanpa mengirim ulang item sukses. | Uji retry dan simulasi worker berhenti di tengah proses. | M |
| **NFR-006** | Integritas preferensi | Opt-out terbaru diperiksa tepat sebelum pesan dikirim. | Uji: penerima berhenti setelah daftar dibuat tetapi sebelum pengiriman. | M |
| **NFR-007** | Privasi konten | Kabar tidak boleh membocorkan data pribadi penerima manfaat yang tidak disetujui. | Review konten dan skenario uji kebocoran. | M |
| **NFR-008** | Keterlacakan | Perubahan preferensi, status tiket, dan status pesan penting harus memiliki jejak audit sesuai kebijakan. | Periksa log dengan aktor, waktu, dan tindakan. | S |
| **NFR-009** | Kinerja | Target waktu respons dan volume pengiriman ditentukan setelah volume aktual dan batas provider diketahui. | Uji beban berdasarkan target yang disepakati. | TBD |
| **NFR-010** | Ketersediaan | Target uptime, jendela pemeliharaan, dan pemulihan ditetapkan bersama klien. | Review konfigurasi monitoring dan hasil uji pemulihan. | TBD |
| **NFR-011** | Pemeliharaan | Konfigurasi kanal dan kredensial dikelola di luar kode dan dapat diganti tanpa perubahan kode yang tidak perlu. | Review konfigurasi dan prosedur rotasi secret. | S |
| **NFR-012** | Observabilitas | Sistem harus mencatat error integrasi dan status antrean tanpa mengekspos data pribadi secara berlebihan. | Uji dashboard/log; periksa redaksi data sensitif. | S |
| **NFR-013** | Kompatibilitas integrasi | Kontrak API harus didokumentasikan dan divalidasi terhadap implementasi. | Validasi OpenAPI dan tes kontrak pada pipeline. | M |
| **NFR-014** | Kepatuhan proses | Baseline SRS memiliki versi, tanggal, dan persetujuan narasumber; perubahan setelah sign-off mengikuti change control. | Audit dokumen dan riwayat perubahan. | M |

> **Catatan:** Angka target seperti volume maksimum pesan per jam, waktu respons, uptime, RPO/RTO, dan lama retensi belum ditetapkan karena workbook mengharuskan data volume serta praktik aktual digali bersama klien. Jangan mengisi angka asumsi seolah-olah telah disetujui.

---

## 8. Use Case

### 8.1 Daftar Use Case

| ID | Use case | Aktor utama | Hasil |
| :--- | :--- | :--- | :--- |
| **UC-01** | Mencatat interaksi donatur | Petugas layanan donatur | Interaksi tersimpan pada riwayat. |
| **UC-02** | Mencatat dan menindaklanjuti keluhan | Petugas layanan donatur / supervisor | Tiket tercatat sampai selesai. |
| **UC-03** | Memperbarui preferensi komunikasi | Petugas berwenang / kanal masuk yang disepakati | Preferensi terbaru tersimpan. |
| **UC-04** | Menyusun kabar penggunaan dana | Penyusun komunikasi | Draf terkait kampanye tersedia. |
| **UC-05** | Menyetujui kabar (jika diwajibkan) | Supervisor / penyetuju | Draf disetujui, direvisi, atau ditolak. |
| **UC-06** | Mengirim kabar kampanye | Petugas berwenang / proses antrean | Status tercatat per penerima; opt-out dihormati. |
| **UC-07** | Mengirim bukti donasi | Petugas / proses otomatis sesuai desain | Status bukti donasi tercatat. |
| **UC-08** | Mengirim rekapitulasi tahunan | Petugas / proses terjadwal sesuai desain | Status pengiriman rekap tercatat. |
| **UC-09** | Melihat laporan operasional | Pimpinan / petugas berwenang | Ringkasan dan daftar detail tersedia. |

### 8.2 Use Case Rinci UC-06 — Mengirim Kabar Kampanye

| Elemen | Deskripsi |
| :--- | :--- |
| **Tujuan** | Mengirim kabar penggunaan dana kepada donatur yang mengikuti kampanye tertentu dan masih memilih menerima jenis kabar tersebut. |
| **Aktor** | Penyusun komunikasi, penyetuju jika berlaku, worker antrean, API kampanye, API pelaporan dana, provider pesan/email. |
| **Prasyarat** | Pengguna terautentikasi; data kampanye dan angka penggunaan dana tersedia; kanal pengiriman terkonfigurasi; aturan persetujuan ditentukan. |
| **Pemicu** | Petugas mengajukan pengiriman kabar kampanye. |
| **Alur utama** | 1. Petugas memilih kampanye dan membuat/meninjau naskah. 2. Sistem mengambil angka penggunaan dana dari sumber yang ditetapkan. 3. Sistem mengambil daftar donatur yang mengikuti kampanye melalui API. 4. Jika disyaratkan, naskah melalui persetujuan. 5. Sistem membuat pekerjaan antrean per penerima. 6. Tepat sebelum mengirim setiap pesan, sistem memeriksa preferensi terbaru. 7. Jika diizinkan, pesan dikirim dan status dicatat. 8. Jika tidak diizinkan, item ditandai dibatalkan. 9. Sistem menyajikan ringkasan hasil. |
| **Alur alternatif A1** | Data API kampanye tidak tersedia: pengiriman tidak dimulai; tampilkan error dan catat kegagalan integrasi. |
| **Alur alternatif A2** | Penerima sudah opt-out: pesan untuk penerima tersebut dibatalkan; penerima lain tetap dapat diproses. |
| **Alur alternatif A3** | Provider gagal mengirim: catat status gagal dan alasan yang tersedia; item dapat dicoba ulang sesuai kebijakan. |
| **Alur alternatif A4** | Worker berhenti setelah sebagian pesan terkirim: saat dilanjutkan, pesan sukses tidak dikirim ulang; item yang belum selesai diproses berdasarkan status. |
| **Alur alternatif A5** | Naskah ditolak: pengiriman tidak dimulai; petugas memperbaiki naskah sesuai catatan reviewer. |
| **Pasca kondisi** | Setiap penerima mempunyai status akhir/sementara yang dapat ditelusuri; preferensi opt-out tetap dihormati. |
| **Kriteria sukses** | Tidak ada penerima yang mendapat jenis kabar setelah opt-out aktif; pesan sukses tidak digandakan saat retry; status setiap penerima tercatat. |

### 8.3 Use Case Rinci UC-02 — Menangani Keluhan

| Elemen | Deskripsi |
| :--- | :--- |
| **Tujuan** | Mencatat, menugaskan, menindaklanjuti, dan menutup pertanyaan atau keluhan donatur. |
| **Aktor** | Petugas layanan donatur; supervisor bila diperlukan. |
| **Prasyarat** | Petugas berwenang; kanal dan data yang tersedia dapat dicatat. |
| **Alur utama** | 1. Petugas menerima keluhan. 2. Petugas mencari donatur jika teridentifikasi. 3. Petugas membuat tiket dan mencatat kanal, waktu, ringkasan, serta prioritas. 4. Sistem memberi nomor tiket. 5. Tiket ditugaskan. 6. Petugas mencatat tindak lanjut. 7. Setelah solusi disepakati, petugas mencatat penyelesaian. 8. Tiket ditutup dan riwayat tetap tersedia. |
| **Alur alternatif** | Jika donatur tidak teridentifikasi, catat sebagai interaksi anonim sesuai aturan; jangan mengarang identitas. Jika belum selesai, status tetap terbuka dan penanggung jawab melanjutkan tindak lanjut. |
| **Pasca kondisi** | Tiket dan riwayat tindak lanjut tersimpan; status serta penanggung jawab dapat dilihat oleh pengguna berwenang. |

---

## 9. Data dan Informasi yang Dikelola

### 9.1 Entitas Konseptual

| Entitas | Atribut konseptual | Sumber / pemilik |
| :--- | :--- | :--- |
| **Referensi Donatur** | ID referensi eksternal, nama/label yang diizinkan, kanal kontak yang tersedia | API Penerimaan Donasi dan Akun Donatur; jangan menjadikan subsistem ini sumber identitas utama. |
| **Preferensi Komunikasi** | ID referensi donatur, jenis kabar, status izin, waktu perubahan, sumber perubahan | Subsistem ini; aturan dan otorisasi perlu divalidasi. |
| **Catatan Komunikasi** | ID, ID referensi donatur jika diketahui, waktu, kanal, arah masuk/keluar, ringkasan, petugas, status | Subsistem ini. |
| **Tiket Keluhan** | ID tiket, referensi donatur, kategori, prioritas, status, penanggung jawab, waktu masuk/selesai | Subsistem ini. |
| **Kampanye Referensi** | ID kampanye, nama/label, status relevan | API Manajemen Kampanye Penghimpunan. |
| **Kabar / Pesan** | ID pesan, kampanye, naskah/versi, pembuat, persetujuan jika berlaku, jenis kabar | Subsistem ini; sumber angka penggunaan dana berasal dari API yang ditentukan. |
| **Item Pengiriman** | ID pekerjaan, ID penerima referensi, kanal, status, waktu percobaan, hasil/error | Subsistem ini. |
| **Bukti / Rekap Pengiriman** | Referensi transaksi/periode, tujuan kanal, status dan waktu pengiriman | Data sumber dari subsistem pemilik; pencatatan pengiriman di subsistem ini. |
| **Audit Log** | Aktor, tindakan, waktu, objek yang berubah, hasil | Subsistem ini sesuai kebijakan akses. |

*\*Spesifikasi field, tipe data, dan aturan validasi detail untuk setiap entitas diuraikan pada Lampiran D — Data Dictionary.*

### 9.2 Kualitas dan Privasi Data
- Gunakan ID referensi dari API untuk menghubungkan data lintas subsistem; jangan membuat foreign key lintas database.
- Minimalkan penyimpanan data pribadi yang tidak diperlukan untuk fungsi komunikasi.
- Batasi isi log dan pesan error agar tidak membocorkan informasi pribadi atau kredensial.
- Bedakan identitas anonim yang ditampilkan kepada publik dengan preferensi menerima kabar.
- Tentukan masa retensi dan prosedur koreksi/penghapusan bersama klien serta pihak yang bertanggung jawab atas kepatuhan.

---

## 10. Kriteria Penerimaan Sistem

| ID | Skenario penerimaan | Kondisi lulus |
| :--- | :--- | :--- |
| **AT-01** | Petugas mencatat interaksi donatur yang teridentifikasi. | Catatan tersimpan dan terlihat pada riwayat donatur yang benar. |
| **AT-02** | Petugas membuat keluhan dan menugaskan penanggung jawab. | Tiket memiliki ID, status, dan petugas; perubahan dapat ditelusuri. |
| **AT-03** | Donatur berhenti menerima kabar setelah daftar penerima dibuat tetapi sebelum pengiriman. | Pada waktu pengiriman, sistem memeriksa preferensi terbaru dan membatalkan item tersebut. |
| **AT-04** | Pengiriman massal gagal setelah sebagian pesan berhasil. | Saat proses dilanjutkan, pesan yang telah sukses tidak terkirim ulang. |
| **AT-05** | API sumber angka penggunaan dana tidak tersedia. | Sistem tidak mengarang atau menggunakan angka sebagai seolah-olah valid; pengiriman ditahan dan error dicatat. |
| **AT-06** | Konten kabar memuat data pribadi penerima manfaat yang tidak disetujui. | Proses review/aturan yang disepakati mencegah pengiriman konten tersebut. |
| **AT-07** | Pengguna tanpa hak akses mencoba melihat data terbatas. | Akses ditolak dan peristiwa dicatat sesuai kebijakan. |
| **AT-08** | Petugas mengirim bukti donasi atau rekapitulasi tahunan. | Sumber data, tujuan, waktu, dan status pengiriman dapat ditelusuri. |
| **AT-09** | Provider gagal mengirim ke salah satu penerima. | Item penerima berstatus gagal dengan alasan yang tersedia; penerima lain tetap diproses. |
| **AT-10** | SRS akan menjadi baseline. | Versi, tanggal, narasumber/pemilik kebutuhan, review, dan persetujuan tercatat. |

---

## 11. Matriks Keterlacakan Kebutuhan (RTM) — Draf
Matriks berikut menghubungkan kebutuhan dengan lingkup workbook dan pengujian penerimaan. Setelah wawancara, tambahkan referensi ke catatan wawancara, stakeholder, user story, dan use case final.

| Kebutuhan | Sumber / alasan | Use case | Uji penerimaan |
| :--- | :--- | :--- | :--- |
| FR-001–004 | Workbook 3.2: riwayat percakapan per donatur | UC-01 | AT-01 |
| FR-010–015 | Workbook 3.2: keluhan/pertanyaan beserta penyelesaian dan petugas | UC-02 | AT-02 |
| FR-020–025; BR-01; BR-07 | Workbook 3.2 dan risiko 3.6–3.7: pilihan kabar/opt-out | UC-03, UC-06 | AT-03 |
| FR-030–038; BR-02–04 | Workbook 3.2, 3.6, 3.7: kabar penggunaan dana, antrean, status per penerima, pencegahan duplikasi | UC-04, UC-05, UC-06 | AT-04, AT-05, AT-06, AT-09 |
| FR-040–044 | Workbook 3.2: bukti donasi dan rekapitulasi tahunan | UC-07, UC-08 | AT-08 |
| FR-050–054; NFR-005; NFR-006 | Workbook 3.7: antrean, status, opt-out saat pengiriman | UC-06 | AT-03, AT-04, AT-09 |
| FR-060–063 | Kebutuhan operasional turunan; perlu konfirmasi klien | UC-09 | AT-01, AT-02 |
| FR-070–073; NFR-001–004; NFR-008 | Workbook 2.1 dan kebutuhan keamanan/akses | Semua use case terlindungi | AT-07 |

---

## 12. Risiko dan Mitigasi Awal

| ID | Risiko | Dampak | Mitigasi / kontrol | Pemilik (diisi) |
| :--- | :--- | :--- | :--- | :--- |
| **R-01** | Donatur opt-out tetap menerima kabar. | Pelanggaran preferensi, hilangnya kepercayaan. | Periksa preferensi pada saat pengiriman untuk setiap penerima; uji kasus perubahan preferensi setelah antrean dibuat. | [Belum ditentukan] |
| **R-02** | Pesan terkirim dua kali setelah retry. | Gangguan dan pengalaman donatur buruk. | Status per penerima, ID unik, idempotensi, serta pengujian worker gagal di tengah proses. | [Belum ditentukan] |
| **R-03** | Naskah kabar membocorkan data pribadi penerima manfaat. | Risiko privasi dan kepatuhan. | Minimisasi data, review konten, aturan redaksi, pembatasan akses. | [Belum ditentukan] |
| **R-04** | Riwayat komunikasi tidak lengkap. | Donatur harus mengulang keluhan; layanan tidak konsisten. | Satu riwayat per donatur yang teridentifikasi; proses pencatatan kanal manual/integrasi dikonfirmasi. | [Belum ditentukan] |
| **R-05** | API subsistem hulu tidak tersedia atau berubah. | Pengiriman tertunda atau salah data. | Kontrak API berversi, stub integrasi, validasi kontrak, penanganan kegagalan yang jelas. | [Belum ditentukan] |
| **R-06** | Volume dan batas provider tidak diketahui. | Antrean menumpuk atau provider membatasi pengiriman. | Ukur volume aktual, tentukan rate limit, metrik antrean dan mekanisme retry. | [Belum ditentukan] |
| **R-07** | Data asli digunakan sebelum perjanjian ditandatangani. | Risiko kerahasiaan dan pelanggaran proses. | Gunakan data sintetis sampai dokumen pemrosesan data dan NDA ditandatangani. | [Belum ditentukan] |
| **R-08** | Persetujuan naskah tidak jelas. | Pesan tidak akurat atau tidak berwenang dikirim. | Tentukan pemilik konten, approver, status dan bukti persetujuan saat wawancara. | [Belum ditentukan] |

---

## 13. Operasional, Deployment, dan Dukungan
- SRS ini mendefinisikan kebutuhan operasional tingkat tinggi; keputusan rinci disimpan pada dokumen rancangan dan Architecture Decision Record (ADR).
- Setiap lingkungan (pengembangan, pengujian, produksi) harus memiliki konfigurasi dan secret yang dipisahkan.
- Pipeline harus menjalankan test suite, pemeriksaan secret, validasi kontrak API, dan pemeriksaan health endpoint sesuai workbook.
- Log operasional harus membantu diagnosis antrean, provider, API, dan tiket tanpa memuat data pribadi secara berlebihan.
- Harus ada prosedur pemulihan pekerjaan antrean dan rekonsiliasi status setelah kegagalan.
- Runbook cutover harus menjelaskan konfigurasi, migrasi yang diperlukan, pemeriksaan pascadeployment, pemantauan, dan prosedur rollback.
- Data produksi tidak boleh disalin ke lingkungan pengembangan tanpa otorisasi dan kontrol yang sesuai.

---

## 14. Verifikasi, Validasi, dan Pengelolaan Perubahan

### 14.1 Verifikasi
Verifikasi memastikan kebutuhan diterapkan dengan benar. Metode yang relevan meliputi review dokumen, pengujian unit, pengujian integrasi/API, pengujian kontrak, pengujian keamanan dasar, pengujian antrean/retry, dan pengujian penerimaan.

### 14.2 Validasi dan Sign-off
Sesuai workbook, SRS dan RTM masuk ke siklus review baseline: draf, review dosen, revisi, review klien, revisi, lalu sign-off klien. SRS final harus memiliki versi, tanggal, identitas narasumber/pemberi persetujuan, serta bukti persetujuan. SRS ini belum berstatus baseline.

### 14.3 Change Control
- Setiap perubahan setelah sign-off diajukan secara tertulis dengan alasan dan pemohon.
- Analisis dampak mencakup kebutuhan terkait, API, data, keamanan, pengujian, jadwal, dan ruang lingkup.
- Perubahan disetujui atau ditolak oleh pemilik baseline yang berwenang.
- Dokumen, RTM, use case, dan pengujian diperbarui bersamaan; simpan riwayat versi dan keputusan.

---

## 15. Lampiran A — Daftar Fungsi per Modul (Ringkasan)

| Modul | Fungsi utama | Prioritas awal |
| :--- | :--- | :--- |
| **MOD-01 Riwayat Komunikasi** | Melihat, mencatat, mencari dan menelusuri interaksi donatur. | M/S |
| **MOD-02 Keluhan dan Pertanyaan** | Membuat tiket, menetapkan petugas, memperbarui status, mencatat solusi dan mencari tiket. | M/S |
| **MOD-03 Preferensi Komunikasi** | Mencatat jenis kabar, opt-out, perubahan preferensi dan memeriksa preferensi saat kirim. | M |
| **MOD-04 Kabar Penggunaan Dana** | Menyusun kabar per kampanye, mengambil data sumber, persetujuan jika perlu, antrean dan status penerima. | M/S |
| **MOD-05 Bukti Donasi dan Rekap Tahunan** | Menyiapkan dan mengirim bukti/rekap dari data sumber dengan status dan retry aman. | M |
| **MOD-06 Antrean dan Pemulihan** | Memproses per penerima, mencatat status, retry aman, rate limit dan diagnosis kegagalan. | M/S |
| **MOD-07 Laporan Operasional** | Ringkasan pesan, status keluhan, laporan periode, pembatasan akses. | S/C |
| **MOD-08 Pengguna, Hak Akses, Audit** | Autentikasi, otorisasi, audit aktivitas sensitif dan perlindungan secret. | M/S |

---

## Lampiran B — Checklist Validasi dengan Klien
- [ ] Konfirmasi layanan pihak ketiga yang sedang digunakan dan fungsi yang perlu diganti.
- [ ] Konfirmasi kanal komunikasi masuk dan keluar serta volume bulanan.
- [ ] Konfirmasi siapa yang menulis dan menyetujui kabar penggunaan dana.
- [ ] Konfirmasi preferensi komunikasi, jenis kabar, dan cara mencatat permintaan berhenti.
- [ ] Konfirmasi kebijakan untuk donatur anonim.
- [ ] Konfirmasi target waktu penyelesaian keluhan dan mekanisme eskalasi.
- [ ] Konfirmasi format bukti donasi dan rekapitulasi tahunan serta sumber datanya.
- [ ] Konfirmasi API, field, autentikasi, rate limit, dan lingkungan uji dari setiap kelompok terkait.
- [ ] Konfirmasi target performa, ketersediaan, retensi, backup, dan pemulihan.
- [ ] Konfirmasi penanggung jawab, reviewer, pemberi sign-off, dan prosedur perubahan.

---

## Lampiran C — Catatan Kepatuhan dan Penggunaan Dokumen
Dokumen ini merupakan draf kerja yang disusun berdasarkan workbook proyek yang tersedia. Dokumen ini mengacu pada praktik rekayasa kebutuhan ISO/IEC/IEEE 29148:2018, tetapi tidak menyatakan sertifikasi atau kepatuhan formal penuh terhadap standar. Struktur, prioritas, target, antarmuka, dan kebutuhan harus diperiksa serta disesuaikan dengan hasil elisitasi, review dosen, review klien, dan sign-off.

---

## Lampiran D — Data Dictionary

### 1. Pendahuluan & Konvensi
Dokumen ini merinci entitas data konseptual yang dikelola atau direferensikan oleh Subsistem Hubungan Donatur dan Komunikasi. Spesifikasi disusun berdasarkan Bagian 9 (Data dan Informasi yang Dikelola), kebutuhan fungsional (MOD-01 s.d. MOD-08), aturan bisnis (BR-01 s.d. BR-08), dan kriteria penerimaan di SRS.

Konvensi yang digunakan:
- `PK` = Primary Key; `FK` = Foreign Key (hanya internal subsistem ini); `REF` = Referensi ke ID eksternal dari API subsistem lain (bukan FK database lintas sistem).
- Nullable: `Ya` = boleh kosong; `Tidak` = wajib diisi.
- Tipe data bersifat logis (belum terikat implementasi spesifik DB). Dapat dipetakan ke PostgreSQL/MySQL/dll. saat desain teknis.
- Semua timestamp disimpan dalam UTC dan ditampilkan sesuai zona waktu yang disepakati (SRS 6.4).
- Jangan menyimpan kredensial produksi atau data pribadi nyata di repository (NFR-004, NFR-003).

### 2. Spesifikasi Entitas

#### 2.1 Referensi Donatur (`donor_reference`)
**Sumber / Pemilik:** API Subsistem Penerimaan Donasi dan Akun Donatur (IF-001). Subsistem ini hanya menyimpan salinan referensi yang diperlukan untuk komunikasi, bukan sumber identitas utama.  
*Catatan: Jangan membuat foreign key lintas database. Gunakan ID referensi eksternal.*

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID internal referensi di subsistem ini | Unik, auto-generated |
| `external_donor_id` | VARCHAR(64) | Tidak | REF | ID donatur dari API Penerimaan Donasi | Wajib, unik per sistem sumber; tidak boleh kosong |
| `display_label` | VARCHAR(255) | Ya | | Nama/label yang diizinkan ditampilkan | Maks 255 karakter; redaksi sesuai kebijakan privasi |
| `primary_email` | VARCHAR(255) | Ya | | Email kontak utama (jika tersedia & diizinkan) | Format email valid; opsional |
| `primary_phone` | VARCHAR(30) | Ya | | Nomor telepon/WhatsApp (jika tersedia) | Format E.164 atau lokal; opsional |
| `is_anonymous_display` | BOOLEAN | Tidak | | Apakah identitas ditampilkan secara anonim ke publik | Default false; terpisah dari preferensi komunikasi (BR-07) |
| `last_synced_at` | TIMESTAMP | Ya | | Waktu sinkronisasi terakhir dari API sumber | UTC |
| `created_at` | TIMESTAMP | Tidak | | Waktu record dibuat di subsistem ini | UTC, default now() |
| `updated_at` | TIMESTAMP | Tidak | | Waktu pembaruan terakhir | UTC |

#### 2.2 Preferensi Komunikasi (`communication_preference`)
**Sumber / Pemilik:** Subsistem ini. Menyimpan pilihan jenis kabar dan status opt-out (FR-020 s.d. FR-025, BR-01, BR-07).  
*Penting: Preferensi diperiksa ulang tepat sebelum pengiriman (bukan hanya saat daftar penerima dibuat).*

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID preferensi | Unik, auto-generated |
| `donor_ref_id` | UUID / BIGINT | Tidak | FK | Referensi ke donor_reference.id | Wajib ada |
| `message_type` | VARCHAR(50) | Tidak | | Jenis kabar (contoh: kabar_kampanye, bukti_donasi, rekap_tahunan, newsletter) | Nilai dari daftar yang disetujui BMTZ; enum/dictionary |
| `is_allowed` | BOOLEAN | Tidak | | Apakah donatur mengizinkan menerima jenis kabar ini | true = boleh kirim; false = opt-out |
| `opt_out_at` | TIMESTAMP | Ya | | Waktu permintaan berhenti menerima kabar | UTC; diisi saat is_allowed = false |
| `opt_out_source` | VARCHAR(50) | Ya | | Sumber permintaan opt-out (petugas, email_link, form, dll.) | Nilai terbatas |
| `opt_out_reason` | TEXT | Ya | | Alasan opt-out (jika disampaikan) | Opsional |
| `changed_by` | VARCHAR(100) | Ya | | User/sistem yang mengubah preferensi | Audit (FR-025) |
| `changed_at` | TIMESTAMP | Tidak | | Waktu perubahan terakhir | UTC |
| `created_at` | TIMESTAMP | Tidak | | Waktu record dibuat | UTC |

#### 2.3 Catatan Komunikasi (`communication_note`)
**Sumber / Pemilik:** Subsistem ini. Riwayat interaksi masuk/keluar per donatur (MOD-01, FR-001 s.d. FR-004, UC-01).

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID catatan | Unik, auto-generated |
| `donor_ref_id` | UUID / BIGINT | Ya | FK | Referensi donatur (jika teridentifikasi) | Nullable untuk interaksi anonim (BR-05) |
| `direction` | VARCHAR(10) | Tidak | | Arah komunikasi: IN (masuk) / OUT (keluar) | Enum: `IN` \| `OUT` |
| `channel` | VARCHAR(30) | Tidak | | Kanal (email, telepon, pesan, surat, dll.) | Nilai dari daftar kanal yang disepakati |
| `occurred_at` | TIMESTAMP | Tidak | | Waktu interaksi terjadi | UTC |
| `summary` | TEXT | Tidak | | Ringkasan isi komunikasi | Wajib; tidak menyimpan data sensitif berlebih |
| `officer_id` | VARCHAR(100) | Ya | | Petugas yang mencatat/menangani | ID user internal |
| `follow_up_status` | VARCHAR(30) | Ya | | Status tindak lanjut | Contoh: none, pending, done |
| `related_ticket_id` | UUID / BIGINT | Ya | FK | Tiket keluhan terkait (jika ada) | Opsional |
| `source` | VARCHAR(50) | Ya | | Sumber catatan (manual, integrasi, sistem) | Audit metadata (FR-004) |
| `created_at` | TIMESTAMP | Tidak | | Waktu record dibuat | UTC |
| `updated_at` | TIMESTAMP | Tidak | | Waktu pembaruan terakhir | UTC |
| `created_by` | VARCHAR(100) | Ya | | User yang membuat catatan | Audit |

#### 2.4 Tiket Keluhan / Pertanyaan (`complaint_ticket`)
**Sumber / Pemilik:** Subsistem ini. Pengelolaan pertanyaan dan keluhan (MOD-02, FR-010 s.d. FR-015, UC-02).

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID internal tiket | Unik |
| `ticket_number` | VARCHAR(30) | Tidak | UK | Nomor tiket unik yang ditampilkan | Format disepakati (mis. TK-YYYYMMDD-XXXX); unik |
| `donor_ref_id` | UUID / BIGINT | Ya | FK | Referensi donatur (jika teridentifikasi) | Nullable untuk anonim |
| `category` | VARCHAR(50) | Ya | | Kategori keluhan/pertanyaan | Dari daftar yang disepakati |
| `priority` | VARCHAR(20) | Tidak | | Prioritas | Enum: `low` \| `medium` \| `high` \| `urgent` (final dikonfirmasi klien) |
| `status` | VARCHAR(30) | Tidak | | Status tiket | Enum minimal: `Baru` \| `Diproses` \| `Menunggu Informasi` \| `Selesai` \| `Ditutup` (FR-012) |
| `channel` | VARCHAR(30) | Ya | | Kanal masuk keluhan | Sesuai daftar kanal |
| `summary` | TEXT | Tidak | | Ringkasan keluhan/pertanyaan | Wajib |
| `assignee_id` | VARCHAR(100) | Ya | | Petugas penanggung jawab | FR-011 |
| `sla_due_at` | TIMESTAMP | Ya | | Batas waktu penyelesaian (jika SLA disepakati) | UTC; FR-015 |
| `resolution_summary` | TEXT | Ya | | Ringkasan penyelesaian | Diisi saat status Selesai/Ditutup |
| `opened_at` | TIMESTAMP | Tidak | | Waktu tiket dibuat | UTC |
| `closed_at` | TIMESTAMP | Ya | | Waktu tiket ditutup | UTC |
| `created_by` | VARCHAR(100) | Ya | | Petugas yang membuat tiket | |
| `updated_at` | TIMESTAMP | Tidak | | Waktu pembaruan terakhir | UTC |

#### 2.5 Riwayat Tindak Lanjut Tiket (`ticket_activity`)
**Sumber / Pemilik:** Subsistem ini. Mencatat setiap tindakan pada tiket (FR-013).

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID aktivitas | Unik |
| `ticket_id` | UUID / BIGINT | Tidak | FK | Referensi ke complaint_ticket | Wajib |
| `activity_type` | VARCHAR(30) | Tidak | | Jenis aktivitas | Contoh: created, assigned, status_changed, note_added, closed |
| `old_value` | TEXT | Ya | | Nilai lama (mis. status sebelumnya) | Opsional |
| `new_value` | TEXT | Ya | | Nilai baru | Opsional |
| `note` | TEXT | Ya | | Catatan tindak lanjut | |
| `performed_by` | VARCHAR(100) | Ya | | Petugas yang melakukan | |
| `performed_at` | TIMESTAMP | Tidak | | Waktu aktivitas | UTC |

#### 2.6 Kampanye Referensi (`campaign_reference`)
**Sumber / Pemilik:** API Manajemen Kampanye Penghimpunan (IF-002). Hanya salinan referensi yang diperlukan.

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID internal | Unik |
| `external_campaign_id` | VARCHAR(64) | Tidak | REF | ID kampanye dari API sumber | Wajib, unik |
| `name` | VARCHAR(255) | Tidak | | Nama/label kampanye | Wajib |
| `status` | VARCHAR(30) | Ya | | Status relevan (aktif, selesai, dll.) | Dari API sumber |
| `last_synced_at` | TIMESTAMP | Ya | | Waktu sinkronisasi terakhir | UTC |
| `created_at` | TIMESTAMP | Tidak | | Waktu record dibuat | UTC |
| `updated_at` | TIMESTAMP | Tidak | | Waktu pembaruan | UTC |

#### 2.7 Kabar / Pesan (`message / campaign_update`)
**Sumber / Pemilik:** Subsistem ini. Draf dan naskah kabar penggunaan dana (MOD-04, FR-030 s.d. FR-038, UC-04, UC-05, UC-06). Angka penggunaan dana diambil dari API Pelaporan Publik (IF-004), bukan dihitung sendiri.

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID pesan/kabar | Unik |
| `campaign_ref_id` | UUID / BIGINT | Ya | FK | Kampanye terkait | Wajib untuk kabar penggunaan dana |
| `message_type` | VARCHAR(50) | Tidak | | Jenis (kabar_kampanye, bukti_donasi, rekap_tahunan, dll.) | Enum/dictionary |
| `title` | VARCHAR(255) | Ya | | Judul/subjek pesan | |
| `body` | TEXT | Tidak | | Isi naskah | Wajib; tidak boleh memuat data pribadi penerima manfaat yang tidak disetujui (BR-04, FR-033) |
| `version` | INTEGER | Tidak | | Versi naskah | Default 1; naik saat revisi |
| `status` | VARCHAR(30) | Tidak | | Status draf/persetujuan | Enum: `draft` \| `pending_approval` \| `approved` \| `rejected` \| `cancelled` (FR-034) |
| `fund_usage_source` | VARCHAR(100) | Ya | | Identitas sumber angka penggunaan dana | Referensi ke data dari API Pelaporan |
| `fund_usage_snapshot` | TEXT / JSON | Ya | | Snapshot angka/informasi yang digunakan saat pengiriman | Untuk audit; bukan sumber kebenaran |
| `created_by` | VARCHAR(100) | Ya | | Penyusun | |
| `approved_by` | VARCHAR(100) | Ya | | Penyetuju (jika alur persetujuan aktif) | |
| `approved_at` | TIMESTAMP | Ya | | Waktu disetujui | UTC |
| `rejection_note` | TEXT | Ya | | Catatan penolakan/revisi | |
| `created_at` | TIMESTAMP | Tidak | | Waktu dibuat | UTC |
| `updated_at` | TIMESTAMP | Tidak | | Waktu diperbarui | UTC |

#### 2.8 Item Pengiriman (`delivery_item`)
**Sumber / Pemilik:** Subsistem ini. Pekerjaan antrean per penerima (MOD-06, FR-050 s.d. FR-054, BR-02, BR-03, BR-08). Kunci untuk idempotensi dan pencegahan duplikasi.

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID item pengiriman | Unik |
| `message_id` | UUID / BIGINT | Tidak | FK | Referensi ke message | Wajib |
| `donor_ref_id` | UUID / BIGINT | Tidak | FK | Penerima | Wajib |
| `channel` | VARCHAR(30) | Tidak | | Kanal pengiriman (email, pesan, dll.) | Wajib |
| `recipient_address` | VARCHAR(255) | Ya | | Alamat tujuan (email/nomor) yang digunakan saat kirim | Disalin saat enqueue; untuk audit |
| `status` | VARCHAR(20) | Tidak | | Status pengiriman | Enum: `menunggu` \| `terkirim` \| `gagal` \| `dibatalkan` (BR-02, FR-036) |
| `idempotency_key` | VARCHAR(100) | Tidak | UK | Kunci unik untuk mencegah duplikasi | Unik; kombinasi message_id + donor_ref_id + channel (atau sejenis) |
| `attempt_count` | INTEGER | Tidak | | Jumlah percobaan pengiriman | Default 0 |
| `last_attempt_at` | TIMESTAMP | Ya | | Waktu percobaan terakhir | UTC |
| `sent_at` | TIMESTAMP | Ya | | Waktu berhasil terkirim | UTC |
| `error_code` | VARCHAR(50) | Ya | | Kode error dari provider (jika gagal) | |
| `error_message` | TEXT | Ya | | Pesan/alasan kegagalan yang tersedia | BR-08; jangan simpan data sensitif berlebih |
| `cancelled_reason` | VARCHAR(100) | Ya | | Alasan dibatalkan (opt-out, dll.) | Contoh: opt_out, invalid_address |
| `provider_message_id` | VARCHAR(100) | Ya | | ID pesan dari provider (jika ada) | Untuk pelacakan |
| `created_at` | TIMESTAMP | Tidak | | Waktu item dibuat di antrean | UTC |
| `updated_at` | TIMESTAMP | Tidak | | Waktu status terakhir berubah | UTC |

#### 2.9 Bukti Donasi & Rekapitulasi Tahunan (`donation_receipt_delivery`)
**Sumber / Pemilik data transaksi:** Subsistem lain. Pencatatan pengiriman bukti/rekap ada di subsistem ini (MOD-05, FR-040 s.d. FR-044, UC-07, UC-08).

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID record pengiriman bukti/rekap | Unik |
| `delivery_type` | VARCHAR(30) | Tidak | | Jenis: `bukti_donasi` \| `rekap_tahunan` | Enum |
| `donor_ref_id` | UUID / BIGINT | Tidak | FK | Penerima | Wajib |
| `source_reference` | VARCHAR(100) | Tidak | | Referensi transaksi/periode dari sistem sumber | Wajib; jangan mengarang data |
| `period_year` | INTEGER | Ya | | Tahun rekap (untuk rekapitulasi tahunan) | Contoh: 2026 |
| `channel` | VARCHAR(30) | Tidak | | Kanal pengiriman | |
| `status` | VARCHAR(20) | Tidak | | Status pengiriman | Enum: `menunggu` \| `terkirim` \| `gagal` \| `dibatalkan` |
| `idempotency_key` | VARCHAR(100) | Tidak | UK | Kunci anti-duplikasi | Unik per kombinasi tipe + sumber + donatur + kanal |
| `sent_at` | TIMESTAMP | Ya | | Waktu terkirim | UTC |
| `error_message` | TEXT | Ya | | Alasan gagal (jika ada) | |
| `created_at` | TIMESTAMP | Tidak | | Waktu dibuat | UTC |
| `updated_at` | TIMESTAMP | Tidak | | Waktu diperbarui | UTC |

#### 2.10 Audit Log (`audit_log`)
**Sumber / Pemilik:** Subsistem ini. Jejak audit aktivitas sensitif (FR-072, NFR-008, MOD-08).

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID log | Unik |
| `actor_id` | VARCHAR(100) | Ya | | User/sistem yang melakukan aksi | |
| `action` | VARCHAR(50) | Tidak | | Jenis aksi | Contoh: preference_changed, ticket_assigned, message_approved, config_changed |
| `entity_type` | VARCHAR(50) | Ya | | Jenis objek yang diubah | Contoh: communication_preference, complaint_ticket |
| `entity_id` | VARCHAR(64) | Ya | | ID objek yang diubah | |
| `old_value` | TEXT / JSON | Ya | | Nilai sebelum perubahan (redaksi sensitif) | |
| `new_value` | TEXT / JSON | Ya | | Nilai setelah perubahan (redaksi sensitif) | |
| `ip_address` | VARCHAR(45) | Ya | | Alamat IP (jika relevan) | |
| `result` | VARCHAR(20) | Ya | | Hasil aksi | `success` \| `failed` \| `denied` |
| `created_at` | TIMESTAMP | Tidak | | Waktu kejadian | UTC |

#### 2.11 Pengguna Internal (`internal_user`) — Ringkas
Dikelola sesuai kebijakan autentikasi & otorisasi (MOD-08, FR-070, FR-071). Detail skema user/role dapat mengikuti standar yang dipakai tim (mis. integrasi SSO atau tabel lokal). Field minimal yang relevan:

| Field / Atribut | Tipe Data | Nullable | Key | Deskripsi | Validasi / Aturan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | UUID / BIGINT | Tidak | PK | ID user | Unik |
| `username / email` | VARCHAR(100) | Tidak | UK | Identitas login | Unik |
| `full_name` | VARCHAR(150) | Ya | | Nama tampilan | |
| `role` | VARCHAR(50) | Tidak | | Peran (petugas, penyusun, penyetuju, admin, pimpinan) | Sesuai kelas pengguna SRS 2.3 |
| `is_active` | BOOLEAN | Tidak | | Status aktif | Default true |
| `created_at` | TIMESTAMP | Tidak | | Waktu dibuat | UTC |
| `updated_at` | TIMESTAMP | Tidak | | Waktu diperbarui | UTC |

> **Catatan:** Password hash / secret tidak boleh disimpan di repository. Gunakan mekanisme autentikasi yang aman sesuai NFR.

### 3. Daftar Nilai (Enum) yang Direkomendasikan
Nilai di bawah masih perlu dikonfirmasi dengan klien. Disusun agar konsisten dengan status yang disebut di SRS.

- **Status Tiket Keluhan:** `Baru` | `Diproses` | `Menunggu Informasi` | `Selesai` | `Ditutup`
- **Status Item Pengiriman:** `menunggu` | `terkirim` | `gagal` | `dibatalkan`
- **Status Kabar / Pesan:** `draft` | `pending_approval` | `approved` | `rejected` | `cancelled`
- **Jenis Kabar (`message_type`) — contoh awal:** `kabar_kampanye` | `bukti_donasi` | `rekap_tahunan` | `newsletter` | `lainnya`
- **Arah Komunikasi:** `IN` | `OUT`
- **Prioritas Tiket (contoh):** `low` | `medium` | `high` | `urgent`

### 4. Aturan Validasi & Integritas Umum
- Preferensi komunikasi (`is_allowed`) harus diperiksa ulang tepat sebelum setiap pengiriman per penerima (BR-01, FR-022, NFR-006).
- Idempotency key pada `delivery_item` dan `donation_receipt_delivery` wajib unik agar retry tidak menghasilkan pesan ganda (BR-03, FR-037, FR-044, NFR-005).
- Pilihan anonim (`is_anonymous_display`) terpisah dari preferensi menerima/menolak kabar (BR-07, FR-023).
- Data dari API eksternal divalidasi sebelum digunakan; kegagalan API tidak boleh dianggap sebagai data kosong yang valid (SRS 6.4).
- Timestamp disimpan UTC; tampilan mengikuti zona waktu yang disepakati.
- Minimalkan penyimpanan data pribadi; batasi isi log dan error message (SRS 9.2, NFR-002, NFR-012).
- Tidak ada foreign key yang melintasi batas subsistem; hanya ID referensi eksternal (SRS 2.5, 9.2).

### 5. Catatan untuk Tim & Klien
Data Dictionary ini merupakan turunan dari SRS v0.1 dan masih berstatus draf. Sebelum dipakai sebagai baseline desain database:
- Validasi nama field, tipe data, dan enum dengan klien serta dosen pembimbing.
- Konfirmasi daftar jenis kabar, kanal, status tiket, dan aturan SLA.
- Sinkronkan kontrak field dengan OpenAPI / spesifikasi API dari kelompok hulu (Penerimaan Donasi, Kampanye, Pelaporan Dana, dll.).
- Tentukan kebijakan retensi, penghapusan, dan koreksi data bersama pihak kepatuhan.
- Gunakan data sintetis sampai dokumen pemrosesan data dan NDA ditandatangani.