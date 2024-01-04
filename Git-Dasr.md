Welcome to the belajar-git wiki!
Git adalah sistem kontrol versi yang sangat populer yang digunakan oleh pengembang perangkat lunak untuk mengelola dan melacak perubahan dalam proyek. Berikut adalah beberapa perintah dasar Git yang sering digunakan:

Inisialisasi Repositori Baru:
Untuk membuat repositori Git baru, Anda dapat menggunakan perintah:

bash
Copy code
git init
Kloning Repositori:
Untuk mengambil salinan repositori yang sudah ada, gunakan perintah:

bash
Copy code
git clone <url-repositori>
Menambahkan Perubahan ke Staging Area:
Untuk menambahkan perubahan ke staging area (siap untuk dicommit), gunakan:

bash
Copy code
git add <nama-file>
Jika ingin menambahkan semua perubahan, gunakan:

bash
Copy code
git add .
Melakukan Commit:
Untuk menyimpan perubahan yang telah ditambahkan ke staging area, gunakan:

bash
Copy code
git commit -m "Pesan commit"
Melihat Status Perubahan:
Untuk melihat status perubahan di repositori, gunakan:

bash
Copy code
git status
Melihat Riwayat Commit:
Untuk melihat riwayat commit, gunakan:

bash
Copy code
git log
Membuat Cabang Baru:
Untuk membuat cabang baru, gunakan:

bash
Copy code
git branch <nama-cabang>
Pindah ke Cabang Lain:
Untuk beralih ke cabang lain, gunakan:

bash
Copy code
git checkout <nama-cabang>
Atau, pada versi Git terbaru, Anda dapat menggunakan perintah:

bash
Copy code
git switch <nama-cabang>
Menggabungkan Cabang:
Untuk menggabungkan perubahan dari satu cabang ke cabang lain, gunakan:

bash
Copy code
git merge <nama-cabang>
Update dan Menguji Cabang:
Jika Anda bekerja di cabang dan ingin mengambil perubahan terbaru dari repositori utama, gunakan:

bash
Copy code
git pull origin <nama-cabang>
Setelah itu, untuk menerapkan perubahan dari cabang tersebut ke cabang yang sedang Anda kerjakan, gunakan:

bash
Copy code
git push origin <nama-cabang>
Menghapus File dari Repositori dan Staging:
Untuk menghapus file dari staging area dan repositori, gunakan:

bash
Copy code
git rm <nama-file>
Konfigurasi Pengguna:
Untuk mengatur nama pengguna dan alamat email pada Git, gunakan:

bash
Copy code
git config --global user.name "Nama Anda"
git config --global user.email "email@example.com"
Melihat Perbedaan Antar File:
Untuk melihat perbedaan antara file yang telah diubah dan versi terakhir di repositori, gunakan:

bash
Copy code
git diff <nama-file>
Membatalkan Perubahan di Staging Area:
Jika Anda ingin membatalkan perubahan yang sudah di-staging, gunakan:

bash
Copy code
git reset <nama-file>
Menggabungkan Perubahan Tanpa Membuat Commit Baru:
Jika Anda ingin menggabungkan perubahan ke commit sebelumnya tanpa membuat commit baru, gunakan:

bash
Copy code
git commit --amend
Ini adalah beberapa perintah dasar Git yang dapat membantu Anda memulai dengan sistem kontrol versi ini. Git memiliki banyak fitur dan opsi tambahan yang dapat dieksplorasi seiring dengan peningkatan pengalaman Anda.
