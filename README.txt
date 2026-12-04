PORTOFOLIO PRIBADI - PANDUAN SINGKAT

1. Buka folder portfolio-pribadi di Visual Studio Code.
2. Ganti tulisan "Nama Anda", jabatan, deskripsi, email, WhatsApp, GitHub, dan LinkedIn di index.html.
3. Ganti gambar di folder assets/images:
   - profile-placeholder.svg -> foto profil Anda (disarankan JPG/PNG)
   - about-placeholder.svg -> foto aktivitas Anda (opsional)
   - project-denver-placeholder.svg -> screenshot proyek Denver II
   - project-pengaduan-placeholder.svg -> screenshot aplikasi pengaduan
   - project-syndi-placeholder.svg -> screenshot SYNDI
   Jika memakai nama file baru, sesuaikan juga atribut src di index.html.
4. Masukkan CV PDF ke assets/documents dan ubah nama/link file CV di index.html.
5. Sesuaikan daftar keahlian dan deskripsi proyek agar sesuai kemampuan serta hasil pekerjaan sebenarnya.
6. Jalankan lokal: install ekstensi Live Server di VS Code, klik kanan index.html, pilih Open with Live Server.

UPLOAD ONLINE KE VERCEL
1. Buat repository baru di GitHub.
2. Upload seluruh isi folder ini ke repository (index.html harus berada di root).
3. Login ke https://vercel.com dengan GitHub.
4. Add New -> Project -> pilih repository.
5. Framework Preset: Other. Build Command dan Output Directory dapat dikosongkan untuk website statis.
6. Klik Deploy. Vercel akan memberikan alamat website.
7. Setiap update yang di-push ke branch utama GitHub akan dideploy ulang otomatis.

CATATAN FOTO
Semua gambar di folder assets/images ikut ter-upload saat seluruh project diunggah ke GitHub.
Optimalkan gambar agar tidak terlalu besar (idealnya beberapa ratus KB per gambar).
