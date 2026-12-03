# FR.004 – Penyusunan dan Pengiriman Kabar Penggunaan Dana

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.004 – Penyusunan dan Pengiriman Kabar Penggunaan Dana pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini memfasilitasi pembuatan naskah kabar penggunaan dana kampanye, integrasi data keuangan & penerima dari API eksternal, alur persetujuan, dan pengantrean pesan.

## 2. Deskripsi Fungsional

Sistem harus menyediakan sarana menyusun draf kabar penggunaan dana yang terhubung dengan ID Kampanye tertentu. Sistem mengambil daftar donatur dari API Manajemen Kampanye dan angka penggunaan dana dari API Pelaporan Publik. Naskah kabar harus melalui alur persetujuan (jika diaktifkan) dan tidak membocorkan data pribadi penerima manfaat yang sensitif. Setelah disetujui, pesan dimasukkan ke dalam antrean pengiriman massal.

## 3. User Stories

### US-MSG-001 (Menyusun Draf Kabar Kampanye)

Sebagai Penyusun Komunikasi, saya ingin membuat draf kabar penggunaan dana yang terikat pada suatu kampanye, sehingga informasi penggunaan dana siap disebarkan.

**Acceptance Criteria (Utama):**

* Diberikan saya memilih kampanye dan menyusun naskah pesan, ketika saya menyimpan, draf tersimpan dengan status "Draf".

### US-MSG-002 (Persetujuan dan Pengantrean Pesan)

Sebagai Supervisor, saya ingin meninjau dan menyetujui naskah kabar kampanye, sehingga pesan yang sah dapat langsung masuk ke antrean pengiriman.

**Acceptance Criteria (Utama):**

* Diberikan draf kabar diajukan, ketika Supervisor mengklik "Setujui", maka status berubah menjadi "Disetujui" dan sistem otomatis membuat antrean pengiriman per penerima.

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Form Penyusunan Kabar Kampanye

* **Fungsionalitas Utama:** Pemilihan kampanye, penarikan data angka penggunaan dana, editor teks naskah, dan tombol pengajuan persetujuan.

* **Peran Pengguna:** Penyusun Komunikasi, Supervisor.

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan | 
| ----- | ----- | ----- | ----- | 
| Pilih Kampanye | Dropdown / Select | API Manajemen Kampanye | Wajib diisi | 
| Angka Penggunaan Dana | Card / Display | API Pelaporan Publik | Read-only dari API | 
| Judul / Subjek Pesan | Text Input | User Input | Wajib diisi | 
| Isi Naskah Pesan | Rich Text Editor | User Input | Wajib diisi | 
| Tombol "Ajukan Approval" | Button | Aksi | Mengubah status draf menjadi Menunggu Persetujuan | 

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran | 
| ----- | ----- | ----- | ----- | ----- | 
| BR-04 Data Pribadi | Privasi Konten | Naskah TIDAK boleh memuat data pribadi sensitif penerima manfaat | "Naskah terdeteksi memuat data pribadi terbatas." | Penyusun | 
| BR-06 Data Sumber | Angka Keuangan | Angka penggunaan dana wajib bersumber dari API Pelaporan Publik, tidak diisi manual | "Gagal mengambil data penggunaan dana sah." | Sistem | 

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-MSG-001 Integritas Integrasi:** Jika API hulu gagal merespons, sistem menahan pengiriman dan menampilkan status eror integrasi.

## 7. Ketergantungan

* IF-002: API Manajemen Kampanye Penghimpunan.

* IF-004: API Pelaporan Publik dan Transparansi Dana.

* Modul Antrean (FR.006).

## 8. Asumsi

* Daftar donatur penerima kabar ditentukan dari partisipasi riwayat donasi kampanye terkait.

## 9. Isu Terbuka

* Aturan variabel dinamis (template placeholder) pada naskah kabar.

## 10. Pertimbangan Masa Depan

* Fitur A/B Testing untuk efektivitas judul naskah kabar.

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis | 
| ----- | ----- | ----- | 
| TS-MSG-CREATE-001 | Menyusun draf kabar kampanye dengan data API sah | Happy Path | 
| TS-MSG-APPROVE-001 | Menyetujui draf dan menerbitkan antrean pengiriman | Happy Path | 
| TS-MSG-ERR-001 | Pengiriman ditahan karena API angka keuangan tidak merespons | Negative | 

## 12. Alur Proses (Flowchart)

```
+-------------------+
|       Mulai       |
+---------+---------+
          |
          v
+-------------------+
| Pilih Kampanye &  |
| Ambil Data API    |
+---------+---------+
          |
          v
+-------------------+
|  Tulis Naskah     |
|   Kabar Kampanye  |
+---------+---------+
          |
          v
+-------------------+
| Ajukan Persetujuan|
|  (Status: Draf)   |
+---------+---------+
          |
          v
/-------------------\
| Supervisor        |
| Menyetujui?       |
\                   /
 \---------+-------/
           |
           +-----------------------+
           | Tidak                 | Ya
           v                       v
+-------------------+   +-------------------+
| Revisi Draf Pesan |   | Buat Job Antrean  |
|  (Status: Ditolak)|   | Pengiriman Massal |
+-------------------+   +---------+---------+
                                  |
                                  v
                        +-------------------+
                        |      Selesai      |
                        +-------------------+
```