# FR.001 – Riwayat Komunikasi Donatur

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.001 – Riwayat Komunikasi Donatur pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini memungkinkan petugas layanan donatur melihat, mencatat, dan menelusuri seluruh riwayat interaksi atau percakapan (baik masuk maupun keluar) yang terhubung dengan donatur tertentu untuk memastikan kesinambungan informasi.

## 2. Deskripsi Fungsional

Sistem harus menyediakan media pencatatan dan penelusuran interaksi komunikasi donatur berbasis pencarian ID atau Nama Donatur. Setiap catatan komunikasi menyimpan informasi tanggal/waktu, kanal komunikasi, arah komunikasi (masuk/keluar), ringkasan pesan, identitas petugas yang melayani, serta status tindak lanjut. Sistem juga menyediakan filter pencarian berdasarkan rentang tanggal, kanal, dan status.

## 3. User Stories

### US-HIST-001 (Melihat Riwayat Komunikasi Donatur)

Sebagai Petugas Layanan Donatur, saya ingin melihat daftar riwayat komunikasi seorang donatur, sehingga saya mengetahui konteks percakapan sebelumnya.

**Acceptance Criteria (Utama):**

* Diberikan saya memilih seorang donatur, ketika sistem menampilkan halaman detail donatur, maka seluruh riwayat komunikasi masuk dan keluar yang terkait dengan donatur tersebut ditampilkan secara kronologis.

* Diberikan donatur belum memiliki riwayat komunikasi, ketika halaman dibuka, maka sistem menampilkan pesan bahwa riwayat komunikasi belum tersedia.

### US-HIST-002 (Mencatat Interaksi Komunikasi)

Sebagai Petugas Layanan Donatur, saya ingin mencatat interaksi masuk atau keluar secara manual, sehingga riwayat layanan donatur selalu diperbarui.

**Acceptance Criteria (Utama):**

* Diberikan saya mengisi formulir pencatatan interaksi dengan tanggal, kanal, ringkasan, dan status tindak lanjut yang valid, ketika saya mengklik tombol simpan, maka data tersimpan dan muncul di riwayat donatur.

* Diberikan saya mengosongkan kolom wajib (seperti kanal atau ringkasan), ketika saya mencoba menyimpan, maka sistem menolak penyimpanan dan menampilkan pesan validasi error.

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Riwayat Komunikasi Donatur

* **Fungsionalitas Utama:** Pencarian donatur, pencatatan interaksi baru, filter riwayat, dan daftar kronologis percakapan.

* **Peran Pengguna:** Petugas Layanan Donatur, Supervisor.

* **Fitur Kunci:**

  * Pencarian instan donatur berbasis API.

  * Filter riwayat berdasarkan rentang tanggal, kanal (Email, WhatsApp, Telepon, Tatap Muka), dan status tindak lanjut.

  * Form modal pencatatan interaksi baru.

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan |
| :--- | :--- | :--- | :--- |
| Search Donatur | Autocomplete / Select | User Input / API Hulu | Wajib diisi / dipilih |
| Kanal Komunikasi | Dropdown | Option (Email, WhatsApp, Telepon, Lainnya) | Wajib diisi |
| Arah Komunikasi | Radio Button | Option (Masuk, Keluar) | Wajib diisi |
| Tanggal & Waktu | Datetime Picker | Datetime System | Default waktu saat ini, wajib diisi |
| Ringkasan Pesan | Textarea | User Input | Wajib diisi |
| Status Tindak Lanjut | Dropdown | Option (Selesai, Perlu Tindak Lanjut) | Wajib diisi |
| Tombol "Simpan" | Button | Aksi | Submit pencatatan interaksi |

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran |
| :--- | :--- | :--- | :--- | :--- |
| Identitas Donatur | Referensi Donatur | Harus terdaftar pada API Akun Donatur | "Donatur tidak ditemukan." | Petugas |
| Kanal Komunikasi | Media interaksi | Wajib dipilih dari daftar yang valid | "Kanal komunikasi wajib dipilih." | Petugas |
| Ringkasan Pesan | Catatan percakapan | Minimal 5 karakter, tidak boleh kosong | "Ringkasan pesan minimal 5 karakter." | Petugas |
| Otorisasi Data | Akses data sensitif | Sesuai dengan batasan peran | "Anda tidak memiliki akses melihat riwayat ini." | Semua |

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-HIST-001 Keamanan:** Hak akses membaca dan mencatat riwayat dibatasi berbasis otorisasi peran (RBAC).

* **NFR-HIST-002 Auditabilitas:** Sistem mencatat identitas petugas, sumber data, dan timestamp pembuatan/pembaruan catatan.

* **NFR-HIST-003 Kinerja:** Hasil pencarian riwayat donatur dimuat dalam waktu < 2 detik untuk 100 entri pertama.

## 7. Ketergantungan

* IF-001: Contract API dari Subsistem Penerimaan Donasi dan Akun Donatur untuk referensi identitas donatur.

* Framework backend dan basis data subsistem Hubungan Donatur.

## 8. Asumsi

* Data master donatur dikelola penuh oleh subsistem hulu (Penerimaan Donasi dan Akun Donatur).

* Petugas layanan internal memiliki sesi login yang aktif dan sah.

## 9. Isu Terbuka

* Batasan retensi waktu penyimpanan log riwayat percakapan lama.

* Integrasi otomatis balasan masuk pesan instan (WhatsApp/Email) tanpa pencatatan manual.

## 10. Pertimbangan Masa Depan

* Fitur pencarian teks penuh (full-text search) pada isi ringkasan percakapan.

* Integrasi Omnichannel Widget langsung dari penyedia layanan pesan.

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis |
| :--- | :--- | :--- |
| TS-HIST-VIEW-001 | Menampilkan riwayat komunikasi donatur yang valid | Happy Path |
| TS-HIST-ADD-001 | Mencatat interaksi baru dengan data lengkap | Happy Path |
| TS-HIST-VALID-001 | Mengosongkan kolom ringkasan saat mencatat interaksi | Negative |
| TS-HIST-AUTH-001 | Mengakses riwayat tanpa hak akses peran yang sesuai | Negative |

## 12. Alur Proses (Flowchart)

```
+-------------------+
|       Mulai       |
+---------+---------+
          |
          v
+-------------------+
|  Pilih Donatur    |
+---------+---------+
          |
          v
+-------------------+
| Ambil Data API    |
|   Akun Donatur    |
+---------+---------+
          |
          v
+-------------------+
| Tampilkan Riwayat |
|    Komunikasi     |
+---------+---------+
          |
          +-----------------------+
          |                       |
          v (Lihat/Filter)        v (Tambah Catatan Baru)
+-------------------+   +-------------------+
|  Terapkan Filter  |   | Isi Form Catatan  |
|  Kanal/Tanggal    |   +---------+---------+
+---------+---------+             |
          |                       v
          |             /-------------------\
          |            /  Validasi Input?    \
          |            \                     /
          |             \---------+---------/
          |                       |
          |             +---------+---------+
          |             | Tidak             | Ya
          |             v                   v
          |     +---------------+   +-------------------+
          |     | Tampilkan     |   | Simpan Catatan    |
          |     | Pesan Error   |   | Ke Database       |
          |     +---------------+   +---------+---------+
          |                                   |
          +-----------------------------------+
          |
          v
+-------------------+
|      Selesai      |
+-------------------+
```