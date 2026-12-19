# Deauther Dual-Band ESP32-C5

Sketch: `deauther_esp32c5.ino` (satu file, HTML UI sudah di-embed).

## Fitur
- Scan 2.4 GHz + 5 GHz, pilih target per BSSID
- Deauth / Disassoc / keduanya via `esp_wifi_80211_tx`
- Channel hop: off, 2.4G, 5G, dual-band
- UI web lokal (`http://192.168.4.1`), AP: `Deauther-C5` / `deauther123`
- Statistik frame, target, durasi, channel

## Build jadi .bin

### Opsi A — Arduino CLI
```powershell
arduino-cli core update-index --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core install esp32:esp32 --additional-urls https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli compile --fqbn esp32:esp32:esp32c5 .\deauther_c5 --output-dir .\build
```
Hasil: `build\deauther_c5.ino.bin` (dan `*.bootloader.bin`, `*.partitions.bin`).

### Opsi B — Arduino IDE
1. Preferences → Additional Boards Manager URL: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
2. Boards Manager → install `esp32 by Espressif Systems` (3.x)
3. Pilih board `ESP32C5 Dev Module`
4. Sketch → Export Compiled Binary
5. Ambil `deauther_c5.ino.bin` di folder build

## Opsi C — Build di web (GitHub Actions, tanpa upload lokal)

Workflow `.github/workflows/build.yml` sudah disiapkan.

1. Push repo ini ke GitHub (publik atau privat).
2. Buka tab **Actions** → workflow **Build ESP32-C5 Bin** → **Run workflow**.
3. Tunggu selesai, unduh artifact **esp32c5-deauther-bin**.
4. Di dalamnya ada `*.bin` dan `firmware-merged.bin`.
5. Flash dari browser (lihat bawah) atau `esptool` lokal.

Alternatif web tanpa GitHub Actions: **Wokwi** untuk simulasi, atau **Gitpod / GitHub Codespaces / Replit** lalu jalankan `arduino-cli compile` di terminal cloud, unduh file `.bin` lewat file explorer.

### Flash dari browser
- Buka **https://esphome.github.io/esp-web-tools/** (Web Serial, butuh Chrome/Edge desktop).
- Atau **https://install.wled.me/** tidak cocok karena firmware WLED.
- Cara paling pas: unggah `firmware-merged.bin` ke repo GitHub, lalu pakai **ESP Web Tools** dengan manifest:

```json
{
  "name": "Deauther ESP32-C5",
  "builds": [
    { "chipFamily": "ESP32-C5", "parts": [
      { "path": "firmware-merged.bin", "offset": 0 }
    ]}
  ]
}
```

Simpan sebagai `manifest.json` di root repo (mis. folder `gh-pages`), aktifkan GitHub Pages, lalu buka URL Pages dengan Chrome dan klik Install.

## Flash
```powershell
esptool --chip esp32c5 -p COMx -b 460800 write_flash 0x0 build\deauther_c5.ino.merged.bin
```
Atau flash file terpisah:
```powershell
esptool --chip esp32c5 -p COMx -b 460800 write_flash 0x0 build\deauther_c5.ino.bootloader.bin 0x8000 build\deauther_c5.ino.partitions.bin 0x10000 build\deauther_c5.ino.bin
```
Offsets bisa berbeda tergantung board/core; cek `build\*.merged.bin` atau partisi board. Kalau ada boot_app0: tambahkan `0xe000 build\boot_app0.bin`.

## Pemakaian
1. Hubungkan ke AP `Deauther-C5` (pass `deauther123`)
2. Buka `http://192.168.4.1` (atau captive portal muncul)
3. Scan → centang target → pilih mode & hop → Jalankan

Hanya untuk jaringan milik sendiri / lab terisolasi.
