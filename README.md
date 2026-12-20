# oryveX Business — Tahap 1

## Cara menjalankan (pemula)
1. Install Node.js LTS dari nodejs.org.
2. Buat akun gratis di supabase.com → **New project** (simpan password database).
3. Di Supabase buka **SQL Editor** → New query → tempel isi `supabase/schema.sql` → **Run**.
4. Buka **Project Settings → API**. Salin **Project URL** dan **anon public key**.
5. Salin `.env.example` menjadi `.env`, isi kedua nilai tadi. (Jangan pernah memakai key "service_role" di sini.)
6. Di folder proyek jalankan: `npm install` lalu `npm run dev`, buka alamat yang muncul (http://localhost:5173).
7. Daftar akun di halaman login. Jika Supabase meminta konfirmasi email, klik link di email, lalu masuk.
   (Untuk uji coba, matikan di **Authentication → Providers → Email → Confirm email**.)

## Deploy ke Vercel
Upload proyek ke GitHub → vercel.com → Import → tambahkan Environment Variables
`VITE_SUPABASE_URL` dan `VITE_SUPABASE_ANON_KEY` → Deploy. Lalu di Supabase
**Authentication → URL Configuration** isi Site URL dengan alamat Vercel Anda.
Tambahkan file `vercel.json` berisi `{"rewrites":[{"source":"/(.*)","destination":"/"}]}` agar halaman bisa dibuka langsung.
