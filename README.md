# Orca Warehouse — Aplikasi Desktop

Aplikasi pencatatan stok keramik gudang untuk Windows. Semua data disimpan di komputer gudang,
tidak perlu internet untuk dipakai sehari-hari.

## ⬇️ Unduh

### [Unduh versi terbaru](https://github.com/mamadsaja/orca-warehouse-releases/releases/latest)

Di halaman itu, buka bagian **Assets**, lalu klik file **`Orca-Warehouse-Setup-<versi>.exe`**.

Kebutuhan: Windows 10 atau 11 (64-bit), ruang kosong ± 500 MB.

## Cara memasang

1. Jalankan file `Orca-Warehouse-Setup-<versi>.exe` yang sudah diunduh.
2. Kalau muncul layar biru **"Windows protected your PC"**, klik **More info**, lalu **Run anyway**.
   Ini muncul karena installer belum ditandatangani secara digital, bukan karena berbahaya.
3. Ikuti langkah installer sampai selesai. Shortcut **Orca Warehouse** dibuat di Desktop.

## Pertama kali dibuka

1. Buka **Orca Warehouse** dari Desktop.
2. Muncul layar **Siapkan Orca Warehouse**. Buat akun admin: nama, email, dan password
   (minimal 12 karakter, ada huruf besar, huruf kecil, dan angka).
3. Masuk dengan email dan password tadi.
4. Isi data barang sekaligus dari Excel: menu **Stok Keramik → Impor Excel**.

> **Catat email & password admin di tempat aman.** Password tidak bisa dilihat lagi setelah akun
> dibuat, dan belum ada fitur reset password.

## Update

Update berjalan **otomatis**, tidak perlu mengunduh ulang:

1. Saat komputer terhubung internet, aplikasi mengecek versi baru dan mengunduhnya di belakang layar.
2. Setelah siap, muncul pesan **"Versi X siap dipasang"**:
   - **Pasang Sekarang**: aplikasi tertutup sebentar, lalu terbuka lagi dengan versi baru.
   - **Nanti**: versi baru dipasang saat aplikasi ditutup.
3. Data dicadangkan otomatis sebelum diperbarui.

Cek manual: menu **Bantuan → Periksa Pembaruan…**

## Data & cadangan

- Data tersimpan di komputer ini dan **tidak hilang** saat update atau uninstall aplikasi.
- Cadangan otomatis dibuat setiap hari (14 terakhir disimpan).
- **Simpan cadangan ke flashdisk secara rutin** (mis. seminggu sekali):
  menu **Data → Cadangkan Data…**, pilih flashdisk, lalu **Save**.
  Kalau komputer rusak, data bisa dikembalikan dari file ini.
- Mengembalikan data dari cadangan: menu **Data → Pulihkan dari Cadangan…**
- Melihat folder data & cadangan: menu **Data → Buka Folder Data**.

## Kalau ada masalah

| Masalah | Yang dilakukan |
|---|---|
| Muncul **"Port 47300 / 47301 sedang dipakai program lain"** | Tutup program lain yang baru dibuka, atau restart komputer, lalu klik **Coba Lagi**. |
| Muncul **"Orca Warehouse tidak bisa dijalankan"** | Klik **Coba Lagi**. Kalau masih gagal, klik **Buka Folder Data & Log**, lalu kirim isi folder `logs` ke admin / teknisi. |
| Update tidak muncul | Pastikan ada internet, lalu **Bantuan → Periksa Pembaruan…** |

## Riwayat versi

Daftar semua versi dan perubahannya: [halaman Releases](https://github.com/mamadsaja/orca-warehouse-releases/releases).
