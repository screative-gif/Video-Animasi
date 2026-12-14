# STANDAR PRODUKSI — acuan emas dari hasil final

Ditetapkan 2026-11-08 dari proyek **Home Alone (1990), "Kalau Jebakan Kevin Nyata, Maling Itu Nggak Akan Selamat"** yang disetujui pengguna di G6 (`projects/20261107-home-alone/`, diarsipkan pengguna di luar Context). **Diperbarui 2026-11-09 dengan pelajaran proyek A Quiet Place (2018), "Film Horor yang Bikin Satu Bioskop Takut Ngunyah Popcorn"** (G6 disetujui pengguna 2026-11-08; ringkasan di bagian 11), **keputusan pengguna 2026-11-09: maskot = katalog tetap di `maskot_kit.zip`** (bagian 2.1), **dan keputusan pengguna 2026-11-09: baju hijau = pilihan utama untuk semua video berikutnya** (bagian 2.1; cut-down A Quiet Place 1:45, G6 2026-11-09). **Diperbarui 2026-11-19 dengan pelajaran Hoppers (2026)** (G6 disetujui pengguna 2026-11-19; bagian 12), **Agak Laen (2024)** (G6 disetujui pengguna 2026-11-19; bagian 13), **dan Laut Bercerita (2026)** (G6 disetujui pengguna 2026-11-19; bagian 14). **Diperbarui 2026-11-23 dengan pelajaran Ramayana: Part 1 (2026)** (G6 disetujui pengguna 2026-11-23; bagian 15). Semua agent wajib mengikuti dokumen ini untuk film berikutnya. Kalau dokumen lain bertentangan, dokumen ini yang berlaku, kecuali pengguna memutuskan lain di brief.

Skrip produksi dan sprite maskot disimpan pengguna di luar Context dalam **`maskot_kit.zip`**. Minta pengguna melampirkannya saat tahap yang membutuhkan dimulai (lihat bagian 10).

## 1. Format dan durasi

| Item | Standar |
|---|---|
| Kanvas | 9:16, 1080×1920, 30 fps |
| Durasi | Default Shorts 60–90 dtk. Bila pengguna minta ±2 menit, target 115–125 dtk (Home Alone final 2:11, disetujui). Durasi spesifik dari pengguna diikuti (A Quiet Place cut-down 1:45 → 105,8 dtk, disetujui) |
| Tempo VO | 1.3x lewat time-stretch tanpa ubah pitch (`atempo=1.3`) |
| Hitung naskah | **2,6 kata/detik** untuk dialog duo di 1.3x, sudah termasuk jeda (hasil ukur Home Alone: 339 kata → 129 dtk). Untuk 120 dtk: ±310 kata. **Solo cowok (Denas) generate di 1.3x: ±2,8–3,0 kata/detik** (Agak Laen 221 kata → 79,7 dtk; Hoppers 181 kata → 64,3 dtk; Ramayana 208 kata → 70,3 dtk). **Nada tenang-sendu dengan banyak jeda dramatis: ±2,6 kata/dtk** (Laut Bercerita 184 kata → 71,1 dtk VO). Rumus lama 2,87 kata/dtk terlalu optimis untuk duo |
| Pre-roll | VO mulai di 0:00.400 supaya ada ruang untuk SFX pembuka |
| Ekor | ±1,0–1,3 dtk setelah kata terakhir, untuk SFX penutup + frame loop |

## 2. Maskot

### 2.1 Tampilan
- **Maskot = KATALOG TETAP (keputusan pengguna 2026-11-09).** Setiap proyek hanya memakai maskot, ekspresi, dan sprite yang ada di `maskot_kit.zip`, diaktifkan dengan `tools/pakai_maskot.py <set>`. **Tidak membuat warna baju baru, tidak recolor, tidak membangun ulang sprite**, kecuali pengguna sendiri memintanya secara eksplisit.
- **Warna baju default = HIJAU batik asli untuk semua video dan semua tema** (keputusan pengguna 2026-11-09): `maskot_cowok_hijau`, `maskot_cewek_hijau`, `maskot_cewektj_hijau`. Set warna tema (cowok `ungu_horor` / `biru_keluarga`; cewek `oranye_keluarga` / `rose_romansa`; cewek tanpa jilbab `koral_romansa`) **tetap disimpan di katalog** dan hanya dipakai bila pengguna memintanya di brief/G0.
- **Tanpa bayangan atau cahaya tepi berwarna** (rim light/glow ditolak pengguna). Glow/vinyet berwarna boleh di latar, tidak pernah di maskot.
- **Maskot wajib setajam background**: tanpa halo/garis putih di tepi tangan & badan, tanpa bolong putih, putih mata utuh, logo Seakun HD terbaca. Semua sudah ditangani di set katalog; jangan pernah memperbesar sprite dengan Lanczos/bicubic biasa.
- Kalau warna maskot kurang kontras dengan dunia visual, **ubah latarnya, bukan maskotnya.** Baju hijau di latar gelap kehijauan (ruang sunyi A Quiet Place) tetap terbaca; hindari latar hijau terang/sejenuh baju. Di latar gelap, beri pool cahaya hangat lembut di belakang maskot (di latar, bukan di maskot) supaya rambut hitam terbaca (Hoppers).
- Varian cewek default **berjilbab** (keputusan pengguna 2026-11-07). Cewek tanpa jilbab hanya bila diminta di brief/G0.

