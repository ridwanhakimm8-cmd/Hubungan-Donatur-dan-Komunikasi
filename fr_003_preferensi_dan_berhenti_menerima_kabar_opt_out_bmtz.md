# FR.003 – Preferensi dan Berhenti Menerima Kabar (Opt-Out)

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.003 – Preferensi dan Berhenti Menerima Kabar (Opt-Out) pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini berfungsi mengelola hak preferensi donatur terkait jenis penerimaan pesan, mengelola permintaan opt-out, dan secara otomatis melakukan validasi tepat sebelum pengiriman pesan massal dilakukan.

## 2. Deskripsi Fungsional

Sistem harus menyimpan preferensi komunikasi per donatur untuk setiap jenis kabar (misal: Kabar Kampanye, Rekap Tahunan, Bukti Donasi). Pilihan opt-out (berhenti menerima kabar) dikelola secara terpisah dan independen dari status anonimitas donatur. Sistem wajib mengeksekusi pemeriksaan preferensi terbaru secara otomatis pada saat pemrosesan antrean pengiriman pesan.

## 3. User Stories

### US-OPT-001 (Mengelola Preferensi Donatur)

Sebagai Petugas / Donatur, saya ingin memperbarui preferensi penerimaan kabar, sehingga saya hanya menerima komunikasi yang diizinkan.

**Acceptance Criteria (Utama):**

* Diberikan status opt-out diperbarui pada jenis kabar tertentu, ketika disimpan, maka preferensi terbaru tersimpan dalam basis data beserta log waktu pembaruannya.

### US-OPT-002 (Pemeriksaan Otomatis Saat Pengiriman)

Sebagai Sistem, saya ingin memeriksa preferensi donatur tepat sebelum pesan dikirim, sehingga pesan tidak terkirim kepada donatur yang telah memilih opt-out.

**Acceptance Criteria (Utama):**

* Diberikan donatur telah opt-out setelah antrean dibuat, ketika worker antrean memproses pengiriman, maka sistem membatalkan status pengiriman untuk donatur tersebut dengan status "Dibatalkan".

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Pengaturan Preferensi Donatur

* **Fungsionalitas Utama:** Sakelar (toggle) pilihan jenis kabar, pencatatan alasan opt-out, dan riwayat pembaruan.

* **Peran Pengguna:** Petugas Layanan Donatur, Administrator.

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan | 
| ----- | ----- | ----- | ----- | 
| Kabar Kampanye | Toggle Switch | Boolean (Aktif/Nonaktif) | Izin pengiriman kabar penggunaan dana | 
| Rekap Tahunan | Toggle Switch | Boolean (Aktif/Nonaktif) | Izin pengiriman rekap tahunan | 
| Sumber Permintaan | Dropdown | Option (Pesan Donatur, Sistem Auto, Petugas) | Diisi saat perubahan | 
| Catatan Alasan | Text Input | User Input | Opsional | 

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran | 
| ----- | ----- | ----- | ----- | ----- | 
| BR-01 Check Opt-out | Pengiriman Pesan | Preferensi wajib diperiksa real-time saat pengiriman per penerima | "Pengiriman dibatalkan: Donatur telah Opt-Out." | Sistem | 
| BR-07 Anonimitas | Status Anonim | Perubahan status anonim donatur TIDAK boleh mengubah status preferensi komunikasi | \- | Sistem | 

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-OPT-001 Integritas Data:** Pemeriksaan preferensi dilakukan secara independen sebelum pengeksekusian API provider pesan.

## 7. Ketergantungan

* Modul Pengiriman Massal (FR.004 & FR.006).

## 8. Asumsi

* Donatur dapat mengajukan opt-out melalui petugas internal maupun tautan mandiri (jika tersedia).

## 9. Isu Terbuka

* Definisi jenis-jenis kabar komersial vs kabar informatif wajib (seperti bukti donasi).

## 10. Pertimbangan Masa Depan

* Halaman Self-Service Unsubscribe publik bagi donatur.

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis | 
| ----- | ----- | ----- | 
| TS-OPT-CHECK-001 | Pengiriman berhasil untuk donatur yang memilih menerima kabar | Happy Path | 
| TS-OPT-CHECK-002 | Pengiriman otomatis dibatalkan untuk donatur status opt-out | Negative/Edge Case | 

## 12. Alur Proses (Flowchart)

```
+-------------------+
| Worker Antrean    |
|  Proses Penerima  |
+---------+---------+
          |
          v
+-------------------+
| Ambil Preferensi  |
| Terbaru dari DB   |
+---------+---------+
          |
          v
/-------------------\
|  Donatur Menerima |
|    Jenis Kabar?   |
\                   /
 \---------+-------/
           |
           +-----------------------+
           | Tidak (Opt-Out)       | Ya
           v                       v
+-------------------+   +-------------------+
| Tandai Status:    |   | Kunjungi Provider |
|    "Dibatalkan"   |   |  & Kirim Pesan    |
+---------+---------+   +---------+---------+
          |                       |
          +-----------------------+
          |
          v
+-------------------+
| Selesai Penerima  |
+-------------------+
```