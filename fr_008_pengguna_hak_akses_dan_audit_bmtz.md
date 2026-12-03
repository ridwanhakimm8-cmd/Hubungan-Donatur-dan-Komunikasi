# FR.008 – Pengguna, Hak Akses, dan Audit

**Proyek:** Subsistem Hubungan Donatur dan Komunikasi Baitulmal Tazkia (BMTZ)

## 1. Pendahuluan

Dokumen ini merinci persyaratan fungsional untuk FR.008 – Pengguna, Hak Akses, dan Audit pada proyek Subsistem Hubungan Donatur dan Komunikasi BMTZ. Fitur ini bertugas mengamankan sistem melalui autentikasi pengguna internal, otorisasi berbasis peran, dan pencatatan jejak audit (audit trail).

## 2. Deskripsi Fungsional

Sistem harus menyediakan mekanisme autentikasi pengguna internal sebelum mengizinkan akses ke dalam subsistem. Hak akses dikendalikan berbasis peran (Role-Based Access Control / RBAC) yang mencakup peran Petugas, Penyusun Komunikasi, Supervisor, dan Administrator Sistem. Sistem wajib mencatat log audit untuk setiap tindakan sensitif (perubahan preferensi, persetujuan pesan, penugasan tiket, dan konfigurasi).

## 3. User Stories

### US-AUTH-001 (Autentikasi Pengguna Internal)

Sebagai Pengguna Internal, saya ingin melakukan login menggunakan kredensial yang valid, sehingga saya dapat mengakses modul sesuai peran saya.

**Acceptance Criteria (Utama):**

* Diberikan saya memasukkan username dan password valid, ketika mengklik Login, maka saya diarahkan ke dashboard sesuai peran.

* Diberikan kredensial salah, maka sistem menolak login dan menampilkan pesan kesalahan.

### US-AUDIT-001 (Pencatatan Log Audit)

Sebagai Sistem, saya ingin mencatat setiap perubahan data sensitif, sehingga seluruh aktivitas dapat diaudit dengan jelas.

**Acceptance Criteria (Utama):**

* Diberikan pengguna mengubah preferensi donatur atau menyetujui naskah, sistem otomatis menyimpan log berisi ID Pengguna, Waktu, Aksi, dan Objek yang diubah.

## 4. Tampilan Antarmuka Pengguna (UI)

### 4.1 Halaman Login & Manajemen Pengguna

* **Fungsionalitas Utama:** Form login kredensial internal dan tabel manajemen pengguna/peran.

* **Peran Pengguna:** Semua Pengguna Internal (Login), Administrator Sistem (Manajemen User).

### 4.2 Field List & Komponen UI

| Seksi Field/Komponen | Tipe / Control | Data | Keterangan | 
| ----- | ----- | ----- | ----- | 
| Username | Text Input | User Input | Wajib diisi | 
| Password | Password Input | User Input | Wajib diisi (disamarkan) | 
| Peran (Role) | Dropdown | Option (Petugas, Penyusun, Supervisor, Admin) | Dikelola Admin | 
| Tombol "Login" | Button | Aksi | Submit kredensial | 

## 5. Aturan Bisnis / Validasi

| Elemen Data | Deskripsi | Aturan Validasi | Pesan Kesalahan | Peran | 
| ----- | ----- | ----- | ----- | ----- | 
| Kredensial | Autentikasi | Username & Password wajib cocok di DB internal | "Username atau password salah." | Semua | 
| Secret Management | Keamanan Kode | Kredensial produksi/secret DILARANG disimpan di repositori kode | \- | Sistem | 

## 6. Persyaratan Non-Fungsional (NFRs)

* **NFR-SEC-001 Keamanan Sesi:** Password disimpankan dengan hashing aman dan sesi login menggunakan enkripsi token.

* **NFR-SEC-002 Audit Trail:** Log audit bersifat read-only dan tidak dapat diubah/dihapus oleh pengguna biasa.

## 7. Ketergantungan

* Module Manajemen User & Service Autentikasi.

## 8. Asumsi

* Pengguna internal di-provisioning awal oleh Administrator Sistem.

## 9. Isu Terbuka

* Kebijakan Account Lockout setelah beberapa kali percobaan gagal.

## 10. Pertimbangan Masa Depan

* Implementasi Multi-Factor Authentication (MFA) dan Single Sign-On (SSO).

## 11. Skenario Pengujian (Test Scenarios)

### 11.1 Matriks Traceability

| ID Skenario | Deskripsi | Jenis | 
| ----- | ----- | ----- | 
| TS-SEC-LOGIN-001 | Login berhasil dengan kredensial valid | Happy Path | 
| TS-SEC-LOGIN-002 | Login gagal karena password salah | Negative | 
| TS-SEC-AUDIT-001 | Pencatatan otomatis log audit pada aksi sensitif | Happy Path | 

## 12. Alur Proses (Flowchart)

```
+-------------------+
|       Mulai       |
+---------+---------+
          |
          v
+-------------------+
| Input Username &  |
|     Password      |
+---------+---------+
          |
          v
/-------------------\
| Kredensial Valid? |
\                   /
 \---------+-------/
           |
           +-----------------------+
           | Tidak                 | Ya
           v                       v
+-------------------+   /-------------------\
| Tampilkan Error   |   | Akun Aktif &      |
| 'Kredensial Salah'|   | Sesuai Peran?     |
+-------------------+   \---------+---------/
                                  |
                                  +-----------------------+
                                  | Tidak                 | Ya
                                  v                       v
                        +-------------------+   +-------------------+
                        | Tampilkan Error   |   | Buat Sesi Login & |
                        | 'Akun Nonaktif'   |   | Catat Log Login   |
                        +-------------------+   +---------+---------+
                                                          |
                                                          v
                                                +-------------------+
                                                | Redirect Ke Menu  |
                                                |   Sesuai Peran    |
                                                +-------------------+
                                                          |
                                                          v
                                                +-------------------+
                                                |      Selesai      |
                                                +-------------------+

```