### 2.2 Gerak
- **Saat bicara, yang bergerak hanya mulut.** Badan tidak boleh bergetar, memantul, atau miring mengikuti volume suara.
- Micro-motion idle tetap ada tapi pelan: ayunan vertikal ±2,5 px (sin, 0,5 Hz), miring ±1° (0,35 Hz), napas skala ±1,2% (0,45 Hz).
- Masuk: slide dari bawah dengan easeOutBack 0,45 dtk. Ganti ekspresi: squash kecil 7% → normal dalam 0,25 dtk.
- Maskot tidak pernah melayang: selalu terpotong di tepi bawah layar (cowok 15–20% tinggi sprite, cewek 14% supaya logo dada tetap terbaca; cek logo di still — Hoppers memakai 15%).
- Pada scene panjang (satu baris VO = satu scene), ekspresi berganti **di kata kunci** (anchor kata, §5), bukan per baris.

### 2.3 Lipsync
- Mulut berganti per frame dari amplitudo VO pembicara (`tools/envelope.py`): RMS < 0,16 → mulut asli ekspresi; 0,16–0,38 → I/E; 0,38–0,7 → O/E/U/I; > 0,7 → A/O. Tahan minimal 3 frame per bentuk.
- Cewek: viseme E diganti I, dan M/B/P tidak dipakai. Mulut tertutup = mulut asli ekspresi.
- Ekspresi yang punya lipsync: cewek E01, E02, E06, E07, E08, E09, E11; cowok E01, E04, E06, E07, E08, E11, E12. **Saat bicara hanya pakai ekspresi ini**; ekspresi lain hanya untuk maskot yang sedang mendengar.
- **QC wajib:** strip 8 frame wajah pembicara di dua baris berbeda; mulut harus berubah. Cocokkan label pembicara tanpa membedakan huruf besar/kecil (render pertama Home Alone lolos tanpa lipsync karena "CEWEK" vs "cewek"). Label: `COWOK`→`cowok`, `CEWEK`→`cewek`, `CEWEK2`→`cewektj`. Crop strip di area mulut (mode A solo, maskot tinggi 720: y ±1540–1780), bukan kepala atas.

### 2.4 Pose terlarang
- Cek lembar ekspresi terhadap pose ikonik dan materi promosi film, **termasuk poster yang dilampirkan pengguna**. Home Alone: **E03 berjilbab (tangan di pipi)** tidak dipakai. A Quiet Place: **jari di bibir ("ssst") dan tangan menutup mulut** dilarang (E05/E10 dan pose sejenis) — diganti ikon 🔇 flat, ekspresi E06/E07, atau menahan napas tanpa tangan. Hoppers: **E06 cowok (bersedekap + alis turun) mirip beruang di poster** → diganti E11/E07; E03 (kaki menendang) dan E05 (tangan dekat mulut) tidak dipakai. Laut Bercerita: poster = tangan terangkat di samping kepala → **E01, E03, E08, E12 (tangan terangkat)** tidak dipakai; S07 memakai E04. Ramayana: poster = dua tokoh berhadapan + busur → tidak ada ekspresi yang mirip; yang dilarang adalah properti/kostum (busur, panah, mahkota, kulit biru, kostum tokoh suci) dan komposisi berhadapan.

### 2.5 Tata letak (kanvas 1080×1920)
| Mode | Posisi |
|---|---|
| A duo | Cewek kiri (x 40, tinggi 700), cowok kanan (x 575, tinggi 720), bawah terpotong. Dua cewek: x 40 / 575, tinggi 700 |
| A solo | x 245, tinggi 720 (tengah), bawah terpotong |
| B PiP | Kotak 400×400, radius 44, border 8 px #14141C, latar gradasi kuning-oranye, kiri bawah (left 44, bottom 210) |
| D reaksi | Satu maskot tinggi ±760–780, x ±150–300, 1,5–2 dtk |
| Porsi tampil | A+B+D 40–60% (Home Alone ±55%, A Quiet Place ±49%, Agak Laen ±56%, Laut Bercerita ±56%, Ramayana 60%; Hoppers ±62% diterima pengguna). **Ukur di engine** (renderAt per 0,1 dtk, cek display `mA`/`pip`), bukan perkiraan |

## 3. Subtitle

