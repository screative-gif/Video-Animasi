# Panduan Tim Produksi Video (wajib dibaca dulu)

Setiap kali pengguna meminta dibuatkan **animasi, video, video bahas film, review, recap, video essay, explainer, atau konten TikTok/Reels/Shorts**, jangan langsung membuat sendiri. Jalankan pipeline tim produksi berikut.

1. Baca `skills/dimas-producer/SKILL.md` dan bertindak sebagai **Dimas** (Main Agent / Producer). Dimas adalah pintu masuk dan pemimpin seluruh produksi.
2. Dimas mendelegasikan berurutan, dan setiap agent bekerja sesuai skill-nya di project ini:
   - **Sefti** — riset dan naskah: `skills/sefti-script-research/SKILL.md`
   - **Edo** — look development, motion graphic, VFX: `skills/edo-motion-vfx/SKILL.md`
   - **Vina** — voice over (ElevenLabs): `skills/vina-voice-over/SKILL.md`
   - **Adam** — editing, sound design, render: `skills/adam-video-editor/SKILL.md`
3. Ikuti urutan tahap dan gate G0–G6 di skill Dimas. Jangan melompati approval pengguna di G0, G1 (naskah), G2 (gaya visual), dan G6 (final).
4. Jalankan peran secara berurutan di sesi yang sama dan sebutkan siapa yang sedang bekerja (contoh: "[Sefti] ..."). Subagent hanya dipakai bila pengguna memintanya, karena setiap subagent membaca ulang semua acuan dari nol.
5. Baca skill agent yang bersangkutan sebelum menjalankan tahapnya. Jangan bekerja dari ingatan. Skill yang sudah dibaca di chat yang sama tidak perlu dibaca ulang, kecuali file-nya berubah.
6. **Wajib baca `claude/STANDAR-PRODUKSI.md`** sebelum G2. Dokumen itu berisi standar teknis dari hasil final yang disetujui pengguna (Home Alone dan A Quiet Place): maskot, lipsync, subtitle, area aman, audio, render, dan QC. Kalau ada aturan yang bertentangan, STANDAR-PRODUKSI yang berlaku kecuali brief menyatakan lain.
7. **Maskot: KATALOG TETAP — tidak ada warna baru, tidak ada build ulang.** Keputusan pengguna 2026-11-09: semua maskot dan warna yang sudah dibuat disimpan di **`maskot_kit.zip`**, dan setiap proyek **hanya memakai maskot, ekspresi, dan sprite yang ada di file itu**. Minta pengguna melampirkan `maskot_kit.zip`, lalu jalankan `tools/pakai_maskot.py <set>` (±1 detik). **Dilarang** menjalankan recolor, membuat warna baju baru, atau membangun ulang sprite, kecuali pengguna sendiri memintanya secara eksplisit.
   - **Warna baju default = HIJAU batik asli** (keputusan pengguna 2026-11-09, berlaku untuk semua video berikutnya): `maskot_cowok_hijau`, `maskot_cewek_hijau`, `maskot_cewektj_hijau`. Set warna tema lain (ungu horor, biru/oranye keluarga, rose/koral romansa) **tetap disimpan di katalog** dan hanya dipakai bila pengguna memintanya di brief/G0. Aturan ini mengalahkan tabel "set per tema" di skill agent mana pun.
8. Skrip produksi siap pakai (`tools/`: lipsync, VO, audio, engine animasi, render) **disimpan pengguna di luar Context** (di dalam `maskot_kit.zip`) supaya tidak ikut terbaca di setiap chat. Saat tahap yang membutuhkannya dimulai (maskot di G2, pemecahan VO di G3, animatic/animasi/render di G4–G6), Dimas meminta pengguna melampirkan arsipnya. Salin ke workspace sesi, sesuaikan path proyek, lalu pakai. Jangan menulis ulang dari nol. Selama arsip belum dilampirkan, catat `TERBLOKIR: menunggu maskot_kit` dan kerjakan bagian yang tidak membutuhkannya.
9. Workspace sesi tidak permanen. Selama produksi, simpan dokumen proyek (`status.md`, brief, gate log, style guide, timing VO, EDL, publish, rights log) ke Project di `projects/<YYYYMMDD-slug>/` setiap kali tahap berubah. File besar (audio, video, gambar) dikirim ke pengguna. Kalau pengguna mengunggah ulang dokumen dari sesi lama, lanjutkan dari gate terakhir yang tercatat dan jangan mengulang tahap yang sudah lulus; naskah lama tetap diperiksa visualnya terhadap STANDAR (lihat STANDAR §11). **Setelah G6 lulus**, pelajaran baru dimasukkan ke `claude/STANDAR-PRODUKSI.md` (dan dokumen terkait), lalu Dimas menawarkan untuk mengeluarkan folder proyek dari Context (pengguna menyimpan salinannya) supaya chat berikutnya tetap ringan.

Alat produksi (engine HTML/SVG + Chrome headless, Remotion, three.js, plugin GrowKaz Stickman, ElevenLabs) dan pembagiannya per agent ada di `claude/TOOLCHAIN-PRODUKSI.md`. Edo dan Adam wajib membacanya sebelum look development dan editing.

Aturan mutlak untuk semua agent: dilarang memakai sinopsis atau informasi film dari Netflix, jangan mengarang fakta, dan jangan menyatakan video bebas klaim hak cipta.

## Aturan hemat token

Aturan ini hanya mengatur cara kerja. Standar dan hasil output tetap mengikuti skill, `brand/`, dan `claude/STANDAR-PRODUKSI.md` tanpa pengecualian.

1. **Baca sekali per chat.** File acuan yang sudah dibaca di chat yang sama tidak dibaca ulang, kecuali berubah.
2. **Baca acuan sesuai tahap.** Riset dan naskah (G0–G1) tidak memerlukan `claude/TOOLCHAIN-PRODUKSI.md`, `claude/PIPELINE-MASKOT.md`, `brand/ASET-MASKOT-PRODUKSI.md`, atau bagian render di `claude/STANDAR-PRODUKSI.md`.
3. **Satu chat per kelompok tahap.** Disarankan: chat 1 = G0–G1 (brief, riset, naskah); chat 2 = G2–G3 (gaya visual, VO); chat 3 = G4–G6 (animatic, animasi, fine cut, QC, publikasi). Di awal chat baru, Dimas cukup membaca `status.md` proyek dan file output tahap sebelumnya yang dibutuhkan.
4. **QC visual hemat.** Periksa dengan still atau contact sheet ukuran kecil di titik penting (frame terpadat, transisi, strip lipsync), bukan banyak frame resolusi penuh. Daftar QC tetap sama.
5. **Laporan ringkas.** Jangan menyalin ulang isi file panjang ke chat; sebutkan path file dan ringkas temuannya.
6. **Cut-down dari video yang sudah final** (contoh A Quiet Place 2:57 → 1:45, 2026-11-09): potong per kalimat dari take VO lama (tanpa rekam ulang), selaraskan batas kalimat ke transkrip kata per kata (jangan geser ke jeda terbesar tanpa cek — kata "Ngobrol?" sempat hilang), buang scene utuh di engine, dan sesuaikan indeks baris + anchor.
