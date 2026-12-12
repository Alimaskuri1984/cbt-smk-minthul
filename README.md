# CBT SMK MINTHUL — Starter Frontend v1.0

Starter aplikasi Computer Based Test untuk SMKS Minhajut Thulab Muncar.

## Isi paket
- `index.html`: beranda dan pemilihan portal.
- `login-admin.html`: login admin demo.
- `login-siswa.html`: login siswa demo.
- `admin.html`: dashboard admin.
- `siswa.html`: portal siswa.
- `ujian.html`: simulasi pengerjaan ujian.
- `css/style.css`: desain responsif.
- `js/`: logika frontend.
- `assets/logo-sekolah.png`: tempat meletakkan logo resmi sekolah.

## Menjalankan secara lokal
Buka `index.html` dengan browser. Untuk pengalaman terbaik, jalankan melalui server lokal sederhana (misalnya VS Code Live Server).

## Akun demo (BUKAN untuk produksi)
- Admin: `admin` / `minthul123`
- Siswa: NIS `123456` / password `siswa123`

Login demo hanya memeriksa nilai di JavaScript dan menggunakan sessionStorage. Siapa pun dapat melihat atau melewati mekanisme ini. Jangan gunakan akun tersebut untuk ujian resmi.

## Import soal
Dashboard admin menyediakan unduhan template CSV dan pembacaan CSV sederhana. Import XLSX, penyimpanan permanen, dan validasi server perlu ditambahkan pada tahap backend.

## Pasang logo sekolah
Ganti file `assets/logo-sekolah.png` dengan logo resmi sekolah. Gunakan nama file yang sama agar tampil otomatis. Logo belum disertakan karena menunggu file dari pihak sekolah.

## Deploy ke GitHub Pages
1. Buat repository `cbt-smk-minthul`.
2. Unggah seluruh isi folder ini ke root repository (jangan unggah folder pembungkusnya).
3. Pastikan `index.html` ada di root.
4. Buka Settings → Pages.
5. Source: Deploy from a branch.
6. Branch: `main`, folder: `/ (root)`, lalu Save.

## Batasan dan keamanan
GitHub Pages hanya hosting frontend statis. Paket ini belum memiliki backend/database. Data siswa, bank soal, jawaban, hasil, token, dan log belum tersimpan secara aman atau permanen. Proteksi anti-cheating tidak dapat dijamin dari browser saja.

Sebelum ujian resmi, integrasikan backend (misalnya Supabase dengan RLS dan fungsi server/Edge Functions atau backend sendiri), autentikasi sungguhan, validasi token di server, penyimpanan jawaban di server, pengacakan soal di server, dan penilaian di server. Jangan pernah meletakkan service-role key, password rahasia, atau kunci jawaban di frontend/repository publik.

## Logo resmi sekolah
Logo resmi SMKS Minhajut Thulab sudah disertakan pada `assets/logo-sekolah.png`. Jika ingin mengganti logo, gunakan nama file dan lokasi yang sama agar tampil pada halaman aplikasi.
