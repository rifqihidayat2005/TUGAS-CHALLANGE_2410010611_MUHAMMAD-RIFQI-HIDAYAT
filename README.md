# Proyek IoT: Node-RED Dashboard + ESP32 (Wokwi) + MQTT

**NIM:** 2410010611

Repositori ini berisi dua pekerjaan:

1. **Tugas Individu (Proyek Mini)**: Dashboard Node-RED untuk kontrol relay dan monitoring suhu.
2. **Challenge**: Sistem kontrol jarak jauh Node-RED + EMQX + Wokwi (Level 1, 2, dan 3).

---

## Struktur Repositori

```
.
├── README.md
├── tugas_individu/
│   ├── flow_nodered_2410010611.json        # ekspor flow Node-RED
│   ├── esp32_2410010611/
│   │   └── esp32_2410010611.ino            # kode ESP32
│   ├── wokwi/                              # diagram.json + libraries.txt
│   ├── screenshot_dashboard.png            # (tambahkan)
│   └── video_demo.mp4                      # (tambahkan, maks. 60 detik)
└── challenge/
    ├── level1/ (sketch.ino, diagram.json, libraries.txt, flow_level1_2410010611.json)
    ├── level2/ (sketch.ino, diagram.json, libraries.txt, flow_level2_2410010611.json)
    ├── level3/ (sketch.ino, diagram.json, libraries.txt, flow_level3_2410010611.json)
    ├── screenshot/                         # (tambahkan)
    ├── video_demo.mp4                      # (tambahkan, maks. 2 menit)
    └── LAPORAN.md                          # laporan challenge
```

---

## 1. Tugas Individu

**Broker:** `broker.hivemq.com:1883`

### Fitur
- ESP32 mengirim suhu DHT22 setiap 3 detik.
- Relay (GPIO 26) dikontrol lewat `ui_switch` ("ON"/"OFF").
- Kecerahan LED (GPIO 2) dikontrol lewat `ui_slider` (PWM 0-255).
- Suhu ditampilkan di `ui_gauge`.

### Topik MQTT
| Fungsi | Topik | Arah |
|---|---|---|
| Suhu DHT22 | `iot/2410010611/sensor/suhu` | ESP32 -> Node-RED |
| Relay | `iot/2410010611/aktuator/relay` | Node-RED -> ESP32 |
| PWM | `iot/2410010611/aktuator/pwm` | Node-RED -> ESP32 |

### Rangkaian
| Komponen | Pin ESP32 |
|---|---|
| DHT22 (SDA) | GPIO 15 |
| Relay (IN) | GPIO 26 |
| LED (anoda, via resistor 220 ohm) | GPIO 2 |

---

## 2. Challenge

**Broker:** `broker.emqx.io:1883` (publik, tanpa TLS)

| Level | Fitur |
|---|---|
| 1 | Suhu (5 detik) ke gauge 0-50 C, switch LED, status LED kembali ke `ui_text` |
| 2 | + slider PWM, alarm suhu > 35 C (toast merah + topik alarm) |
| 3 | + mode AUTO/MANUAL, buzzer (GPIO 4), servo (GPIO 13), status semua aktuator |

### Topik MQTT
| Fungsi | Topik | Arah | Level |
|---|---|---|---|
| Suhu | `iot/2410010611/sensor/suhu` | ESP32 -> Node-RED | 1 |
| Kontrol LED | `iot/2410010611/aktuator/led` | Node-RED -> ESP32 | 1 |
| Status LED | `iot/2410010611/status/led` | ESP32 -> Node-RED | 1 |
| PWM | `iot/2410010611/aktuator/pwm` | Node-RED -> ESP32 | 2 |
| Alarm | `iot/2410010611/alarm/suhu` | ESP32 -> Node-RED | 2 |
| Mode | `iot/2410010611/mode` | Node-RED -> ESP32 | 3 |
| Buzzer | `iot/2410010611/aktuator/buzzer` | Node-RED -> ESP32 | 3 |
| Servo | `iot/2410010611/aktuator/servo` | Node-RED -> ESP32 | 3 |
| Status mode | `iot/2410010611/status/mode` | ESP32 -> Node-RED | 3 |
| Status buzzer | `iot/2410010611/status/buzzer` | ESP32 -> Node-RED | 3 |
| Status servo | `iot/2410010611/status/servo` | ESP32 -> Node-RED | 3 |

### Link Project Wokwi
- Level 1: (isi link)
- Level 2: (isi link)
- Level 3: (isi link)

---

## Cara Menjalankan

### A. Node-RED
1. Pasang Node.js, lalu jalankan `npm install -g --unsafe-perm node-red` dan `node-red`.
2. Buka `http://localhost:1880`.
3. Menu -> Manage palette -> Install -> `node-red-dashboard`.
4. Menu -> Import -> pilih file flow `.json` yang sesuai -> Deploy.
5. Buka dashboard di `http://localhost:1880/ui`.

Aktifkan satu flow pada satu waktu agar topik tidak bentrok.

### B. ESP32 di Wokwi
1. Buat project baru (ESP32, Arduino).
2. Salin `diagram.json`, `libraries.txt`, dan `sketch.ino` (atau file `.ino` tugas individu) ke project.
3. Library: DHT sensor library, Adafruit Unified Sensor, PubSubClient, dan ESP32Servo (Level 3).
4. Jalankan simulasi. Serial Monitor harus menampilkan "WiFi terhubung" dan "MQTT terhubung".

### C. Pengujian
- Ubah suhu DHT22 di Wokwi: gauge di dashboard ikut berubah.
- Switch ON/OFF: LED atau relay berubah dan status tampil di dashboard.
- Slider PWM: kecerahan LED berubah.
- Level 2: suhu di atas 35 C memunculkan notifikasi merah dan alarm.
- Level 3: uji mode MANUAL dan AUTO (suhu > 35 C: buzzer bunyi, servo 90 derajat).

---

## Dokumentasi

Screenshot dashboard, screenshot Serial Monitor, dan video demo disimpan di repositori ini
(lihat struktur di atas).

## Catatan
- Semua topik memakai prefiks `iot/2410010611/` agar tidak bentrok dengan mahasiswa lain di broker publik.
- Mode awal Level 3 adalah MANUAL; di mode AUTO perintah buzzer dan servo dari dashboard diabaikan.