| Item | Standar |
|---|---|
| Font | **Fredoka Bold 58 px** (OFL, `@fontsource/fredoka`) |
| Warna | Putih, stroke 10 px #14141C (`paint-order: stroke fill`), tanpa kotak |
| Kata kunci | #FFD23F (oranye #F08A24 untuk satu kata penekanan), maksimal satu frasa per tampilan |
| Pemenggalan | Per tanda baca dulu (, . ! ? : …), lalu digabung sampai **maks 44 karakter** per tampilan (2 baris). Frasa > 44 karakter **dibagi seimbang** per kata (panjang ÷ ceil(panjang/40)), bukan dipotong di 34 karakter (Ramayana: "…istirahat di / tengah jalan" janggal). **Potongan < 16 karakter digabung dengan potongan berikutnya lalu dibagi seimbang** (Ramayana: "Satu," sempat tampil 0,25 dtk). Singkatan seperti "St." dan judul "Ramayana: Part 1" tidak boleh dipenggal. **Kata ulang berhubung ("hewan-hewan", "kupu-kupu") ditampilkan dengan tanda hubung tak-putus (U+2011)** supaya tidak dipenggal di tengah (Hoppers) |
| Timing | Proporsional jumlah karakter di dalam baris VO |
| Posisi | Mode A/D dengan maskot: top y 1000–1060 (di atas kepala maskot). Tanpa maskot: top **y ≤ 1360** supaya blok 2 baris selesai sebelum **y 1500** (zona caption/tombol platform). PiP aktif: top **1160** (1235 menabrak kotak PiP saat 2 baris — temuan A Quiet Place) |
| Hening disengaja | Tampilkan "…" selama hening supaya penonton tahu itu disengaja |
| Ekspor | Dibakar di video + `05_edit/subtitles.srt` untuk YouTube (SRT dibuat dari fungsi `chunks()` engine yang sama) |

## 4. Tipografi grafis
- Judul, angka, kinetic text: **Baloo 2 ExtraBold**, isi kuning #FFD23F atau putih, stroke 14 px #14141C, bayangan padat 0 10 px #14141C.
- Kartu sumber: Fredoka SemiBold 30–32 px, panel #EEF4FF, border 5 px #14141C, radius 18, bayangan padat 0 7 px. Label kecil di atas (mis. "SUMBER", "FAKTA · THR, WIKIPEDIA", "KATA KRASINSKI · BLOODY DISGUSTING"). Tampil minimal 1,5 dtk. Angka yang bisa berubah (skor RT, box office) diberi label sumber + tanggal akses di layar. **Bila pengguna memutuskan tanpa kartu sumber (Ramayana G1), label sumber kecil di layar juga tidak dipakai**; fakta tetap tercatat di `sources.md` dan `rights_log.md`.
- **Teks di dalam ikon/objek miring** (tiket, papan, label) ditulis di **dalam grup SVG objek yang sama** (`translate → scale → rotate` satu kali), dicentang di area isi objek (bukan di tengah keseluruhan bila ada sobekan/garis putus-putus), dan ukurannya muat dengan margin. Jangan memutar teks dengan titik pusat terpisah (Laut Bercerita: "29 OKT" sempat miring tidak sejajar & terpotong lekukan tiket — dikoreksi pengguna di G6).

## 5. Dunia visual dan grafis
- Satu video dibagi ke 2–4 **dunia visual** yang punya fungsi cerita jelas (Home Alone: rumah bersalju = aman/nostalgia, lab rontgen = "versi nyata", storyboard pensil = balik layar, timbangan/TV = teori; A Quiet Place: ruang sunyi = tegang, ladang malam = keluarga/sayang, studio suara = balik layar; Hoppers: hutan berasap = dunia nyata yang familiar, peta blueprint = investigasi, dewan gelap = eskalasi; Agak Laen: pasar malam = receh/sepi, lorong rumah hantu = horor beneran, loket laris = ironi & angka; Laut Bercerita: ruang makan keluarga = yang menunggu, ruang diskusi 90-an = yang pergi, laut malam = jembatan film ↔ kenyataan; Ramayana: studio bioskop = kejutan & CTA, kosmos garis waktu = bukti angka, lobi interval = tradisi, panggung sendratari → layar raksasa = kedekatan budaya). Bookend: frame akhir = frame awal (loop).
- Semua ilustrasi orisinal HTML/SVG, outline #14141C 6–10 px, sudut membulat, ikon flat generik. Tidak ada tokoh, rumah ikonik, kostum, makhluk, atau properti ikonik film (A Quiet Place menghindari paku di tangga, lampu merah peringatan, bak mandi, desain makhluk; Hoppers memakai siluet satwa generik, berang-berang gaya blueprint, dan kupu-kupu ungu tanpa mahkota alih-alih desain karakter Pixar). Maskot tidak memegang properti ikonik.
- **Properti rumah tangga harus terasa rumah, bukan kantor:** meja makan keluarga = **bundar** dengan kursi mengelilingi (meja lurus panjang dikoreksi pengguna di G2 Laut Bercerita karena terasa seperti meja rapat).
- Gerak: easeOutBack untuk pop (0,3–0,45 dtk), stagger 0,25–0,55 dtk antar ikon, whip-pan + blur antarscene (0,17 dtk), shake hanya di momen dampak, freeze-frame untuk twist. Transisi bercerita (fade/cut ke hitam ≤ 0,2 dtk) boleh menggantikan whip bila naskah memintanya; hitam 0,3 dtk sebelum twist dengan audio digital zero diterima pengguna (Hoppers, Agak Laen).
- **Sinkron aksi ke kata (anchor kata):** transkripsi tiap file baris VO yang sudah final (faster-whisper, timestamp kata) → `05_edit/line_words.json` → anchor bernama di build (`build_aqp_contoh.py` / `build_hop.py` / `build_ram.py`) → elemen muncul tepat di kata kunci (mis. ikon lantai/gelas/batuk/bersin, ganti ekspresi). Selalu baca laporan anchor: kata yang salah dengar diganti dengan ejaan transkrip, jangan pakai posisi perkiraan. **Utamakan cocok tepat sebelum cocok mirip** (Hoppers: "pemusnahan" sempat menempel ke "pembunuhan"; Agak Laen: "Okir" menempel ke "Bokir").
- **Angka yang diucapkan muncul di layar setelah VO menyebutnya**, bukan sebelumnya; jeda sebelum angka diisi ikon pendukung (Ramayana: jam berputar sampai "dua puluh delapan menit", lalu "= 208 MENIT").
- Teks penting di x 60–1020, y 110–1500. Hindari 140 px kanan untuk teks. Ikon/benda boleh di zona bawah (y > 1500), teks tidak.

