# Lab7Web - Praktikum Pemrograman Web 2

**Nama**  : Ananda Friezy Eka Cahya  
**NIM**   : 312410151  

---

## Praktikum 4: Framework Lanjutan (Modul Login)

### Deskripsi
Modul ini membangun sistem **Login** menggunakan **CodeIgniter 4** lengkap dengan:
- Auth Filter
- Session Management
- Password Hashing (`password_hash` & `password_verify`)
- Database Seeder
- Proteksi halaman Admin

---

### Langkah-langkah Praktikum

1. **Membuat Tabel User**  
   Tabel `user` berhasil dibuat di phpMyAdmin.

2. **Membuat Model**  
   File: `app/Models/UserModel.php`

3. **Membuat Controller**  
   File: `app/Controllers/User.php` (method `login()`, `index()`, dan `logout()`)

4. **Membuat View Login**  
   File: `app/Views/user/login.php`

5. **Membuat Database Seeder**  
   File: `app/Database/Seeds/UserSeeder.php`  
   Data dummy di-insert dengan perintah:  
   `php spark db:seed UserSeeder`

6. **Menambahkan Auth Filter**  
   - File: `app/Filters/Auth.php`  
   - File: `app/Config/Filters.php` (menambahkan alias `auth`)  
   - File: `app/Config/Routes.php` (group `admin` dengan filter `auth`)

---

### Data Login

**Email**    : `admin@email.com`  
**Password** : `admin123`

---

### Screenshot Hasil Praktikum
<img width="828" height="512" alt="Screenshot 2026-04-05 182944" src="https://github.com/user-attachments/assets/5b21fe3b-04e9-42ee-92b6-56b56e4b8a3f" />
<img width="371" height="560" alt="Screenshot 2026-04-05 183013" src="https://github.com/user-attachments/assets/19cfd9fb-3f76-46f0-b4a0-72a6ef8bfe80" />
<img width="355" height="502" alt="Screenshot 2026-04-05 183037" src="https://github.com/user-attachments/assets/805ffa0a-fa18-4679-8f42-4aa6698915f3" />
<img width="374" height="552" alt="Screenshot 2026-04-05 183111" src="https://github.com/user-attachments/assets/7b164c48-2bbb-4fc5-91a7-0c05cf8b10fd" />
<img width="834" height="490" alt="Screenshot 2026-04-05 183345" src="https://github.com/user-attachments/assets/ed1c24fb-1f10-4347-95e4-eae56b84941a" />








- Tabel User di phpMyAdmin  
- Kode UserModel.php  
- Kode User Controller  
- Tampilan Login Form  
- Kode UserSeeder  
- Auth Filter  
- Config Filters & Routes  
- Redirect ke login (sebelum login)  
- Halaman Admin setelah login berhasil  
- Logout berhasil

---

### Kesimpulan
Praktikum ini telah berhasil diselesaikan sesuai modul. Sistem login dengan CodeIgniter 4 berjalan sempurna menggunakan Auth Filter dan Session.

**Status** : ✅ Selesai

---

**Repository ini dibuat untuk memenuhi tugas Praktikum Pemrograman Web 2**  
**Universitas Pelita Bangsa** - Bekasi
