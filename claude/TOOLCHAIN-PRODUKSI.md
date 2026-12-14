# Toolchain Produksi Tim Seakun

Dokumen acuan alat produksi untuk semua agent. Ditetapkan 2026-11-07, diperbarui 2026-11-08 (Home Alone), 2026-11-09 (A Quiet Place), 2026-11-09 (katalog maskot tetap), dan 2026-11-12 (plugin desain). Dimas memastikan tiap proyek memakai alat ini sesuai perannya dan mencatat alat yang dipakai di `status.md`. Standar hasil (ukuran, warna, audio, QC) ada di `claude/STANDAR-PRODUKSI.md`.

## Ringkasan

| Alat | Bentuk | Dipakai oleh | Fungsi utama |
|---|---|---|---|
| **`maskot_kit.zip`** | Arsip pengguna (di luar Context): **katalog maskot tetap** (8 set) + `tools/` | Semua | Sprite maskot siap pakai (pilih set, tanpa recolor/build ulang) dan semua skrip produksi |
| **Engine HTML/SVG + Chrome headless** | `tools/engine*.html`, `build*.py`, `render.js`, `still.js` | Edo, Adam | **Jalur terbukti** (Home Alone, A Quiet Place): animasi maskot, motion graphic, subtitle, timeline, render MP4 frame-per-frame |
| **Anchor kata** | faster-whisper per file baris VO → `line_words.json` → SPEC anchor di build | Edo, Adam | Aksi visual & ganti ekspresi tepat di kata kunci VO |
| **Remotion** | Plugin skill `remotion:*` | Edo, Adam | Alternatif mesin utama bila proyek butuh komponen React/`@remotion/three` |
| **faster-whisper** | `tools/transcribe.py` | Vina, Edo | Transkripsi take VO, timestamp kata, QC pengucapan, anchor kata |
| **three.js** | Konektor Three.js + paket `three` / `@remotion/three` | Edo | Shot 3D; pratinjau styleframe 3D |
| **GrowKaz Stickman** | Plugin (`make-2d-video`, `new-video`, `video-styles`, `render-video`, `video-sound`) | Edo, Adam | Peragaan ulang adegan dengan stick figure (pengganti footage) |
| **ElevenLabs** | Konektor (VO) + file dari pengguna (VO & SFX) | Vina, Adam | VO (Denas, Zulfa) dan SFX (paket Starter = komersial) |
| **Sintesis audio (numpy/scipy)** | `tools/sound.py`, `tools/sound_aqp_contoh.py` | Adam | Musik orisinal (komedi / horor) + SFX sintetis tanpa kredit |
| **Plugin desain** | Lihat bagian "Plugin desain" | Edo, Dimas, Adam, Sefti | Moodboard berlisensi, kritik desain, aksesibilitas, teks layar, varian cover |
| *(arsip)* Real-ESRGAN, recolor, make_mascot | `tools/esrgan.py`, `recolor_kit.py`, `recolor_cewek.py`, `make_mascot.py` | — | **Tidak dipakai di produksi.** Hanya bila pengguna sendiri meminta warna/sprite baru |

## Plugin desain (ditambahkan pengguna 2026-11-12)

Plugin pendukung untuk mendesain sesuai kebutuhan tiap film. Tidak menggantikan jalur produksi terbukti; standar hasil tetap `claude/STANDAR-PRODUKSI.md`, dan maskot tetap dari katalog `maskot_kit`.

