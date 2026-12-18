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
  **Perintah posisi warga:** ketuk warga (atau tombol 👥 Perintah / tombol Q) lalu ketuk tanah —
  warga pindah dan menahan titik itu, sekali per ronde. Menara memprioritaskan musuh yang
  paling dekat Lingkaran Cahaya (paling mau bocor).
- **🌅 Berkah Fajar:** setiap selamat semalam, pilih 1 dari 3 upgrade acak (damage menara,
  dinding berlapis, jimat penolak kabut, takdir murah, dll.) yang berlaku permanen selama run.
- **Luka per bagian tubuh:** kepala (sering miss), tangan (damage turun; archer tangan kritis
  tidak bisa menembak), kaki (gerak malam pendek), dada. Sembuh perlahan tiap fajar,
  lebih cepat dengan bengkel/tabib/makanan.
- **Tujuan:** bertahan **10 malam**. Boss tiap 3 malam; malam ke-10 adalah 🌑 Sumber Kabut.
  Lingkaran Cahaya padam atau kamu gugur = tamat.

## Teknologi
Phaser 4.3.0 (dibundel lokal `phaser.min.js`), sprite pixel prosedural, Y-sort 2.5D,
touchscreen landscape + keyboard. Game feel: hit flash, partikel, screen shake, dan suara
sintesis WebAudio (toggle 🔊/📳 di kiri atas). Tes headless: buka `index.html?test=1`
(15/15 lulus di v3).

## Visual v3
Palet lembut sage/krem/slate, sprite membulat bersih tanpa label emoji di atas unit,
padang gradasi tanpa kotak-kotak, kabut malam tipis tidak menutupi gameplay,
HUD satu panel ringkas di atas, tombol sentuh besar, dan mode kompak untuk
layar pendek (HP landscape): panel luka/log disembunyikan, tombol satu baris geser.

## Batas jujur v3
Satu arena desa, sprite prosedural sederhana, belum ada save. Warga masih menyerang otomatis
(posisi bisa diperintah manual), suara sintesis sederhana bukan rekaman, upgrade hanya
berlaku selama satu run (belum ada meta-progression antar-run).
