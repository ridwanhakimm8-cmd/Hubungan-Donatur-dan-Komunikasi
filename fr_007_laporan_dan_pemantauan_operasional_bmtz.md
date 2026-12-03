# FR.007 – Laporan dan Pemantauan Operasional

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.007 – Laporan dan Pemantauan Operasional pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini menyajikan dashboard analisis data operasional komunikasi dan penanganan keluhan bagi pimpinan dan supervisor.

## 2. Deskripsi Fungsional

Sistem harus menyediakan dashboard laporan ringkasan volume pengiriman pesan (Terkirim, Gagal, Dibatalkan), rekapitulasi status tiket keluhan, serta analisis waktu penyelesaian tiket. Seluruh tampilan laporan wajib menerapkan pembatasan hak akses untuk melindungi data pribadi sensitif.

## 3. User Stories

### US-REP-001 (Melihat Laporan Operasional Komunikasi)

Sebagai Pimpinan / Supervisor, saya ingin melihat laporan statistik pengiriman pesan dan status keluhan per periode, sehingga saya dapat mengevaluasi kinerja layanan donatur.

**Acceptance Criteria (Utama):**

* Diberikan saya memilih periode rentang tanggal, ketika sistem memuat laporan, maka ditampilkan grafik statistik pesan terkirim/gagal dan ringkasan status tiket.

* Diberikan pengguna tanpa hak akses pimpinan mencoba membuka halaman, maka sistem menolak akses.

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Dashboard Laporan Operasional

* **Fungsionalitas Utama:** Card metrik utama (Total Terkirim, Total Gagal, Tiket Open), grafik tren pengiriman, dan filter periode tanggal.

* **Peran Pengguna:** Pimpinan, Supervisor.

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan | 
| ----- | ----- | ----- | ----- | 
| Rentang Tanggal | Date Range Picker | Datetime Input | Filter periode laporan | 
| Metrik Pengiriman | Card Display | Agregat Data Sistem | Total Terkirim, Gagal, Dibatalkan | 
| Statistik Tiket | Chart / Table | Agregat Data Tiket | Tiket Baru, Diproses, Selesai | 

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran | 
| ----- | ----- | ----- | ----- | ----- | 
| Privasi Laporan | Akses Data | Laporan pimpinan hanya menyajikan data agregat dan menyamarkan data pribadi detail | "Akses laporan dibatasi." | Pimpinan | 

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-REP-001 Keamanan:** Penyajian data laporan tunduk pada aturan pembatasan akses data pribadi.

## 7. Ketergantungan

* Modul Pengelolaan Tiket (FR.002) dan Modul Antrean Pengiriman (FR.006).

## 8. Asumsi

* Data agregat dihitung secara real-time atau berkala melalui pemroses latar belakang.

## 9. Isu Terbuka

* Format ekspor laporan (PDF / Excel).

## 10. Pertimbangan Masa Depan

* Pengiriman laporan ringkasan mingguan otomatis via email ke Pimpinan.

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis | 
| ----- | ----- | ----- | 
| TS-REP-VIEW-001 | Menampilkan statistik laporan operasional sesuai periode valid | Happy Path | 
| TS-REP-AUTH-001 | Penolakan akses laporan operasional bagi peran tidak berwenang | Negative | 

## 12. Alur Proses (Flowchart)

```
+-------------------+
|       Mulai       |
+---------+---------+
          |
          v
+-------------------+
| Pilih Filter      |
| Rentang Tanggal   |
+---------+---------+
          |
          v
/-------------------\
|  Memiliki Hak     |
| Akses Laporan?    |
\                   /
 \---------+-------/
           |
           +-----------------------+
           | Tidak                 | Ya
           v                       v
+-------------------+   +-------------------+
| Tampilkan Error   |   | Agregasi Data     |
| 403 Forbidden     |   | Pesan & Tiket     |
+-------------------+   +---------+---------+
                                  |
                                  v
                        +-------------------+
                        | Tampilkan Dashboard|
                        |   & Grafik Metrik |
                        +---------+---------+
                                  |
                                  v
                        +-------------------+
                        |      Selesai      |
                        +-------------------+
```