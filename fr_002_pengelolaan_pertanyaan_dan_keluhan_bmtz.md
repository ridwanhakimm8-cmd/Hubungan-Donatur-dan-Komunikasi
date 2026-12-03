# FR.002 – Pengelolaan Pertanyaan dan Keluhan

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.002 – Pengelolaan Pertanyaan dan Keluhan pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini memfasilitasi pembuatan, penugasan, pemantauan, dan penyelesaian tiket pertanyaan/keluhan donatur agar ditangani secara terstruktur dan terukur.

## 2. Deskripsi Fungsional

Sistem harus memungkinkan petugas membuat tiket baru dengan nomor identifikasi unik (ticket ID), mencatat detail kendala, menetapkan tingkat prioritas, dan menugaskannya kepada petugas/supervisor terkait. Sistem menyediakan alur perubahan status tiket (Baru, Diproses, Menunggu Informasi, Selesai, Ditutup), pencatatan tindakan solusi, serta filter pencarian tiket yang belum selesai.

## 3. User Stories

### US-TICKET-001 (Membuat Tiket Keluhan Baru)

Sebagai Petugas Layanan Donatur, saya ingin membuat tiket pertanyaan/keluhan donatur dengan nomor unik, sehingga kendala donatur dapat didokumentasikan dan ditindaklanjuti.

**Acceptance Criteria (Utama):**

* Diberikan saya mengisi detail kendala, tanggal masuk, kanal, dan prioritas, ketika saya mengklik tombol buat tiket, maka sistem menerbitkan tiket baru dengan ID unik dan status "Baru".

### US-TICKET-002 (Menugaskan dan Memperbarui Status Tiket)

Sebagai Supervisor / Petugas, saya ingin menugaskan penanggung jawab dan memperbarui status tiket, sehingga alur penyelesaian kendala terkoordinasi.

**Acceptance Criteria (Utama):**

* Diberikan saya memilih petugas penanggung jawab dan mengubah status tiket menjadi "Diproses" atau "Selesai", ketika disimpan, maka sistem mencatat pembaruan status dan solusi dalam log tiket.

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Manajemen Tiket Keluhan

* **Fungsionalitas Utama:** Tabel daftar tiket, filter status/petugas, tombol buat tiket baru, dan modal penanganan tiket.

* **Peran Pengguna:** Petugas Layanan Donatur, Supervisor.

* **Fitur Kunci:**

  * Penanda visual status tiket (Baru, Diproses, Selesai, Ditutup).

  * Filter cepat tiket yang belum selesai (open tickets).

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan | 
| ----- | ----- | ----- | ----- | 
| Nomor Tiket | Text (Disabled) | Auto-generated ID | ID Unik sistem (misal: TKT-202611-001) | 
| Donatur | Autocomplete | User Input / API Hulu | Referensi donatur | 
| Kategori Kendala | Dropdown | Option (Donasi, Akun, Laporan, Lainnya) | Wajib diisi | 
| Prioritas Tiket | Dropdown | Option (Rendah, Sedang, Tinggi) | Wajib diisi | 
| Penanggung Jawab | Dropdown | Daftar Petugas Internal | Wajib diisi saat penugasan | 
| Status Tiket | Dropdown | Option (Baru, Diproses, Menunggu Informasi, Selesai, Ditutup) | Default: Baru | 
| Detail Solusi | Textarea | User Input | Wajib diisi saat status "Selesai" | 

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran | 
| ----- | ----- | ----- | ----- | ----- | 
| Status Selesai | Penutupan tiket | Wajib mengisi Detail Solusi sebelum mengubah status menjadi "Selesai" | "Detail solusi wajib diisi sebelum menyelesaikan tiket." | Petugas | 
| ID Tiket | Identifier Unik | Diterbitkan otomatis oleh sistem, tidak dapat diubah | - | Sistem | 
| Penugasan | Penanggung Jawab | Petugas yang ditunjuk harus pengguna aktif | "Petugas penanggung jawab tidak aktif." | Supervisor | 

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-TKT-001 Keamanan:** Tiket hanya dapat diubah oleh petugas yang ditugaskan atau supervisor.

* **NFR-TKT-002 Keterlacakan:** Setiap perubahan status dan penugasan dicatat dalam log sejarah tiket.

## 7. Ketergantungan

* Module Pengguna internal untuk daftar akun petugas/supervisor.

## 8. Asumsi

* Target waktu penyelesaian (SLA) disesuaikan dengan aturan operasional BMTZ yang berlaku.

## 9. Isu Terbuka

* Mekanisme penandaan otomatis tiket yang melewati target SLA (eskalasi).

## 10. Pertimbangan Masa Depan

* Integrasi notifikasi otomatis via WhatsApp/Email ke donatur saat status tiket berubah.

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis | 
| ----- | ----- | ----- | 
| TS-TKT-CREATE-001 | Membuat tiket baru dengan data valid | Happy Path | 
| TS-TKT-RESOLVE-001 | Menyelesaikan tiket dengan mengisi detail solusi | Happy Path | 
| TS-TKT-RESOLVE-002 | Menyelesaikan tiket tanpa mengisi detail solusi | Negative | 

## 12. Alur Proses (Flowchart)

```
+-------------------+
|       Mulai       |
+---------+---------+
          |
          v
+-------------------+
|  Terima Keluhan   |
+---------+---------+
          |
          v
+-------------------+
| Buat Tiket Baru   |
| (Status: Baru)    |
+---------+---------+
          |
          v
+-------------------+
| Ditugaskan ke     |
| Petugas / SPV     |
+---------+---------+
          |
          v
+-------------------+
| Ubah Status Ke    |
|   'Diproses'      |
+---------+---------+
          |
          v
/-------------------\
| Solusi Ditemukan? |
\                   /
 \---------+-------/
           |
           +-----------------------+
           | Tidak                 | Ya
           v                       v
+-------------------+   +-------------------+
| Perbarui Catatan  |   | Isi Detail Solusi |
| & Minta Informasi |   +---------+---------+
+---------+---------+             |
          |                       v
          |             +-------------------+
          |             |  Ubah Status Ke   |
          |             | 'Selesai/Ditutup' |
          |             +---------+---------+
          |                       |
          +-----------------------+
          |
          v
+-------------------+
|      Selesai      |
+-------------------+

```