| Plugin / skill | Agent | Tahap | Dipakai untuk |
|---|---|---|---|
| `image-deep-research:image-deep-research`, `image-deep-research:find-reference-images` | Edo (Sefti untuk konteks setting) | G0–G2 | Moodboard referensi per dunia visual (palet, tekstur, arsitektur, cahaya, era) dari koleksi berlisensi terbuka (Openverse, Wikimedia Commons, Art Institute of Chicago, the Met). **Hanya acuan**, tidak ditempel ke video. Catat judul, URL, dan lisensi tiap gambar di `04_motion/moodboard.md`. Jangan mencari still film, poster, foto aktor, atau desain makhluk/kostum film |
| `image-deep-research:website-contact-sheet` | Edo | G2 | Ukur palet dan tipografi kanal pembanding sebagai referensi gaya; jangan meniru identitas kanal lain |
| `design-council:design-council` | Edo, Dimas | G2, G6 | Kritik styleframe dan cover (hierarki, kesederhanaan, fokus satu subjek) sebelum diajukan ke pengguna; ringkas temuan di gate log |
| `design:design-critique`, `design:accessibility-review` | Dimas, Edo | G2, G6 | Cek hierarki visual, kontras teks ≥ 4,5:1, keterbacaan subtitle dan kartu sumber di layar kecil |
| `design:ux-copy` | Sefti, Adam | G1, G6 | Teks layar pendek: judul hook ≤ 5 kata, label kartu sumber, CTA pilihan bernomor, caption publikasi |
| `image-generation:image-generation` | Edo | G2–G5 | Panduan prompt bila memakai generator gambar (ElevenLabs/Fal/Higgsfield) untuk latar atau elemen pendukung. Wajib cek biaya (`estimate_only`) + persetujuan Dimas sebelum generate. Maskot **tidak** digenerate atau di-recolor (katalog tetap). Tidak meniru karakter, poster, makhluk, kostum, atau pose ikonik film |
| `canva:canva-resize-for-social-media`, `canva:canva-brand-check`, `canva:canva-design-feedback`, `canva:canva-edit-design` | Adam, Dimas | G6 | Varian cover/thumbnail per platform (9:16, 1:1, YouTube 1280×720) dan cek brand terhadap `brand/BRAND.md`. Butuh konektor Canva tersambung; tanpa poster resmi dan tanpa wajah aktor di cover |
| `supabase:*` | — | — | Tidak dipakai di pipeline video |

Hasil plugin dicatat di `status.md` (alat yang dipakai) dan lisensi aset referensi di `04_motion/moodboard.md` / `07_final/rights_log.md` bila ada yang masuk ke video.

## Jalur produksi yang terbukti

1. **Sprite maskot** (Edo): pilih set dari katalog (`claude/PIPELINE-MASKOT.md` §2), lalu `tools/pakai_maskot.py <set> [<set> ...]` (±1 dtk) → `/home/claude/assets/sprites_esr` + `sprites_lip_esr`. **Tidak ada recolor, tidak ada warna baru, tidak ada build ulang.**
2. **VO** (Vina): `tools/transcribe.py` → `tools/build_vo.py` (duo) atau `build_vo_contoh_solo_aqp.py` (solo, normalisasi per baris, jeda dramatis) → `vo_master.wav`, `vo_timing.md`, `lines.json`, file per baris.
3. **Lipsync data** (Edo): `tools/envelope.py` / `envelope_aqp.py` → `05_edit/lines_anim.json`.
4. **Anchor kata** (Edo/Adam): faster-whisper pada tiap file `03_voice/lines/*.wav` → `05_edit/line_words.json`; tabel SPEC (nama → baris, kata, urutan) di build → `05_edit/anchors.json`. Baca laporan; ganti kata yang salah dengar dengan ejaan transkrip.
5. **Engine** (Edo + Adam): duo = `engine_part1_markup.html` + `engine_part2_script.html` + `build.py` (Home Alone); solo = `engine_aqp_contoh.html` + `build_aqp_contoh.py` (A Quiet Place). Salin yang paling mirip, ganti blok dunia & scene. Label pembicara → prefiks sprite: `COWOK`→`cowok`, `CEWEK`→`cewek`, `CEWEK2`→`cewektj`; potong bawah cowok 20%, cewek 14%.
6. **Uji & render** (Adam): `still.js t1,t2,…` untuk still uji; `render.js out.mp4 15 0.5` untuk animatic G4 (contact sheet tiap 6 dtk); `render.js out.mp4 30 1` untuk final. Mux dengan audio pakai ffmpeg.
7. **Audio** (Adam): `sound.py` (komedi) / `sound_aqp_contoh.py` (horor, + SFX ElevenLabs pengguna + hening digital zero) → `music_track.wav`, `sfx_track.wav`, `sfx/cue_list.json`; mix dengan rantai ffmpeg di STANDAR §7.

Struktur folder kerja yang diharapkan skrip (ubah konstanta path di tiap skrip sesuai slug proyek):

```text
/home/claude/maskot_kit/        # hasil ekstrak maskot_kit.zip (tools/ + katalog maskot)
/home/claude/assets/            # sprites_esr/, sprites_lip_esr/ (hasil pakai_maskot.py), poster (kalau ada)
/home/claude/fonts/node_modules/@fontsource/{baloo-2,fredoka}
/home/claude/render/            # engine, build, render.js, still.js, common.css, video.html
/home/claude/projects/<slug>/   # 00_brief … 07_final
```

