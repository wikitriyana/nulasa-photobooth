# 📸 NulasaBoothOS - Photobooth Kiosk Application
<img width="1425" height="875" alt="Screen Shot 2026-07-13 at 01 27 35" src="https://github.com/user-attachments/assets/bf65e961-254a-49fb-b092-4b039614f032" />
<img width="1425" height="875" alt="Screen Shot 2026-07-13 at 01 27 16" src="https://github.com/user-attachments/assets/1783bf72-837d-4666-b198-526aabd12f19" />
<img width="1425" height="875" alt="Screen Shot 2026-07-13 at 01 24 59" src="https://github.com/user-attachments/assets/1e9b36ba-86f6-4759-be81-0554ff8b9fef" />
<img width="1425" height="875" alt="Screen Shot 2026-07-13 at 01 24 46" src="https://github.com/user-attachments/assets/06f3523f-981f-4eca-8ad6-798bfd0b1079" />
<img width="1425" height="875" alt="Screen Shot 2026-07-13 at 01 17 58" src="https://github.com/user-attachments/assets/fb7ffc4c-be7b-4976-b830-245f7be4a936" />


Aplikasi sistem operasi photobooth kiosk berbasis Electron, Vue 3, dan Flowbite. Aplikasi ini terintegrasi langsung dengan kamera DSLR/Mirrorless untuk pengambilan gambar otomatis berkualitas tinggi.

---

## 📋 Prasyarat Utama (Wajib Sebelum Instalasi)

Agar kamera DSLR/Mirrorless Anda dapat terdeteksi dan dikendalikan oleh aplikasi melalui kabel USB, pastikan langkah-langkah persiapan berikut sudah dilakukan:

1. **Pengaturan Kamera**: Ubah mode koneksi USB pada kamera Anda ke **PC Remote**, **MTP**, atau **PTP** (tergantung merk kamera).
2. **Koneksi Kabel**: Hubungkan kamera ke laptop menggunakan kabel data USB yang berkualitas (disarankan kabel bawaan kamera).
3. **Matikan Aplikasi Lain**: Pastikan aplikasi seperti *Sony Imaging Edge*, *EOS Utility*, atau *Lightroom* dalam keadaan tertutup sepenuhnya agar tidak merebut hak akses USB kamera.

---

## 🪟 Panduan Instalasi - WINDOWS

### Langkah 1: Instal Driver Kamera (gphoto2 Backend)
Windows membutuhkan driver USB generik khusus agar sistem aplikasi dapat mendeteksi kamera Anda.
* Unduh aplikasi pembantu driver bernama **Zadig** melalui situs resminya di [zadig.akeo.ie](https://akeo.ie).
* Nyalakan kamera dan hubungkan ke laptop via USB.
* Buka aplikasi **Zadig**, klik menu **Options** di bagian atas, lalu centang **List All Devices**.
* Pilih nama kamera Anda pada menu *dropdown* yang muncul (misalnya: *Sony Digital Camera* atau *Canon Digital Camera*).
* Pada bagian driver tujuan (kolom sebelah kanan panah hijau), ubah tipenya menjadi **libusb-win32** atau **WinUSB**.
* Klik tombol **Replace Driver** atau **Install Driver**, lalu tunggu hingga prosesnya selesai.

### Langkah 2: Instal Aplikasi Photobooth
* Unduh file installer terbaru **`NulasaBoothOS-Setup-X.X.X.exe`** dari tab rilis.
* Klik ganda pada file installer tersebut.
* Ikuti petunjuk di layar instalasi hingga selesai.
* Aplikasi akan otomatis membuat pintasan (*shortcut*) di Desktop dan siap dijalankan.

---

## 🍏 Panduan Instalasi - macOS

### Langkah 1: Instal Homebrew dan gphoto2
macOS membutuhkan paket pustaka `gphoto2` resmi yang dipasang menggunakan terminal melalui manajemen paket Homebrew.
* Buka aplikasi **Terminal** bawaan Mac Anda.
* Pasang **Homebrew** terlebih dahulu dengan menyalin perintah berikut lalu tekan *Enter*:
  ```bash
  /bin/bash -c "\$(curl -fsSL https://githubusercontent.com)"
  ```
* Setelah Homebrew selesai terpasang, instal paket **gphoto2** dengan menjalankan perintah berikut di Terminal:
  ```bash
  brew install gphoto2
  ```
* Verifikasi apakah kamera sudah terhubung dan terbaca oleh sistem dengan mengetik perintah:
  ```bash
  gphoto2 --auto-detect
  ```

### Langkah 2: Instal Aplikasi Photobooth
* Unduh file installer terbaru **`NulasaBoothOS-X.X.X-universal.dmg`** dari tab rilis.
* Klik ganda file `.dmg` yang telah diunduh untuk membukanya.
* Tarik (*drag-and-drop*) ikon **NulasaBoothOS** ke dalam folder **Applications** Mac Anda.
* **Catatan Keamanan Mac**: Saat pertama kali membuka aplikasi, jika muncul peringatan *"Developer Cannot be Verified"*, buka **System Settings > Privacy & Security**, gulir ke bawah, lalu klik tombol **Open Anyway**.
* Berikan izin akses **Kamera** (Camera Permission) saat aplikasi memintanya pertama kali agar layar pratinjau (*preview*) foto Kiosk dapat berjalan lancar.

*Silahkan download disini, atau klik tag
* Full Changelog: https://github.com/wikitriyana/nulasa-photobooth/releases
