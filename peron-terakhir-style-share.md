# Peron Terakhir — Stickman Micro-Story Style

Gaya animasi yang dipakai channel **Peron Terakhir** ([youtube.com/@PeronTerakhir](https://www.youtube.com/@PeronTerakhir)) dan **RakeStory**: cerita stickman pendek standalone 32–42 detik, hook di frame pertama, twist tuntas di akhir — tanpa Part 2, tanpa voting A/B.

Engine animasi (open source, basis produksi): [github.com/SyedBahjat/claude-stickman-shorts](https://github.com/SyedBahjat/claude-stickman-shorts) — Remotion stickman shorts engine.

## Struktur cerita
- Satu aturan aneh + satu objek/tempat konkret + satu twist yang mengubah makna gambar pembuka.
- Frame pertama: bahaya/kejadian ganjil sudah terlihat. Tanpa salam, backstory, atau penjelasan aturan sebelum hook.
- Eskalasi tiap 5–7 detik dengan konsekuensi visual baru; potong beat yang cuma mengulang info.
- Twist + payoff emosional di 5 detik terakhir; kalimat penutup nyambung balik ke hook.
- Judul: jam/angka spesifik + curiosity gap, contoh "Jam 23.47, Koper Itu Mengetuk 3 Kali dari Dalam 😳".
- Tiga pilar: twist-misteri, moral/emosional, "seandainya satu aturan berubah".

## Visual & kamera
- Stickman putih di background gelap sinematik, satu prop jelas per adegan (bangku peron, jam, koper, payung), prop menempel di tangan yang memegangnya.
- Kamera terkunci, tanpa shake/jitter sama sekali. Satu-satunya gerakan: zoom pelan satu arah (1.000 → 1.040) saat payoff, lalu ditahan. Tidak ada punch-in lalu balik.
- Setiap beat harus terbaca tanpa suara; caption tidak menutupi wajah, tangan, atau objek kunci twist.
- Cover: 2–4 kata besar + satu objek misteri yang terbaca di ukuran kecil.

## Caption & audio
- Caption kuning Montserrat Black 900 55px, word-synced mengikuti narasi kata per kata; kata kunci diwarnai putih.
- Narasi perempuan Bahasa Indonesia (suara "Wondering Seashell"), speed 115, jeda antar kalimat ~0,2 detik.
- Loudness distandarkan -17 LUFS.

## Produksi & QC
- Render vertikal 1080×1920; inspeksi still hook, tiap eskalasi, dan twist sebelum render final.
- Verifikasi durasi, resolusi, frame rate, full decode, loudness, peak, timing caption, keterbacaan cover.
- Cek frame-by-frame: sendi patah, prop melayang/menutupi kepala, kaki meluncur, dan gerakan kamera (shake/zoom mendadak/balik arah = render ulang).
- Ukur performa dari stayed-to-watch, average percentage viewed, dan completion pada umur video yang sebanding; ubah satu variabel per batch tes.

---
Style internal: `rakestory_stickman_story2`. Dokumen ini ringkasan publiknya — silakan share.
