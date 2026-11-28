# jagobing — Portal Kursus Bahasa Inggris

Portal manajemen operasional dan pembelajaran terpadu untuk **jagobing** dengan tiga hak akses (**Student**, **Teacher**, dan **Staff**) serta alur **Onboarding & Assessment** untuk siswa baru.

## Struktur File
- `index.html` — Aplikasi web lengkap (single-file HTML/CSS/JS) siap deploy tanpa proses build.
- `jagobing-logo.svg` — Aset vektor resmi wordmark **jagobing**.
- `.gitignore` — Konfigurasi standar repositori Git.

## Cara Deploy ke Cloudflare Pages (`pages.dev`) lewat GitHub
1. Buat repositori baru di **GitHub** (misalnya `jagobing-portal`).
2. Unggah seluruh isi folder ini (`index.html`, `jagobing-logo.svg`, `README.md`, `.gitignore`) ke cabang `main`.
3. Buka **Cloudflare Dashboard** → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
4. Pilih repositori `jagobing-portal`, lalu isi pengaturan build:
   - **Framework preset**: `None`
   - **Build command**: *(kosongkan)*
   - **Build output directory**: `/` (atau `.`)
5. Klik **Save and Deploy**. Portal langsung aktif di domain `*.pages.dev`.

## Akun Demo Bawaan
- **Nadia Putri (Student — Onboarding)**: Uji alur pengisian *Learning Profile*, tes diagnostik 5 soal, dan pemilihan jadwal *1-on-1 Speaking Check*.
- **Raka Pratama (Student — Active)**: Uji tampilan dashboard kelas reguler, materi per sesi, pengajuan izin, dan pembayaran SPP.
- **Ms. Clara (Teacher)**: Uji penilaian *Assessment Rubric* siswa baru, input absensi 1-klik, *Session Log*, dan publikasi materi.
- **Admin Jagobing (Staff)**: Uji penempatan kelas (*1-Click Batch Placement*), verifikasi pembayaran SPP, dan ekspor laporan CSV.