## Aset maskot vektor (SVG berlayer)

`maskot-cowok-layered.svg` dan `maskot-cewek-layered.svg` **tidak disimpan di Context** (Context menolak SVG). Pengguna menyimpannya di komputer atau Google Drive. SVG tetap pilihan terbaik untuk rig, tapi hanya satu pose; ekspresi tetap dari katalog `maskot_kit`.

## Pembagian peran per alat

### Engine HTML/SVG — mesin utama
- **Edo:** setiap dunia visual adalah `<div class="world">` berisi SVG orisinal; elemen dinamis di layer `#fx` (SVG) dan `#hud` (teks/kartu). Maskot dirender di luar kamera. Helper umum: easing, `mascotA()` (solo) / `mascot()` (duo), `pipShow()`, `speaking()`, `spriteFor()`, `exprAt()` (ekspresi berganti di anchor), subtitle `chunks()`, kamera, whip. `renderAt(t)` murni berbasis waktu.
- **Adam:** timeline = urutan baris VO + offset 0,4 dtk. Subtitle dihitung di engine; posisi per scene (`subTop`). Transisi whip otomatis di batas scene, kecuali scene yang ditandai transisi bercerita.

### Remotion — opsional
- Muat `remotion:remotion-best-practices` lebih dulu. Standar visual dan audio tetap mengikuti STANDAR-PRODUKSI.

### three.js — 3D
- Pratinjau cepat dengan konektor Three.js saat G2. Sekitar satu shot 3D per menit, tidak lebih. Tidak mereplika properti ikonik.

### GrowKaz Stickman — rekap adegan tanpa footage
- Untuk segmen mode C ketika footage tidak dipakai. Stick figure tidak boleh meniru kostum, wajah, logo, atau properti ikonik. Style `seakun`: turunan `emerald`, aksen `#08A081`, aksen kedua `#FFC94A`, latar `#0F1717`. Maskot Seakun **tidak** dibuat dengan engine stickman.

## Urutan pakai per tahap

| Tahap | Alat |
|---|---|
| G0–G1 brief & naskah | (opsional) moodboard awal `image-deep-research` untuk setting; `design:ux-copy` untuk judul hook |
| G2 look development | Moodboard berlisensi (`image-deep-research`) → `pakai_maskot.py` (set katalog) + 3 styleframe HTML/SVG dirender Chrome headless 1080×1920 → kritik `design-council` / `design:design-critique` + `accessibility-review` sebelum diajukan |
| G3 VO | Take dari pengguna (ElevenLabs) atau konektor ElevenLabs → `build_vo*.py` |
| G4 animatic | Anchor kata + engine, `render.js 15 0.5` + mix sementara, contact sheet |
| G5 animasi | Engine penuh + lipsync (strip 8 frame) |
| Fine cut | Engine + `sound*.py` + mix ffmpeg + SRT |
| Render | `render.js 30 1` → mux AAC → MP4 H.264, −14 LUFS |
| G6 paket publikasi | Cover frame 0:01.5 → varian platform & cek brand lewat Canva (bila tersambung); caption lewat `design:ux-copy` |

## Kebutuhan lingkungan (dicek 2026-11-09)

Tersedia di cloud standar: Node 22, ffmpeg, Python 3 (numpy, scipy, PIL), Google Chrome (`/usr/bin/google-chrome`), rsvg-convert.

Perlu dipasang setiap sesi:
- `npm i puppeteer-core` (di folder render) dan `npm i @fontsource/baloo-2 @fontsource/fredoka` (di folder fonts).
- `pip install --break-system-packages faster-whisper` (model `small` terunduh otomatis). Decode audio dengan ffmpeg ke PCM 16 kHz lalu kirim array (PyAV bawaan menolak argumen `metadata_errors`).
- Torch/opencv/ESRGAN **tidak lagi diperlukan** (maskot dari katalog).

Kecepatan: pakai_maskot ±1 dtk; render engine 1080p ±7–12 fps (177 dtk ≈ 6,5 menit); animatic 540×960 15 fps ±2,5 menit. Render dijalankan di background dan dipantau.

Kalau jaringan mati dan paket tidak bisa dipasang: lapor `TERBLOKIR` dan kerjakan tahap yang tidak butuh render (riset, naskah, VO, style guide, storyboard).
