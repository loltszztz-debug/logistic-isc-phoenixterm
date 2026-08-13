LOGISTIC ISC PHOENIX TERM — ONLINE CENTRAL DATABASE

Arsitektur:
Browser -> Render (Flask) -> Supabase PostgreSQL

Role:
ADMIN: kelola inventory + akun/role.
PJ LOGISTIC: kelola inventory.
MEMBER: melihat inventory (read-only).
Akun baru otomatis Member.

DEPLOY:
1. Buat project PostgreSQL di Supabase.
2. Supabase -> Connect -> copy PostgreSQL connection string.
3. Upload project ini ke GitHub.
4. Render -> New -> Web Service -> pilih repository.
5. Build: pip install -r requirements.txt
6. Start: gunicorn app:app
7. Environment variables:
   DATABASE_URL = connection string PostgreSQL Supabase
   SECRET_KEY = secret acak
   ADMIN_EMAIL = email admin pertama
   ADMIN_PASSWORD = password admin pertama
   ADMIN_NAME = nama admin
   COOKIE_SECURE = 1
8. Deploy.
9. Login menggunakan ADMIN_EMAIL/ADMIN_PASSWORD.
10. Admin membuka Manajemen Anggota untuk mengubah role anggota.

Jangan masukkan DATABASE_URL/SECRET_KEY ke GitHub.


FITUR VERSI INI:
- Riwayat barang masuk/keluar (movement history)
- Peminjaman barang: peminjam, nomor HP, jatuh tempo, status, pengembalian
- Stok otomatis berkurang saat barang dipinjam dan kembali saat dikembalikan
- Audit log Admin: siapa, kapan, aksi apa, target apa
- Semua perubahan stok dari Edit/+Stok/-Stok juga dicatat
- Data inventory tetap terpusat di PostgreSQL

Catatan: app.py menjalankan init/migration tabel saat proses server dimulai, jadi deployment Gunicorn tidak bergantung pada mode python app.py.
