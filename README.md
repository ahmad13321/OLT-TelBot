# 🤖 SR BOT — Panduan Lengkap Pengguna
## Sistem Manajemen Multi-OLT SGM Digital (SGMD)

Selamat datang di panduan resmi **SR BOT**. Bot ini adalah asisten pintar Anda untuk mengelola seluruh jaringan OLT ZTE secara terpusat, cepat, dan akurat.

---

## 🧭 Daftar Isi
1. [Pengenalan SR BOT](#-pengenalan-sr-bot)
2. [Panduan Cepat (Quick Start)](#-panduan-cepat-quick-start)
3. [Daftar Perintah Lengkap](#-daftar-perintah-lengkap)
4. [Penjelasan Layanan (FH, HS, PPPOE)](#-penjelasan-layanan)
5. [Troubleshooting (Solusi Masalah)](#-troubleshooting)

---

## 🛠 Pengenalan SR BOT
SR BOT dikembangkan oleh **Ahmad Jaelani (OB Sgmd)** untuk menggantikan proses pengetikan script manual yang rumit di terminal. Dengan bot ini, Anda cukup klik tombol dan mengisi data minimal untuk melakukan registrasi.

### Arti Simbol (Legend):
*   🖥️ : Perangkat OLT
*   📡 : Status Koneksi
*   🚀 : Proses Registrasi
*   📉 : Data Redaman (Power)
*   ✅ : Status Sukses/Normal
*   ⚠️ : Peringatan/ONT Belum Regis
*   ❌ : Error/Offline

---

## ⚡ Panduan Cepat (Quick Start)
Jika Anda sedang di lapangan dan ingin melakukan registrasi ONT baru:

1.  **Cari ONT Baru:** Ketik `/scan` di grup Telegram. Bot akan mengecek semua OLT SGMD.
2.  **Mulai Registrasi:** Jika ONT ditemukan, klik tombol **[🚀 Reg]** di bawah laporan scan.
3.  **Input Data:** Isi nama pelanggan, pilih OLT yang sesuai, dan pilih jenis layanan.
4.  **Selesai:** Bot akan memproses konfigurasi dan memberikan laporan hasil akhir beserta redaman otomatis.

---

## 📋 Daftar Perintah Lengkap

### 🔍 Monitoring Jaringan
| Perintah | Fungsi | Cara Pakai |
|:---|:---|:---|
| `/scan` | Mencari ONT unconfigured di semua OLT. | Cukup ketik `/scan` |
| `/listolt` | Cek status kesehatan koneksi SSH ke OLT. | Cukup ketik `/listolt` |
| `/shpon <port>` | Cek siapa saja yang aktif di satu port PON. | `/shpon 1/1` |
| `/attont <port> <id>`| Cek redaman satu pelanggan secara instan. | `/attont 1/1 5` |
| `/shonu sn <SN>` | Mencari modem hilang berdasarkan SN. | `/shonu sn ZICG123` |

### ⚙️ Konfigurasi & Perbaikan
| Perintah | Fungsi | Keterangan |
|:---|:---|:---|
| `/shconf <p> <id>` | Lihat config interface & MNG. | Berguna untuk troubleshooting. |
| `/rebootONT <p> <id>`| Restart modem dari jauh. | Solusi awal jika internet lambat. |
| `/delONT <p> <id>` | Hapus ONT dari sistem. | Gunakan jika pelanggan berhenti. |
| `/renpon <p> <nama>` | Ubah nama Port PON. | Merapikan identitas port di OLT. |

---

## 🌐 Penjelasan Layanan
Saat menggunakan fitur registrasi otomatis (Wizard), Anda akan diminta memilih layanan:

1.  **HS (Hotspot):** Digunakan untuk layanan Voucheran. Konfigurasi menggunakan mode **Bridge (Hybrid)**.
2.  **FH (Full Home):** Digunakan untuk layanan Internet Rumah standard. Konfigurasi mendukung VLAN ganda (VLAN 1 & VLAN 2).
3.  **PPPOE:** Digunakan jika modem pelanggan ingin otomatis melakukan dial PPPOE (L3 Mode). Anda harus menyiapkan Username & Password PPPOE.

---

## 🆘 Troubleshooting
Beberapa masalah yang sering ditemui dan solusinya:

**1. Error: "Failed to connect to OLT"**
*   *Penyebab:* Koneksi internet server sedang bermasalah atau OLT sedang offline/restart.
*   *Solusi:* Tunggu 1-2 menit, lalu coba perintah `/listolt` untuk cek status.

**2. Redaman: "Belum muncul (Cek manual)"**
*   *Penyebab:* ONT baru dinyalakan dan laser belum stabil saat bot melakukan pengecekan.
*   *Solusi:* Tunggu 10 detik, lalu jalankan perintah `/attont <port> <id>` secara manual.

**3. "Invalid Parameter" saat Regis**
*   *Penyebab:* Ada karakter aneh di Nama Pelanggan (sebaiknya gunakan huruf dan angka saja).
*   *Solusi:* Ulangi registrasi dengan nama yang lebih simpel tanpa simbol/spasi berlebih.

---

## 💡 Tips Profesional
*   **Warna Kabel:** Pastikan kabel FO bersih sebelum masuk ke SOC. Redaman yang bagus di SR BOT adalah antara **-18 dBm s/d -25 dBm**.
*   **Pencarian Cepat:** Anda bisa mencari SN pelanggan cukup dengan mengetik `/shonu sn [4 digit terakhir SN]`.
---
📢 **SR BOT — Membantu mengelola jaringan lebih cerdas dan cepat.**
_© 2026 SGM Digital - Ahmad Jaelani_
