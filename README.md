# Autentikasi pengguna dengan FastAPI dan Supabase Auth

API ini menangani pendaftaran dan proses masuk pengguna. Setelah pengguna berhasil masuk, Supabase Auth menerbitkan token akses dalam format JSON Web Token (JWT).

Untuk mengakses rute yang dilindungi, aplikasi menyertakan token pada bagian `Authorization` di permintaan HTTP dengan skema `Bearer`. FastAPI menjalankan pemeriksaan token melalui `Depends()` sehingga setiap rute dapat memakai pemeriksaan yang sama.

## Persiapan

Siapkan Python 3.10 atau lebih baru serta akun Supabase dengan URL proyek dan kunci anonim (`Anon Key`).

## Menyalin proyek

```bash
git clone https://github.com/Aldy0125/fastapi-supabase-auth.git
cd fastapi-supabase-auth
```
