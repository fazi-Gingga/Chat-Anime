# Persona — Character Chat

Aplikasi chat dengan karakter fiksi buatan sendiri (OC), dalam satu file HTML. Tidak perlu instalasi dan tidak ada server: buka halamannya, pasang API key, lalu mengobrol.

Karakter saat ini: **Hima**, tokoh original yang kikuk, pemalu, penakut, tapi setia.

## Cara memakai

1. Buka halaman aplikasinya.
2. Ketik pesan lalu kirim. Kalau API key belum dipasang, akan muncul petunjuk yang menuntunmu.
3. Pasang API key di **Pengaturan** (ikon gerigi), tekan **Tes Koneksi**, lalu **Simpan**.

## Cara dapat API key (gratis, Groq)

1. Buka [console.groq.com/keys](https://console.groq.com/keys) dan daftar atau masuk.
2. Klik **Create API Key**, beri nama bebas, lalu salin key-nya (diawali `gsk_`). Key hanya ditampilkan sekali.
3. Tempel di Pengaturan, pastikan penyedia AI adalah Groq.

Paket gratis punya batas pemakaian. Kalau batasnya habis, tunggu beberapa menit lalu coba lagi.

## Fitur

- Roleplay dengan format gerakan `*seperti ini*` dan ucapan `"seperti ini"`
- Pilihan suasana obrolan (alami, hangat, bercanda, tenang, serius)
- Tingkat kedekatan yang berkembang pelan-pelan seiring obrolan
- Memori otomatis dan catatan tersemat
- Edit, hapus, dan ulangi balasan
- Mode terang, gelap, atau otomatis
- Backup dan restore data lewat file JSON

## Privasi dan data

- Aplikasi ini tidak punya server. Pesanmu dikirim langsung dari browser ke penyedia AI yang kamu pilih.
- Chat, memori, pengaturan, dan API key disimpan **hanya di browser kamu** (`localStorage`). Pembuat aplikasi tidak bisa melihatnya.
- Data tidak ikut berpindah ke perangkat atau browser lain. Gunakan **Export JSON** di Pengaturan untuk membuat cadangan dan **Import JSON** untuk memulihkan.
- Data bisa hilang kalau browser dibersihkan atau dipakai di mode incognito.
- File backup berisi API key dan riwayat chat. Jangan dibagikan ke orang lain.
- Jangan membagikan API key-mu ke siapa pun.

## Catatan konten

Karakter di sini fiksi. Aplikasi ini menyertakan aturan keamanan agar obrolan tidak berisi konten seksual, tetapi hasil akhirnya tetap bergantung pada model AI yang dipakai.

## Lapor masalah

Buka **Pengaturan > Tentang & Masukan**, tekan **Salin info untuk lapor bug**, lalu kirim hasilnya beserta penjelasan masalahnya. API key tidak ikut tersalin.
