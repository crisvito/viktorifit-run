## Persiapan Environment (Wajib)

Sebelum menjalankan perintah instalasi, Anda harus menyiapkan variabel lingkungan (environment variables) yang berisi kunci keamanan.

1. Di dalam folder ini, buat salinan dari file `.env.example` dan ubah namanya menjadi `.env`.
2. Buka file `.env` yang baru saja dibuat.
3. Ubah nilai pada `JWT_SECRET` (minimal 32 karakter acak) dan `BREVO_API_KEY` (dengan API Key Brevo yang valid untuk percobaan email).
4. Simpan file `.env` tersebut.