## 6. Aset film berhak cipta (poster)
- Footage/trailer **tidak dipakai** (default sejak Home Alone G1). Naskah tidak menulis "opsi trailer".
- Poster resmi boleh tampil **±1,8 dtk** di scene pengenalan film bila pengguna menyetujui di G0/G1 dan **mengirim filenya sendiri**. Tampil utuh, tidak di-crop, tidak di-recolor, border tipis, label kecil "Poster resmi · © <studio>" di bawahnya. Maskot tidak ditaruh di atasnya. Poster tidak dipakai di thumbnail/cover. Wajib dicatat di `rights_log.md` sebagai `PERLU KEPUTUSAN` → keputusan pengguna. Jangan pernah menyatakan aman dari klaim.

## 7. Audio

| Lapisan | Standar |
|---|---|
| VO | Master WAV 48 kHz 24-bit mono. Duo: gain per pembicara (Denas +5 dB, Zulfa −0,5 dB → ±−18,5 LUFS). **Take pengguna yang levelnya berbeda-beda: normalisasi per baris ke −18,5 LUFS** (A Quiet Place: selisih awal 5,7 LU). Jeda antarbaris 0,20 dtk, antarscene 0,30–0,35 dtk (cut-down ketat: 0,25 dtk + jeda napas 0,15 dtk, disetujui A Quiet Place 1:45), jeda dramatis sesuai naskah. Hening/jeda dramatis yang belum ada di take disisipkan saat perakitan (bukan dipadatkan) |
| Generate VO (ElevenLabs) | Satu take per scene; dua take hanya untuk hook/twist. Hindari tag `[excited]` (nada naik, ditolak di Agak Laen); pakai `[warmly]`, `[curious]`, `[playfully]`, `[sarcastic]`. **Nada tenang-sendu: pakai `[calmly]`, bukan `[softly]`** — `[softly]` terdengar berbisik (ditolak pengguna di G3 Laut Bercerita); CTA penutup juga `[calmly]` supaya tidak terdengar excited. **Hook berbasis fakta: `[confidently]` + satu kata kunci kapital**, bukan `[playfully]` (Ramayana G3: `[playfully]` membuat "ini" mendayu — nada naik lalu ditahan). Nama asing ditulis ejaan bunyi di read script (Hoppers: "Meybel" untuk Mabel; Ramayana: "Direktors Kat", "Ai-maks", "Part Wan"). Hoppers: 181 kata, 10 take = 2.004 kredit. Biaya & cadangan retake: §13 |
| Musik | Komposisi orisinal yang disintesis, mood mengikuti tema: keluarga/komedi = lonceng + pizzicato + shaker 116 BPM (`sound.py`); horor/misteri = drone rendah + ping sunyi + pad hangat di babak emosional + music box di penutup (`sound_aqp_contoh.py`); komedi-satir = pizzicato + marimba 104 BPM → drum + drone di eskalasi → hening → pad hangat + bel di penutup (`sound_hop.py`); komedi-horor = musik komedi yang putus ke drone + detak jantung di momen horor, lalu kembali ramai di ironi (`sound_ag.py`, Agak Laen); drama sendu/sejarah = piano + pad 66 BPM Am–F–C–G, putus ke hening di momen hilang, drone rendah di fakta nyata, mayor hangat di penutup (`sound_lb.py`, Laut Bercerita); fakta-film epik ringan = pad Dm–Bb–F–C + drum rendah 100 BPM, musik "berhenti" (pita melambat) + tik jam saat jeda, marimba di lobi, metalofon ala gamelan + gong di bagian budaya, resolusi ke F di CTA (`sound_ram.py`, Ramayana). Bagian musik mengikuti cerita (putus tajam di momen merinding). Bukan lagu dari film |
| SFX | Disintesis (swoosh, pop, bonk, ding, heartbeat, dll.) dan/atau **SFX ElevenLabs dari pengguna** (paket Starter berbayar = lisensi komersial; dikonfirmasi A Quiet Place). File pengguna dinormalisasi puncak dulu (beberapa menyentuh 0 dBTP). Peta file → cue dikonfirmasi pengguna; cue di `05_edit/sfx/cue_list.json`. Bila file pengguna tidak ada, SFX sintetis pengganti diterima pengguna (A Quiet Place 1:45; Hoppers; Agak Laen; Ramayana) |
| Hening digital zero | Pada hening disengaja VO, musik, dan SFX benar-benar nol (cek `max abs = 0`). Momen "senyap" saat VO tetap bicara → hanya musik/SFX yang nol |
| Mix | VO +6 dB; musik −9 dB + sidechain ducking dari VO (threshold 0.02, ratio 8, attack 15 ms, release 350 ms); SFX −8 dB; `loudnorm I=-14 TP=-1.5 linear=true` → **`aresample=48000`** → gain akhir +0,6 s.d. +2,3 dB (ukur dulu) → **`alimiter=limit=0.84:level=false`** (bila TP masih > −1,2 dBTP, turunkan ke `limit=0.78`–`0.80` — Laut Bercerita: +2,3 dB + 0,78 → −14,4 LUFS / −1,5 dBTP; Ramayana: +2,1 dB + 0,80 → −14,4 / −1,5). Target **−14 ±0,5 LUFS, true peak ≤ −1,2 dBTP**. Tanpa `aresample` + `level=false`, true peak terukur 0,0 dBTP (Hoppers). **Bila `vo_master.wav` sudah berisi pre-roll 0,4 dtk, jangan pakai `adelay` lagi** dan set offset engine = 0 |
| Lisensi | ElevenLabs **Starter plan** (berbayar = lisensi komersial) untuk VO & SFX. Dibuat saat langganan aktif — cek dengan `account_get_usage` (status `active`) sebelum generate. Bila konektor menolak `account_get_usage` (izin kurang, Agak Laen), minta pengguna mengonfirmasi langganan aktif dan catat di rights_log |

