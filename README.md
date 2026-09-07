# FastAPI + Supabase Auth API

API Backend berbasis **FastAPI** dan **Supabase Auth** untuk mengelola autentikasi pengguna dan mengamankan endpoint menggunakan JSON Web Token (JWT).

## Fitur Utama

- **Sign Up**: Pendaftaran akun pengguna baru via Supabase Auth.
- **Login**: Autentikasi pengguna dan penerbitan Access Token (JWT).
- **Protected Routes**: Endpoint terproteksi yang membutuhkan Bearer Token pada HTTP Header.
- **Middleware**: Verifikasi token terpusat menggunakan FastAPI `Depends()`.

## Prasyarat

- Python 3.10+
- Akun Supabase (URL & Anon Key)

## Cara Menggunakan Proyek

### 1. Clone Repository
```bash
git clone [https://github.com/Aldy0125/fastapi-supabase-auth.git](https://github.com/Aldy0125/fastapi-supabase-auth.git)
cd fastapi-supabase-auth