# Langkah Pengerjaan PET Speaker

## 1. Persiapan

- Cek semua komponen sesuai daftar belanja.
- Cocokkan tulisan pin di tiap modul dengan alat ini.
- Siapkan multimeter, solder, timah, dan kabel jumper.

**Cek:** Semua komponen ada dan tidak ada yang rusak.

## 2. Tes ESP32 sendirian

- Pasang antena IPEX.
- Sambungkan hanya kabel USB, belum ada kabel lain.
- Upload program kedip (Blink) untuk LED di papan. Dari HP: compile jadi .bin, lalu upload lewat kabel OTG.

**Cek:** LED di papan berkedip.

## 3. Rakit jalur daya di perfboard

- ADAPTOR HARUS DICABUT.
- Solder DC jack, sekring, jalur +5V, jalur GND, dioda, dan kapasitor 1000µF.
- Garis dioda menghadap ke arah ESP32. Sisi bergaris kapasitor ke GND.

**Cek:** 1) Sebelum dicolok: mode bunyi, merah di +5V, hitam di GND. Tidak boleh bunyi terus. 2) Colok: ukur 4,8 sampai 5,2 V. 3) Cabut lagi.

## 4. Pasang ESP32

- Cabut adaptor dan USB.
- Pasang ESP32 di breadboard, sambungkan 5V lewat dioda, GND, dan kapasitor 470µF.

**Cek:** Cek korslet, colok adaptor, lampu daya ESP32 menyala.

## 5. Pasang layar

- Cabut listrik.
- Sambungkan layar. Tambahkan juga kapasitor kecil 100nF di dekat VCC layar.

**Cek:** Upload kode tes layar: muncul tulisan.

## 6. Pasang tombol

- Cabut listrik.
- Pakai dua kaki tombol yang berseberangan diagonal.

**Cek:** Upload kode tes tombol: Serial Monitor berubah saat ditekan.

## 7. Pasang 74HCT244, resistor, dan LED ring

- Cabut listrik.
- Titik atau lekukan IC menandai pin 1.
- Pasang 100nF di antara pin 20 dan pin 10, dan 100nF di dekat LED ring.
- +5V LED ring diambil dari perfboard, bukan breadboard.

**Cek:** Upload kode tes LED (12 LED): semua menyala.

## 8. Pasang amplifier dan speaker

- Cabut listrik.
- Speaker hanya ke output + dan -, jangan ke GND.
- +5V amplifier diambil dari perfboard. Tambahkan 100nF di dekat VIN.

**Cek:** Upload kode tes nada: speaker berbunyi.

## 9. Pasang mikrofon

- Cabut listrik.
- Mikrofon pakai 3V3, JANGAN 5V. L/R ke GND.
- Tambahkan 100nF di dekat VDD.

**Cek:** Upload kode tes mikrofon: angka di Serial Monitor naik saat bicara.

## 10. Upload kode kata panggil

- Compile pet_kata_panggil.ino (PSRAM OPI, partisi ESP SR 16M), lalu upload.
- Kode ini belum pernah diuji di perangkat asli.

**Cek:** Ucapkan "Hi ESP", bicara, lalu rekamanmu diputar ulang.

## 11. Hubungkan ke PET

- Sambungkan ESP32 dan HP ke Wi-Fi yang sama.
- Kode penghubung ke PET di Termux belum dibuat.

**Cek:** PET menjawab lewat speaker.

## 12. Penyelesaian

- Setelah stabil, pindahkan ke perfboard dan solder.
- Masukkan ke casing. Jauhkan mikrofon dari speaker, jangan pakai casing logam.

**Cek:** Ulangi cek korslet sebelum dicolok terakhir kali.
