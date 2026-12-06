# PMII Rayon PBSI
Situs statis (index.html) + Supabase. Tidak perlu build.

## Deploy
1. Push folder ini ke repo GitHub.
2. Aktifkan GitHub Pages (Settings > Pages > branch main), atau hubungkan ke Vercel/Netlify.

## Jadi kurator
1. Supabase > Authentication > Users > Add user (email + sandi). Matikan "Allow new users to sign up" di Authentication > Sign In / Providers.
2. Jalankan di SQL Editor (ganti emailnya):
   insert into public.kurator (user_id) select id from auth.users where email = 'emailmu@contoh.com';
3. Buka situs, klik "Masuk Kurator" di footer (#kurasi).
