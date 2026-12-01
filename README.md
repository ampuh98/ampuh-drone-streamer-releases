# Ampuh Studio - Drone RTMP Streamer

Aplikasi Windows untuk menerima live stream RTMP dari Drone/HP dan menampilkannya dengan latensi ultra-rendah (WebRTC) ke layar penuh (HDMI Switcher) maupun Browser Source di vMix / OBS Studio.

## Download Installer

Unduh installer terbaru di halaman [Releases](https://github.com/ampuh98/ampuh-drone-streamer-releases/releases):

- **Versi v1.1** (`Setup_AmpuhStreamer_v1.1.exe` — Windows 64-bit)

## Fitur Utama

- **RTMP Server & WebRTC Ultra Low Latency** (didukung oleh MediaMTX).
- **Output Fullscreen** langsung ke layar utama atau monitor extend (HDMI Switcher).
- **Output Bersih ke vMix / OBS** melalui Browser Source (`http://127.0.0.1:8081/?key=...`).
- **Auto-Konfigurasi Firewall** saat instalasi (TCP `1935`, `8889`, `8081` & UDP `8189`).
- **Trial 7 Hari & Aktivasi Lisensi Offline**.

## Cara Penggunaan Singkat

1. Jalankan `Setup_AmpuhStreamer_v1.1.exe` sebagai Administrator untuk menginstal aplikasi dan membuka port firewall yang diperlukan.
2. Buka **Ampuh Drone Streamer** dan jalankan server.
3. Arahkan RTMP Push dari aplikasi Drone (misalnya DJI Fly / Litchi) ke alamat RTMP lokal yang tampil di aplikasi (`rtmp://<IP-PC>:1935/live/<stream_key>`).
4. Tampilkan output melalui tombol Fullscreen atau masukkan URL Web Player ke Browser Source di vMix / OBS Studio.

## Kontak & Informasi Resmi

- Halaman Resmi: https://msha.ke/ampuh
- Lisensi Pihak Ketiga: lihat [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)
