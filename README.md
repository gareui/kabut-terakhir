# Kabut Terakhir 🌫️🔔

Game browser gabungan konsep: eksplorasi siang (Age of Harvest), Undian Takdir warga (Slotbound),
siklus bangun-siang/bertahan-malam (The Last Spell / Runehold), combat turn-based + luka per
bagian tubuh (Stoneshard / Age of Harvest), dan keserakahan harta yang menebalkan kabut malam
(Greed & Darkness).

## Cara main
- **Siang (90 detik):** gerak dengan joystick/WASD/ketuk tujuan. Tebang 🌲, tambang 🪨, petik 🫐,
  ambil harta di reruntuhan 🏺 (gold besar, tapi 🌫️ Serakah +1 → kabut malam makin pekat,
  musuh makin banyak & kuat). Putar **🎰 Undian Takdir** (12🪙) untuk warga baru:
  Archer, Pemburu, Ksatria, Tabib, Pekerja, atau Warga Biasa.
  Bangun 🧱 Dinding, 🗼 Menara, ⚒️ Bengkel (pemulihan luka lebih cepat) dengan memilih tombol
  lalu mengetuk lokasi di area desa.
- **Malam:** turn-based. Kamu punya budget gerak + 2 AP (Serang/Obati), lalu warga & menara
  bertindak, lalu musuh bergerak menyerang warga/dinding/Lingkaran Cahaya.
- **Luka per bagian tubuh:** kepala (sering miss), tangan (damage turun; archer tangan kritis
  tidak bisa menembak), kaki (gerak malam pendek), dada. Sembuh perlahan tiap fajar,
  lebih cepat dengan bengkel/tabib/makanan.
- **Tujuan:** bertahan **10 malam**. Boss tiap 3 malam; malam ke-10 adalah 🌑 Sumber Kabut.
  Lingkaran Cahaya padam atau kamu gugur = tamat.

## Teknologi
Phaser 4.3.0 (dibundel lokal `phaser.min.js`), sprite pixel prosedural, Y-sort 2.5D,
touchscreen landscape + keyboard. Tes headless: buka `index.html?test=1`.

## Batas jujur v1
Satu arena desa, sprite prosedural sederhana, belum ada suara/save, warga bertindak otomatis
saat malam (yang kamu kendalikan langsung hanya Penjaga), belum ada upgrade/item antar-hari.