## 8. Render dan ekspor
- Engine: satu halaman HTML/SVG berbasis waktu, dirender frame-per-frame oleh Chrome headless lewat puppeteer-core (`render.js`). Duo: `engine.html` + `build.py` (Home Alone). Solo + anchor kata: `engine_aqp_contoh.html` + `build_aqp_contoh.py` (A Quiet Place); solo 3 dunia dengan PiP & reaksi: `engine_hop.html` + `build_hop.py` (Hoppers, di `hoppers_05_edit_v1.zip`); solo komedi-horor: `build_ag.py` + `scenes_ag.js` (Agak Laen, di `agak-laen_engine_v1.tar.gz`); solo drama 4 dunia yang memakai ulang gambar styleframe: `engine_lb.html` + `build_lb.py` + `sf_build.py` (Laut Bercerita); solo 4 dunia + PiP, dunia statis dari `sf_build.py` dan semua grafis dinamis di `engine_ram.js`: `build_ram.py` (Ramayana, di `ramayana_engine_v1.tar.gz`). ±5–12 fps di 1080p (Hoppers 65 dtk ≈ 6,6 menit; Agak Laen 81 dtk ≈ 3,5 menit; Laut Bercerita 72 dtk ≈ 3 menit; Ramayana 72 dtk ≈ 3,4 menit). Jalankan di background — tetapi **render yang berjalan saat chat jeda lama bisa berhenti di tengah**; cek log dan jalankan ulang di foreground (timeout ≤ 10 menit) bila perlu.
- Animatic G4: `render.js out.mp4 15 0.5` (540×960, 15 fps) + mix sementara; contact sheet tiap 3–6 dtk dengan garis y 1500. Untuk video ≤ 75 dtk, contact sheet still 24 titik (`still.js`) boleh menggantikan animatic penuh bila langsung disertai QC final (Laut Bercerita, Ramayana).
- Final: H.264 CRF 17 yuv420p + AAC 192 kbps 48 kHz, `+faststart`. Bitrate ±2–4 Mbps untuk grafis flat (Hoppers ±3,7 Mbps karena partikel bara + gradasi).
- Cover: frame 0:01.5 (judul + maskot) → `07_final/cover_v<N>.png`.

## 9. QC final tambahan (di luar checklist Dimas & BRAND)
- [ ] Strip lipsync: mulut berubah di minimal dua baris dari tiap pembicara.
- [ ] Maskot tajam, tanpa glow/halo putih, putih mata utuh, logo terbaca, badan tidak bergetar saat bicara.
- [ ] Semua subtitle selesai di atas y 1500; tidak menutupi wajah maskot; tidak bertabrakan dengan grafis/ikon.
- [ ] Tidak ada pose maskot yang mirip pose ikonik / materi promosi film.
- [ ] Loudness −14 ±0,5 LUFS, TP ≤ −1 dBTP (`ffmpeg ebur128=peak=true`); hening disengaja = digital zero.
- [ ] `blackdetect` tidak menemukan frame hitam yang tidak disengaja (transisi hitam sesuai naskah boleh; catat durasinya).
- [ ] Tidak ada layar lengang > 2–3 dtk tanpa perkembangan visual.
- [ ] Poster/aset film (kalau ada) sesuai bagian 6 dan tercatat di rights_log.
- [ ] Teks di dalam objek miring (tiket, papan) di-zoom: sejajar objek, tidak terpotong tepi/lekukan.

## 10. Skrip produksi & aset (`maskot_kit.zip`, di luar Context)

