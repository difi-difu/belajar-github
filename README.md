# 🚀 Belajar Git & GitHub

Repositori ini berisi catatan dan latihan praktik dasar menggunakan **Git** sebagai *version control system* dan **GitHub** untuk menyimpan serta mengelola kode secara *online*.

## 📚 Materi yang Dipelajari

- [x] Konfigurasi awal Git (`user.name` dan `user.email`)
- [x] Inisialisasi repositori lokal (`git init`)
- [x] Alur dasar *staging* dan *commit* (`git add`, `git commit`)
- [x] Menghubungkan repositori lokal ke GitHub & *push* perubahan
- [x] Membatalkan perubahan (`git restore`, `git reset`, `git revert`)
- [ ] Manajemen *branch* dan *merge*
- [ ] Kolaborasi menggunakan *Pull Request*

## ⚡ Ringkasan Perintah Penting

| Perintah | Fungsi |
| --- | --- |
| `git init` | Menginisialisasi folder proyek menjadi repositori Git |
| `git status` | Melihat status file yang berubah atau belum di-*stage* |
| `git add .` | Memasukkan semua perubahan file ke *staging area* |
| `git commit -m "pesan"` | Menyimpan *snapshot* perubahan ke riwayat lokal |
| `git log --oneline` | Melihat daftar riwayat *commit* secara ringkas |
| `git push` | Mengirim *commit* lokal ke repositori GitHub |
| `git pull` | Mengambil pembaruan terbaru dari GitHub ke lokal |
| `git revert HEAD` | Membatalkan isi *commit* terakhir dengan membuat *commit* baru |

## 🔄 Alur Kerja Dasar

```bash
# 1. Inisialisasi proyek (cukup sekali di awal)
git init

# 2. Masukkan perubahan ke staging area
git add .

# 3. Simpan perubahan dengan pesan yang jelas
git commit -m "Deskripsi perubahan"

# 4. Kirim ke GitHub
git push
```

## 👤 Penulis

**Difi** — [@difi-difu](https://github.com/difi-difu)
