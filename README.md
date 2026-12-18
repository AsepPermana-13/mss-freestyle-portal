# MSS Freestyle — Portal Produksi

Portal publik: https://aseppermana-13.github.io/mss-freestyle-portal/

Halaman utama dan dashboard anggota disajikan langsung melalui GitHub Pages. Data bersama tetap tersimpan pada Google Sheets privat melalui backend Google Apps Script.

Login menggunakan email yang didaftarkan admin dan kode OTP. Hak akses admin, pelatih dan orang tua diperiksa di server. Permintaan API menggunakan POST tanpa cookie Google sehingga akses portal tidak bergantung pada akun Google yang aktif di browser.

Gunakan portal untuk mengubah data; jangan mengedit proyeksi tabel Sheets secara langsung. Token, OTP, bukti pembayaran dan data anggota tidak disimpan di repositori ini.

member-app.html merupakan arsip mockup lama; gunakan halaman utama untuk produksi.
