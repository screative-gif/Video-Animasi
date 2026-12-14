# BRAND.md — Identitas Visual Kanal

File acuan wajib untuk semua agent. Bagian bertanda **[ISI]** belum ditetapkan pemilik brand. Selama masih kosong, pakai **Default** dan catat di `status.md`. Jangan mengarang nilai lain. Nilai bertanda **(final)** ditetapkan dari hasil yang disetujui pengguna di G6 (Home Alone & A Quiet Place, 2026-11-08); spesifikasi teknis lengkap ada di `claude/STANDAR-PRODUKSI.md`.

Brand: **Seakun**. Maskot dan logonya dijelaskan di `brand/TALENT.md`.

Nama kanal yang ditampilkan: **[ISI]** — Default: tidak ada nama kanal atau watermark terpisah di layar; identitas cukup lewat maskot dan logo Seakun di pakaian maskot (logo harus terbaca jelas).

## 1. Palet warna

| Peran | Hex | Pemakaian |
|---|---|---|
| Primer brand | **#08A081** | Warna identitas Seakun, pakaian maskot bawaan, aksen bila tema netral |
| Garis / tinta | **#14141C** (final) | Outline semua grafis, stroke teks, border kartu, bayangan padat, outline logo maskot |
| Aksen kuning | **#FFD23F** (final; setara `#FFC94A`) | Judul, kata kunci subtitle, angka, burst |
| Latar gelap | **[ISI]** — Default: `#0F1717`; final Home Alone navy malam `#0E1A36`–`#1C2F5C`; final A Quiet Place hitam kehijauan `#0B1412`–`#1B2C27` dan navy studio `#0D111C`–`#151C2E` | Latar grafis, panel |
| Teks terang | Putih `#FFFFFF` untuk subtitle; `#EEF4FF` untuk panel kartu | Teks utama |
| Peringatan | **[ISI]** — Default: `#E5484D` (final: `#E8483C` / `#E0413A`) | Label SPOILER, BONK, stempel, gelombang suara bahaya |
| Netral | **[ISI]** — Default: `#8A9696` | Teks sekunder, garis tipis |

Aturan:
- Maksimal tiga warna dominan per frame: latar, teks, satu aksen.
- **Palet dunia visual per proyek** ditetapkan Edo di `04_motion/style_guide.md` dan disetujui di G2. Yang tetap di semua proyek: tinta #14141C, aksen kuning, gaya kartu, font (bagian 2), dan subtitle (bagian 3).
- Latar di belakang maskot harus kontras dengan warna pakaiannya.
- Kontras teks terhadap latar minimal 4,5:1. Subtitle selalu memakai stroke gelap tebal.
- Cahaya/vinyet berwarna (mis. merah horor) hanya di latar, tidak pernah di maskot.

## 2. Typography

| Peran | Font | Bobot | Lisensi |
|---|---|---|---|
| Judul / hook / kinetic text | **Baloo 2** | ExtraBold 800 | SIL Open Font License (`@fontsource/baloo-2`) |
| Subtitle | **Fredoka** | Bold 700 | SIL Open Font License (`@fontsource/fredoka`) |
| Kartu sumber, label | **Fredoka** | SemiBold 600 | SIL Open Font License |
| Angka / skor / data | **Baloo 2** | ExtraBold 800 | SIL Open Font License |

Ukuran pada kanvas 1080x1920:

| Elemen | Ukuran | Batas |
|---|---|---|
| Teks hook / judul layar | 88–130 px | Maksimal 5 kata per layar, stroke 14 px, bayangan padat 10 px |
| Kinetic text kata kunci | 72–110 px | 1–3 kata |
| Subtitle | 58 px | Lihat bagian 3 |
| Kartu sumber | 30–32 px | Label kategori kecil di atasnya 22 px huruf kapital |
| Label poster/hak cipta, label sumber angka | 26 px | 1 baris |

Untuk 16:9 (1920x1080), kalikan ukuran sekitar 0,75. Jangan memakai lebih dari dua keluarga font dalam satu video.