Disimpan pengguna di luar Context supaya tidak ikut terbaca di setiap chat. Dimas meminta pengguna melampirkan **`maskot_kit.zip`** saat tahap G2 ke atas dimulai. Isi: `tools/` + **katalog maskot** (8 set, lihat `claude/PIPELINE-MASKOT.md` §2). Selama belum dilampirkan, tandai `TERBLOKIR: menunggu maskot_kit` dan kerjakan bagian yang tidak membutuhkannya. Kit dikirim dalam beberapa part; cukup lampirkan part yang memuat set yang dipakai + `tools/` (Hoppers & Laut Bercerita: part 1, 2, 4 cukup untuk `maskot_cowok_hijau`; Agak Laen & Ramayana: part 1 sudah memuat `maskot_cowok_hijau` + `tools/`). Setelah ekstrak, folder harus berada di `/home/claude/maskot_kit` (skrip memakai path itu). **Bila produksi berlanjut di chat yang sama setelah jeda, cek dulu apakah workspace masih berisi file kerja** (`ls`) sebelum meminta lampiran ulang (Ramayana: workspace bertahan 3 hari).

| File | Fungsi | Agent |
|---|---|---|
| `tools/pakai_maskot.py` | **Aktifkan set maskot dari katalog** ke `/home/claude/assets` — jalur wajib | Edo |
| `tools/recolor_kit.py`, `recolor_cewek.py`, `make_mascot.py` (+ `prep_sprites.py`, `fix_holes.py`, `lipsprites*.py`, `esrgan.py`, `clean_sprite.py`, `logo_overlay.py`, `logo_cewek.py`, `mascot_tables.json`) | **Arsip** — tidak dipakai di produksi; hanya bila pengguna sendiri meminta warna/sprite baru | — |
| `tools/transcribe.py` | Transkripsi take VO (faster-whisper small, timestamp kata) | Vina |
| `tools/build_vo.py` (duo) / `build_vo_contoh_solo_aqp.py` (solo, normalisasi per baris, jeda dramatis) | Pecah take per baris, atempo, level, `vo_master.wav` + `vo_timing.md` | Vina |
| `tools/envelope.py` / `envelope_aqp.py` | Amplitudo per frame → string viseme per baris | Edo |
| `tools/sound.py` / `sound_aqp_contoh.py` | Musik + SFX orisinal + cue list (komedi / horor) | Adam |
| `tools/engine.html` (part1 + part2) + `build.py` | Engine duo (contoh Home Alone, 7 scene) | Edo/Adam |
| `tools/engine_aqp_contoh.html` + `build_aqp_contoh.py` | Engine solo 13 scene + anchor kata (contoh A Quiet Place) | Edo/Adam |
| `tools/render.js`, `tools/still.js` | Render MP4 / still uji | Adam |

Untuk film baru: salin engine yang paling mirip (duo/solo), pertahankan helper umum (maskot, PiP, subtitle, kamera, transisi, efek), lalu ganti blok scene sesuai naskah dan isi staging/anchor di build. Skrip Hoppers (`engine_hop.html`, `build_hop.py`, `sound_hop.py`, `prep_anim.py`, `assemble.py`) ada di `hoppers_05_edit_v1.zip` milik pengguna; skrip Agak Laen (`build_ag.py`, `scenes_ag.js`, `helpers_ag.js`, `sf_build.py`, `sound_ag.py`, `mix_ag.sh`, `build_vo_ag.py`, `envelope_ag.py`) ada di `agak-laen_engine_v1.tar.gz` milik pengguna; skrip Laut Bercerita (`sf_build.py`, `build_lb.py`, `engine_lb.html`, `build_vo_lb.py`, `prep_anim.py`, `sound_lb.py`) ada di `laut-bercerita_engine_v1.tar.gz` milik pengguna; skrip Ramayana (`sf_build.py`, `engine_ram.js`, `build_ram.py`, `build_vo_ram.py`, `words_ram.py`, `sound_ram.py`, `srt_ram.js`, `porsi.js`, `contact.py`) ada di `ramayana_engine_v1.tar.gz` + `ramayana_vo_v2.tar.gz` milik pengguna. Masukkan ke `tools/` bila `maskot_kit.zip` diperbarui.

## 11. Pelajaran A Quiet Place (G6 2026-11-08; cut-down 1:45 G6 2026-11-09)
1. **Maskot:** sumber lembar ekspresi hanya ±174 px per pose. Perbaikan manual yang dulu berulang (pecah, logo samar, sisa logo lama, halo putih di tepi tangan, putih mata terhapus, noda label sel) kini selesai di set katalog `maskot_kit`. Tidak boleh diulang per proyek — cukup pilih set dari katalog.
2. **Take VO pengguna:** satu file per scene; pilih take yang transkripnya paling dekat naskah; normalisasi per baris; hening/jeda dramatis disisipkan saat perakitan.
3. **Naskah dari sesi lama** menggantikan brief sesi baru, tetapi Dimas tetap memeriksa visualnya terhadap TALENT/STANDAR (pose terlarang, glow di maskot, ekspresi tanpa lipsync, opsi trailer) lalu Sefti menulis versi baru dengan changelog tanpa mengubah VO.
4. **Anchor kata** membuat aksi visual presisi ke VO; baca laporan anchor (kata salah dengar → pakai ejaan transkrip).
5. **QC animatic sebelum render penuh** menangkap tabrakan subtitle–grafis (3 kasus) dan layar lengang; perbaiki di engine lalu render final sekali.
6. **QC maskot pakai contact sheet 12 ekspresi + zoom 3×** setiap kali sprite berubah; bug di pose yang tidak muncul di styleframe (E06/E07) baru ketahuan di contact sheet lengkap.
7. **Cut-down dari video final (2:57 → 1:45):** potong per kalimat dari take lama (0 kredit), buang scene analisis yang tumpang tindih (S05, S09) dan kartu angka, pertahankan hook, poster, momen hening, dan payoff. Batas kalimat diselaraskan ke transkrip kata per kata; **selalu baca ulang transkrip tiap file baris** (kata "Ngobrol?" sempat terpotong karena batas digeser ke jeda terbesar). Di engine: hapus scene dari `ORDER`, geser indeks baris (`ls()/le()`), ganti anchor kalimat yang dibuang, tambah fade-out bila scene sebelum transisi-hitam ikut dibuang. Output diberi nama terpisah (`<slug>_105s_final_v<N>.mp4`), versi panjang tidak ditimpa.

