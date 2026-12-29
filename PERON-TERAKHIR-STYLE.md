# Peron Terakhir — Stickman Micro-Story Style (versi terakhir, 2026-12-29)

Gaya animasi yang dipakai channel **Peron Terakhir** ([youtube.com/@PeronTerakhir](https://www.youtube.com/@PeronTerakhir)) dan **RakeStory**: cerita stickman pendek standalone 32–42 detik, hook di frame pertama, twist tuntas di akhir — tanpa Part 2, tanpa voting A/B.

Engine animasi (open source, basis produksi): [github.com/SyedBahjat/claude-stickman-shorts](https://github.com/SyedBahjat/claude-stickman-shorts) — Remotion stickman shorts engine. Fork + dokumen ini: [github.com/muyassir22/claude-stickman-shorts](https://github.com/muyassir22/claude-stickman-shorts).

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

## Gerak natural (terbaru, 2026-12-29)
- Gerak hanya kalau adegannya butuh. Karakter yang menunggu/menatap/mendengar/membaca itu **diam wajar** (maksimal napas/kedip sangat halus). Kalau nggak perlu gerak, ya diam.
- Animasikan aksi bermakna saja: jalan ke tujuan, menyerahkan objek, membuka catatan, mengangkat HP, memeriksa bangku, menyapu senter sekali, menutup tirai. Satu aksi jelas, lalu ditahan.
- **Dilarang memaksa gerak kontinu** demi metrik: pacing bolak-balik, bob naik-turun, gestur lengan/kaki osilasi, ambient debu/streak cahaya, prop melayang/bergoyang, bayangan bergoyang. Gerak yang dipaksa terlihat aneh seperti cacingan — lebih buruk daripada diam.
- QA gerak bersifat deskriptif, bukan nol-diam: gerakan harus cocok beat narasi, adegan diam harus disengaja, dan tidak ada adegan slideshow beku padahal aksinya dijanjikan. Diam >1 detik itu fine saat menunggu/menatap/membaca.

## Caption frasa (terbaru, 2026-12-29)
- Caption tampil **per frasa utuh 3–5 kata sekaligus**, dipotong mengikuti koma/akhir kalimat/jeda napas dari timing ASR. Kata muncul satu-satu itu kecepetan dibaca.
- Kata yang sedang diucapkan di-highlight **putih**, sisa frasa kuning Montserrat Black 900 55px.
- Frasa muncul tepat saat kata pertamanya diucapkan, bertahan sampai frasa berikutnya mulai (~0,9–2,5 detik). Frasa <0,8 detik digabung ke tetangganya (maks 6 kata). Timing terkunci ke narasi: tidak lebih awal, tidak telat, tidak overlap.

## Audio
- Narasi perempuan Bahasa Indonesia (suara "Wondering Seashell"), speed 115, jeda antar kalimat ~0,2 detik.
- Loudness distandarkan -17 LUFS.

## Produksi & QC
- Render vertikal 1080×1920; inspeksi still hook, tiap eskalasi, dan twist sebelum render final.
- Verifikasi durasi, resolusi, frame rate, full decode, loudness, peak, timing caption, keterbacaan cover.
- Cek frame-by-frame: sendi patah, prop melayang/menutupi kepala, kaki meluncur, gerakan kamera (shake/zoom mendadak/balik arah = render ulang), dan gerak paksa tanpa makna.
- Ukur performa dari stayed-to-watch, average percentage viewed, dan completion pada umur video yang sebanding; ubah satu variabel per batch tes.

---
Style internal: `rakestory_stickman_story2`. Dokumen ini ringkasan publik versi terakhirnya — silakan share.
