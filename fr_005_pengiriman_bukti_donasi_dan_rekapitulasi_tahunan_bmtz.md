# FR.005 – Pengiriman Bukti Donasi dan Rekapitulasi Tahunan

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.005 – Pengiriman Bukti Donasi dan Rekapitulasi Tahunan pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini berfungsi memproses pengiriman dokumen resmi bukti transaksi dan rekapitulasi tahunan kepada donatur berbasis data transaksional yang valid.

## 2. Deskripsi Fungsional

Sistem harus menyediakan alur pengiriman dokumen bukti donasi dan rekapitulasi tahunan melalui kanal terkonfirmasi (Email/Pesan). Data transaksi bersumber langsung dari subsistem pemilik transaksi. Setiap proses pengiriman mencatat status terperinci per penerima dan mencegah pengiriman dokumen duplikat.

## 3. User Stories

### US-DOC-001 (Kirim Bukti Donasi / Rekap Tahunan)

Sebagai Petugas / Sistem, saya ingin memicu pengiriman bukti donasi atau rekapitulasi tahunan kepada donatur, sehingga donatur menerima dokumen resmi transaksi mereka.

**Acceptance Criteria (Utama):**

* Diberikan data transaksi sah tersedia, ketika pengiriman dipicu, maka sistem menyusun dokumen dan mengirimkannya ke kanal donatur serta mencatat log pengiriman.

* Diberikan pengulangan pengiriman dipicu kembali untuk transaksi yang sama, maka sistem menolak pengiriman ulang duplikat.

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Pengiriman Bukti & Rekap Donasi

* **Fungsionalitas Utama:** Pencarian transaksi donatur, tombol pemicu kirim bukti/rekap, dan tabel log status pengiriman.

* **Peran Pengguna:** Petugas Layanan Donatur, Administrator.

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan | 
| ----- | ----- | ----- | ----- | 
| ID Transaksi / Tahun | Text Input / Select | Datetime / ID Transaksi | Referensi data transaksi | 
| Kanal Pengiriman | Dropdown | Option (Email, WhatsApp) | Kanal pilihan donatur | 
| Tombol "Kirim Dokumen" | Button | Aksi | Memicu pekerjaan pengiriman | 

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran | 
| ----- | ----- | ----- | ----- | ----- | 
| Idempotensi | Pengiriman Duplikat | Dokumen bukti/rekap dengan ID Transaksi yang sama dan status 'Terkirim' tidak boleh dikirim ulang secara tidak disengaja | "Dokumen bukti transaksi sudah pernah terkirim." | Sistem | 

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-DOC-001 Integritas Transaksi:** Data transaksi wajib merujuk secara konsisten pada API Penerimaan Donasi.

## 7. Ketergantungan

* IF-001: API Penerimaan Donasi dan Akun Donatur.

## 8. Asumsi

* Format dan template PDF/dokumen rekapitulasi telah terdefinisi secara baku.

## 9. Isu Terbuka

* Batas ukuran lampiran dokumen PDF yang diizinkan penyedia layanan pesan.

## 10. Pertimbangan Masa Depan

* Tautan unduh langsung mandiri (download link) via SMS/WhatsApp.

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis | 
| ----- | ----- | ----- | 
| TS-DOC-SEND-001 | Pengiriman bukti donasi sukses pada transaksi valid | Happy Path | 
| TS-DOC-DUP-001 | Pencegahan pengiriman duplikat pada pengulangan proses | Negative | 

## 12. Alur Proses (Flowchart)

```
+-------------------+
|       Mulai       |
+---------+---------+
          |
          v
+-------------------+
| Ambil Data        |
| Transaksi Donasi  |
+---------+---------+
          |
          v
/-------------------\
| Dokumen Sudah     |
| Terkirim?         |
\                   /
 \---------+-------/
           |
           +-----------------------+
           | Ya (Cegah Duplikat)   | Tidak
           v                       v
+-------------------+   +-------------------+
| Tampilkan Pesan   |   | Buat Dokumen &    |
| 'Sudah Terkirim'  |   | Kirim via Provider|
+-------------------+   +---------+---------+
                                  |
                                  v
                        +-------------------+
                        | Catat Log & Status|
                        +---------+---------+
                                  |
                                  v
                        +-------------------+
                        |      Selesai      |
                        +-------------------+
```