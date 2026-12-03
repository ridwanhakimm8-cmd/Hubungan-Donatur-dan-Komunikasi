# FR.006 – Antrean, Status, dan Pemulihan Pengiriman

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.006 – Antrean, Status, dan Pemulihan Pengiriman pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini bertindak sebagai infrastruktur pemrosesan pengiriman massal berbasis antrean (background queue) di latar belakang yang aman dari kegagalan parsial.

## 2. Deskripsi Fungsional

Sistem harus mengolah pekerjaan pengiriman massal secara bertahap melalui sistem antrean (worker queue). Setiap item penerima diberi identitas unik dan dicatat statusnya secara individual (Menunggu, Terkirim, Gagal, Dibatalkan). Jika terjadi kegagalan sistem/koneksi di tengah jalan, fitur pemulihan (retry) hanya akan memproses ulang item yang gagal/belum terkirim tanpa menggandakan pesan yang sudah terkirim sukses.

## 3. User Stories

### US-QUEUE-001 (Pemrosesan Antrean Latar Belakang)

Sebagai Sistem, saya ingin memproses pengiriman massal melalui antrean latar belakang, sehingga aplikasi tetap responsif dan tidak mengalami timeout.

**Acceptance Criteria (Utama):**

* Diberikan pekerjaan pengiriman massal diajukan, maka sistem memecah pekerjaan menjadi antrean item per penerima dan memprosesnya secara bertahap.

### US-QUEUE-002 (Pemulihan Kegagalan Pengiriman / Retry)

Sebagai Administrator / Petugas, saya ingin memicu pengulangan (retry) pada antrean yang gagal, sehingga pesan yang gagal dikirim dapat diproses ulang tanpa mengirim ulang pesan yang telah sukses.

**Acceptance Criteria (Utama):**

* Diberikan suatu pekerjaan pengiriman mengalami kegagalan parsial, ketika dipicu retry, sistem hanya mengeksekusi pengiriman ulang pada penerima berstatus "Gagal".

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Pemantauan & Antrean Pengiriman

* **Fungsionalitas Utama:** Grafik progres antrean, tabel status per penerima, dan tombol aksi pemulihan (retry job).

* **Peran Pengguna:** Administrator Sistem, Supervisor.

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan | 
| ----- | ----- | ----- | ----- | 
| Job ID | Text (Display) | System ID | ID Pekerjaan pengiriman | 
| Status Pekerjaan | Badge / Label | Status (Processing, Completed, Failed) | Status progres umum | 
| Status Per Penerima | Dropdown Filter | Option (Menunggu, Terkirim, Gagal, Dibatalkan) | Filter riwayat pengiriman per item | 
| Tombol "Retry Failed" | Button | Aksi | Memproses ulang item gagal saja | 

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran | 
| ----- | ----- | ----- | ----- | ----- | 
| BR-02 Status Item | Pencatatan Penerima | Status wajib dicatat per penerima: Menunggu, Terkirim, Gagal, Dibatalkan | \- | Sistem | 
| BR-03 Idempotensi | Pemulihan (Retry) | Pengeksekusian retry DILARANG mengirimkan ulang pesan pada penerima berstatus 'Terkirim' | \- | Sistem | 

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-QUEUE-001 Keandalan:** Worker antrean dapat dipulihkan (resume) kembali secara aman setelah mengalami server crash atau restart.

* **NFR-QUEUE-002 Rate Limiting:** Pengiriman dibatasi kecepatannya sesuai batas limitasi (rate limit) penyedia layanan komunikasi.

## 7. Ketergantungan

* Library / Service Message Broker Queue (misal: Redis / RabbitMQ / database queue).

* Penyedia API Email / Pesan Eksternal.

## 8. Asumsi

* Kapasitas antrean dirancang untuk menangani beban puncak pesan massal BMTZ.

## 9. Isu Terbuka

* Kebijakan batas maksimal percobaan ulang (max retry attempts) sebelum item ditandai permanen gagal.

## 10. Pertimbangan Masa Depan

* Pembagian antrean berbasis prioritas (High/Low Priority Queue).

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis | 
| ----- | ----- | ----- | 
| TS-QUEUE-RUN-001 | Pemrosesan antrean bertahap berjalan sukses per penerima | Happy Path | 
| TS-QUEUE-RETRY-001 | Eksekusi retry hanya memproses item gagal dan melewati item sukses | Idempotency / Recovery | 

## 12. Alur Proses (Flowchart)

```
+-------------------+
| Pekerjaan Masuk   |
|  Ke Queue Job     |
+---------+---------+
          |
          v
+-------------------+
| Worker Ambil Item |
|    Per Penerima   |
+---------+---------+
          |
          v
/-------------------\
| Status Item       |
| Sudah 'Terkirim'? |
\                   /
 \---------+-------/
           |
           +-----------------------+
           | Ya (Lewati)           | Tidak
           v                       v
+-------------------+   /-------------------\
| Abort / Skip Item |   | Periksa Opt-Out   |
+-------------------+   \         +         /
                                  |
                        +---------+---------+
                        | Izin Ada          | Opt-Out
                        v                   v
                +---------------+   +---------------+
                | Kirim Pesan   |   | Ubah Status:  |
                +-------+-------+   | 'Dibatalkan'  |
                        |           +---------------+
                /-------+-------\
               / Hasil Kirim?    \
              /                   \
             +---------+-----------+
             | Sukses  | Gagal
             v         v
     +-----------+ +-----------+
     | Ubah:     | | Ubah:     |
     | 'Terkirim'| | 'Gagal'   |
     +-----------+ +-----------+

```