## 12. Pelajaran Hoppers (G6 2026-11-19)
1. **Naskah dari pengguna:** Sefti tetap cek fakta tiap baris dan menandai hiperbola/penyederhanaan di LABEL, tapi teks VO pengguna tidak diubah bila pengguna menolak koreksi (G0). Bila naskah < 60 dtk, usulkan penutup; pengguna boleh menggantinya dengan kalimatnya sendiri (pertanyaan reflektif menggantikan CTA bernomor).
2. **Spoiler berat atas keputusan pengguna:** badge "⚠️ SPOILER <judul>" 0–3 dtk + caption dibuka ⚠️ SPOILER; VO tidak diubah; ending tetap tidak dibahas.
3. **Pose maskot dicek terhadap poster yang dilampirkan**, bukan hanya pose ikonik film (E06 ↔ beruang bersedekap).
4. **VO generate solo:** 1 take untuk scene biasa, 2 take untuk hook/twist; pecah per kalimat dari timestamp kata, transkrip ulang tiap file baris (0 kata hilang). Ukur median pitch per scene dan laporkan scene yang menonjol (S05/S06 ±175 Hz) supaya pengguna bisa memilih retake.
5. **Animatic → final dalam satu chat** layak untuk video ≤ 70 dtk: animatic 15 fps ±2,7 menit, final 30 fps ±6,6 menit. Perbaikan G4 utama: layar lengang 2–3 dtk di awal scene (isi elemen sejak awal scene, bukan menunggu kata kunci).