## 3. Aturan subtitle (final)

- Subtitle aktif di semua video, dibakar ke video. Teks persis sama dengan VO final. SRT diekspor terpisah untuk YouTube.
- Gaya: Fredoka Bold 58 px, putih, stroke 10 px #14141C (`paint-order: stroke fill`), tanpa kotak latar.
- Maksimal **2 baris**, maksimal **44 karakter per tampilan**.
- Pemenggalan per frasa: potong di tanda baca dulu, lalu gabungkan frasa sampai 44 karakter. Frasa yang lebih panjang dipecah per kata. Singkatan tidak boleh terpotong.
- Timing proporsional jumlah karakter di dalam baris VO. Durasi tampil minimal ±1 detik.
- **Posisi:** maskot mode A/D tampil → top y 1000–1060 (di atas kepala maskot). **PiP tampil → top y 1160.** Tanpa maskot → top **maksimal y 1360** supaya blok selesai sebelum y 1500.
- Hening disengaja: tampilkan "…".
- Formasi duo: tanpa label nama; gerak mulut maskot menunjukkan pembicara.
- Kata kunci diberi warna #FFD23F (atau oranye #F08A24 untuk satu kata penekanan), maksimal satu frasa per tampilan.
- Nama asing dieja sesuai sumber resmi.
- Subtitle tidak boleh menutupi wajah maskot dan tidak boleh bertabrakan dengan grafis/ikon; kalau bertabrakan, pindahkan grafisnya.

## 4. Layout dan area aman

Kanvas 9:16: **1080x1920**.

| Zona | Ukuran | Isi |
|---|---|---|
| Atas | 0–100 px | Kosong (UI platform) |
| Atas-tengah | 100–220 px | Boleh untuk judul hook dan kartu sumber; jangan untuk subtitle |
| Bawah | 1500–1920 px | **Tidak ada teks**. Maskot dan ikon/benda boleh menempati area ini |
| Kanan | 1020–1080 px | Tidak ada teks |
| Margin kiri | 0–60 px | Kosong untuk teks |
| Area aman teks | x 60–1020, y 100–1500 | Semua teks, grafis penting |

Penempatan (final):
- Mode A duo: **cewek kiri (x 40, tinggi 700), cowok kanan (x 575, tinggi 720)**; mode A solo: **x 245, tinggi 720**. Setengah badan dari tepi bawah.
- Mode B: PiP 400×400 di kiri bawah (left 44, bottom 210).
- Mode D: satu maskot tinggi ±780 dari bawah.
- Hook text: y 150–420, miring −3°.
- Kartu sumber: kiri atas (left 60, top 110–300).

Untuk 16:9, gunakan title safe 90% dan action safe 93%.

## 5. Bahasa gerak

| Item | Aturan |
|---|---|
| Karakter gerak | Tegas dan bermotivasi; masuk cepat, berhenti dengan sedikit pantulan. Tempo menyesuaikan mood (komedi memantul, horor menahan) |
| Easing | easeOutBack untuk pop masuk (0,3–0,45 dtk); easeInOutCubic untuk gerak kamera; tidak pernah linear |
| Stagger antar elemen | 0,25–0,55 dtk untuk ikon berurutan; untuk daftar yang diucapkan, elemen muncul tepat di kata (anchor kata) |
| Overshoot | Kecil untuk teks dan ikon (±5–10%); squash 7% untuk ganti ekspresi maskot |
| Maskot | Saat bicara hanya mulut yang bergerak; idle pelan (TALENT.md §5); tanpa glow/rim light |
| Kamera | Drift pelan (skala 1,02 ± 0,012), dolly-in di hook, zoom-out untuk mengungkap |
| Transisi khas | **Whip-pan horizontal + motion blur 0,17 dtk + SFX swoosh** antar scene. Transisi bercerita boleh: kertas sobek, TV dimatikan, layar membesar, zoom ke jendela, fade/cut ke hitam ≤ 0,2 dtk |
| Efek tekanan | Screen shake halus hanya di momen dampak; freeze-frame untuk twist; hening (layar meredup, audio nol) untuk momen merinding |
| Efek terlarang | Preset transisi acak, flash putih beruntun, glitch berlebihan, glow di maskot |

