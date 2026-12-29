<div align="center">

<img src="assets/icon.png" width="64" alt="Ikon Disctreo" />

# Disctreo - Discord Stereo

Mikrofon stereo asli untuk klien Discord biasa di Windows.

</div>

---

Versi lengkap dan terbaru ada di [README.md](README.md) (Bahasa Inggris).

**Disctreo** menambal modul suara Discord agar mikrofon tetap 2 channel stereo, bukan downmix mono bawaan klien. Ini saudara dari [DPS](https://github.com/Kamar-Musik-Studio/DPS): DPS untuk **Discord Phoenix**, Disctreo untuk **klien Discord biasa**.

## Klien yang didukung

| | |
| --- | --- |
| Klien | **Discord** - Stable, PTB, Canary, Development |
| OS | Windows 10 / 11 x64 |

## Unduh dan pakai

1. Unduh `DisctreoInjector.exe` dari halaman Releases.
2. Jalankan dan pilih klien target (Discord, PTB, Canary, atau Development).
3. Tekan **PATCH**: Discord ditutup, payload diunduh dan dipasang, lalu Discord dibuka lagi.
4. Kalau suara bermasalah, tekan **RESTORE** untuk mengembalikan modul asli.

## Fitur tambahan

- **Deteksi Discord Phoenix**: kalau folder `phoenix-*` ditemukan untuk klien terpilih, muncul peringatan dengan link ke [DPS](https://github.com/Kamar-Musik-Studio/DPS) dan tombol `PATCH` dinonaktifkan.
- **Bahasa EN / ID** lewat tombol di footer (disimpan di `language.txt`).
- **COPY LOG** dan **OPEN FOLDER** di atas kotak log: menyalin teks log dan membuka folder `%LOCALAPPDATA%\DisctreoInjector`.

## Uninstall

Jalankan `RESTORE` dulu, lalu hapus `DisctreoInjector.exe` dan folder `%LOCALAPPDATA%\DisctreoInjector`.

## Koneksi jaringan

- Pemeriksaan update dan unduhan update: GitHub (`api.github.com`, `github.com`).
- Payload saat PATCH dan modul original saat RESTORE: aset release GitHub `Kamar-Musik-Studio/Disctreo` (tag `payload`).

Tidak ada audio atau data pribadi yang dikirim.

## Pemberitahuan risiko

> Aplikasi ini tidak dirancang untuk membaca, menyimpan, atau mengirim token, kata sandi, atau data akun Discord Anda. Aplikasi ini memodifikasi klien Discord (penggantian modul suara) dan terhubung ke internet untuk pembaruan atau unduhan. Modifikasi klien dapat melanggar Ketentuan Layanan Discord, dan akun Anda bisa dibatasi atau diblokir. Gunakan atas risiko sendiri. Disediakan apa adanya, tanpa jaminan, dan tidak berafiliasi dengan Discord.

## Lisensi

Dokumentasi di repo ini MIT - lihat [LICENSE](LICENSE). Aplikasi Disctreo proprietary - lihat [NOTICE](NOTICE).