## 13. Pelajaran Agak Laen (G6 2026-11-19)
Proyek `projects/20261116-agak-laen/`, Shorts solo cowok 81,4 dtk, komedi-horor. Hanya poin yang belum tercatat di §1–12.
1. **Nada per fungsi scene (koreksi pengguna di G3):** pengguna menolak nada tinggi di **payoff angka** (S06, `[excited]` 200 Hz) dan **CTA penutup** (S07, `[happy]` 162 Hz); retake `[warmly]` turun ke 142 Hz dan 128 Hz lalu disetujui. **Hook dan twist boleh lebih tinggi** (S01 200 Hz, S04 172 Hz disetujui "udah pas"). Aturan: payoff & CTA pakai `[warmly]`; bagian bercerita ±125–135 Hz jadi patokan.
2. **Biaya & cadangan VO generate:** `eleven_v4` ≈ 1 kredit per karakter teks (termasuk tag; S02 310 karakter = 310 kredit). Hitung total dari `read_script.md` + `estimate_only`, lalu sisakan ±15–20% anggaran untuk retake nada (Agak Laen: 2.050 awal + 368 retake = 2.418 dari 2.500).
3. **Angka peringkat yang bisa bergeser** ("terlaris ke-…"): cek data terbaru sebelum naskah. Bila sudah berubah, VO memakai "sempat" dan layar menampilkan label "peringkat per <tahun>" + sumber terbaru (Agak Laen: #2 per 2024, #4 per Jan 2026; disetujui G1).
4. **Poster beresolusi rendah dari pengguna** (452×678): tetap tampil utuh ±2 dtk, catat di rights_log dan laporkan di G6 bahwa poster kurang tajam; minta file lebih besar bila ada.
5. **Durasi poster:** di naskah dengan pengenalan film ±2,3 dtk sebelum info berikutnya, poster boleh tampil ±2,0 dtk lalu langsung ke info berikutnya (tanpa kartu judul terpisah yang hanya muncul < 0,5 dtk). Disetujui G6.
6. **QC animatic menemukan 7 perbaikan** (ikon menabrak papan nama, latar terlalu ramai di kartu info, grafis kecil di scene analisis panjang, label grafik keluar area aman, dua momen lengang ±1,2–2 dtk, anchor salah cocok). Untuk scene analisis panjang dengan maskot mode A, grafis diletakkan di y 300–900 dengan ukuran besar (pill 62–66 px, kinetic 108–128 px) supaya tengah layar tidak kosong.

## 14. Pelajaran Laut Bercerita (G6 2026-11-19)
Proyek `projects/20261119-laut-bercerita/`, Shorts solo cowok 72,1 dtk, drama politik (tema aktivis hilang 1997–1998). Hanya poin yang belum tercatat di §1–13.
1. **Topik sejarah politik nyata:** konteks sejarah hanya angka/fakta bersumber ≥3 media (13 aktivis masih dinyatakan hilang menurut Komnas HAM), tanpa menuduh orang/lembaga, tanpa foto/nama korban nyata, tanpa visual kekerasan/aparat. "Hilang" divisualkan sebagai siluet memudar dan kursi kosong. Tokoh film diberi label "tokoh fiksi" bila terinspirasi orang nyata (disetujui G2).
2. **Hook relatable:** pengandaian dibuat umum ("salah satu anggota keluarga"), bukan peran spesifik ("kakak"), supaya siapa pun bisa merasa (koreksi pengguna G1). Detail adegan yang hanya bersumber satu outlet (mis. "empat piring") tidak dipakai sebagai fakta — hook memakai pengandaian.
3. **Kritik dari ulasan** (mis. CNN Indonesia) boleh diusulkan sebagai bagian "penilaian jujur", tetapi pengguna memilih membuangnya demi durasi/fokus emosi — tawarkan sebagai opsi di G1, bukan default.
4. **Nada tenang-sendu:** `[softly]` terdengar berbisik → pakai `[calmly]` untuk bagian bercerita, kutipan, dan CTA (§7). Retake cukup per scene yang dikomentari (3 take = 510 kredit).
5. **Trim tepi baris VO jangan terlalu ketat:** `silenceremove` dengan `start_threshold=-48dB:start_silence=0.03` memotong ±30 ms onset lembut ("Yu" di "Yunita") dan ekor kata ("…delapan" → transkrip "1990"). Pakai **`start_threshold=-60dB:start_silence=0.08`** dan batas akhir baris = min(awal kata berikut − 0,02; akhir kata terakhir + 0,35) + fade-out 30 ms. Konsekuensi: VO ±4% lebih panjang (68,1 → 71,1 dtk) — laporkan ke pengguna. Selalu transkrip ulang file baris dan bandingkan dengan transkrip take utuh.
6. **Pose terlarang dari poster** juga berlaku untuk gestur umum maskot (E01 melambai ≈ tangan terangkat di poster) — cek seluruh lembar ekspresi, bukan hanya pose ikonik.
7. **Styleframe → engine:** fungsi gambar dunia di `sf_build.py` dipakai ulang oleh `build_lb.py` (elemen dinamis — siluet, cahaya, kalender — dikeluarkan dari latar statis dan digambar di layer `fx`). Mempercepat engine dan menjamin final = styleframe yang disetujui.

## 15. Pelajaran Ramayana: Part 1 (G6 2026-11-23)
Proyek `projects/20261120-ramayana-part-1/`, Shorts solo cowok 72,0 dtk, fakta-film ("ada jeda 15 menit di bioskop"). Hanya poin yang belum tercatat di §1–14.
1. **Hook dari klaim pengguna (angka durasi/jeda):** Dimas cek dulu di G0. Sumber internasional bisa beda angka (Hindi ±195–196 mnt, VOX Dubai 210 mnt, jadwal Indonesia 208 mnt). Minta bukti pengguna (halaman jadwal bioskop + berita lokal), lalu VO menyebut **konteks sumbernya** ("di jadwal bioskop kita", "di pemutaran IMAX di Jakarta"). Jangan menjumlahkan atau membandingkan angka yang statusnya belum jelas (mis. 208 + 15). Siapkan judul cadangan yang tetap aman bila klaim lemah — pengguna memilih judul cadangan.
2. **Film dengan tokoh suci/religius:** maskot tidak berkostum atau berperan sebagai tokoh/dewa; tanpa busur, mahkota, kulit biru. Tokoh diwakili **orb abstrak berlabel nama** (RAMA biru / RAHWANA jingga), dan budaya diwakili **siluet penari sendratari generik** + tekstur batik Seakun. Palet poster boleh dijadikan suasana warna (kabut biru vs bara jingga) tanpa meniru komposisi berhadapan. Disetujui G2.
3. **Nada hook (koreksi pengguna G3):** lihat §7 — `[confidently]` + satu kata kunci kapital untuk hook berbasis fakta. Ukur durasi dan kontur pitch kata yang dikomentari (Ramayana: "ini" 0,42 → 0,34 dtk, kontur naik → turun). Retake hook 2 take = 326 kredit.
4. **Memecah take generate per baris:** cari batas baris dari **kata pembuka tiap baris** (8 huruf pertama, dicocokkan dengan gabungan 1–3 token transkrip), bukan dari proporsi jumlah kata — angka yang ditulis sebagai kata ("lima belas") dibaca whisper sebagai digit ("15"), sehingga proporsi meleset (baris "Serius." dan "Menurut aku" sempat salah potong).
5. **Transkripsi per baris untuk anchor:** `initial_prompt` = teks naskah membantu ejaan, tetapi bisa berhalusinasi atau menghilangkan kata (2 dari 19 baris). Bandingkan dengan naskah; baris yang menyimpang ditranskrip ulang tanpa prompt. Hasil: 31/31 anchor cocok persis.
6. **Kartu jadwal/angka tanpa logo pihak ketiga:** kartu jadwal generik (tanpa logo Cinépolis/XXI), chip lokasi "IMAX · Jakarta" tanpa logo.
7. **QC G4 (still 26 titik) menemukan 6 perbaikan**, QC final menemukan 1 (lengang 3 dtk saat VO menyebut angka panjang → ikon jam). Render final 30 fps ±3,4 menit, jadi render ulang setelah QC final masih layak dalam satu chat.