Hati-hati dengan flash cepat dan pola berkedip karena dapat mengganggu penonton sensitif.

## 6. Elemen grafis (final)

- **Kartu sumber:** panel `#EEF4FF`, border 5 px #14141C, radius 18, bayangan padat 0 7 px. Label kategori kecil di atas ("SUMBER", "FAKTA · …", "KATA <NAMA> · <MEDIA>"), lalu isi. Tampil minimal 1,5 dtk.
- **Angka yang bisa berubah** (skor RT, box office): label sumber + tanggal akses 26 px di bawah angka.
- **Label FAKTA/ANALISIS:** dibedakan lewat kartu sumber (fakta) dan bahasa VO ("menurut aku", "salah satu cara bacanya" untuk analisis).
- **Penghitung/skor:** pil kuning #FFD23F, border 6 px, Baloo 2 58 px (mis. "3/4").
- **Burst dampak:** bintang kuning bergaris tebal dengan teks merah, dipakai hemat.
- **Label spoiler:** teks "SPOILER" merah pada panel gelap, tampil di hook bila ada spoiler berat.
- Ikon: flat, garis tebal #14141C, sudut membulat, generik (tidak meniru properti film).
- **Poster resmi** (bila disetujui G1 dan filenya dari pengguna): utuh ±1,8 dtk, border 6 px, label "Poster resmi · © <studio>" 26 px di bawahnya, tanpa maskot di atasnya, tidak dipakai di thumbnail.
- End screen / CTA visual: maskot mode A + kartu pilihan bernomor (1/2/3) + pertanyaan untuk komentar; frame akhir kembali ke komposisi frame pertama (loop).
- Motif batik hijau dari pakaian maskot boleh dipakai sebagai tekstur latar tipis (opacity rendah).

## 7. Checklist QC brand

Dipakai Dimas di QC final dan Edo sebelum handoff.

- [ ] Maskot sesuai `brand/TALENT.md`: wajah, proporsi chibi, rambut/jilbab, siluet pakaian, outline, dan **logo Seakun terbaca jelas** di semua scene.
- [ ] Maskot dari `maskot_kit` (tajam), **tanpa glow/rim light/bayangan berwarna, tanpa halo putih di tepi tangan/badan, putih mata utuh**.
- [ ] Varian maskot dan formasi sesuai brief; duo = cewek kiri, cowok kanan.
- [ ] Pakaian bertema hanya mengubah warna; tidak meniru kostum, properti, atau ciri karakter film.
- [ ] Ekspresi cocok dengan emosi; saat bicara hanya ekspresi ber-lipsync; tidak ada pose yang mirip pose ikonik atau materi promosi film.
- [ ] **Lipsync aktif** (strip frame) dan badan tidak bergetar saat bicara; maskot tidak pernah membeku.
- [ ] Maskot tampil sekitar 40–60% durasi; hook dan penutup memakai mode A kecuali brief berbeda.
- [ ] Palet sesuai bagian 1 dan style guide proyek; maksimal tiga warna dominan per frame.
- [ ] Font hanya Baloo 2 + Fredoka; ukuran sesuai bagian 2.
- [ ] Semua teks penting di area aman (bagian 4); **subtitle selesai di atas y 1500** dan tidak bertabrakan dengan grafis.
- [ ] Subtitle sesuai bagian 3, sinkron, pemenggalan per frasa, bebas salah ketik.
- [ ] Gerak memakai easing dan transisi sesuai bagian 5; tidak ada layar lengang > 2–3 dtk tanpa alasan.
- [ ] Kartu sumber tampil untuk setiap fakta penting.
- [ ] Label spoiler muncul bila tingkat spoiler mewajibkan.
- [ ] Tidak ada flash beruntun yang berisiko bagi penonton sensitif.
- [ ] Nilai default yang dipakai karena **[ISI]** masih kosong sudah dicatat di `status.md`.
