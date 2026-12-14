# Produksi Aset Maskot — catatan kerja Edo

Status (2026-11-09): **semua maskot final tersimpan di katalog tetap `maskot_kit.zip`** — cowok (hijau, ungu horor, biru keluarga), cewek berjilbab (hijau, oranye keluarga, rose romansa), cewek tanpa jilbab (hijau, koral romansa). **Keputusan pengguna 2026-11-09: setiap proyek hanya memakai set yang ada di katalog — tidak ada warna baju baru, tidak ada build ulang** (lihat **`claude/PIPELINE-MASKOT.md`**). Dokumen ini hanya menyimpan catatan aset sumber, tabel teknis (arsip), dan SVG berlayer.

## Aset di Context project

| File di Context | Isi | Catatan QC Edo |
|---|---|---|
| `maskot-cowok.png` | Acuan maskot cowok **HD 1428×2756** (render vektor) | Sumber logo Seakun HD yang ditempel ke semua sprite cowok & cewek |
| `maskot-cewek.png` | Acuan maskot cewek berjilbab | — |
| `ekspresi-cowok.png` | Lembar E01–E12 maskot cowok (1280×720, sel 320×±215; tiap pose ±174×212 px) | Sumber katalog cowok. Logo kecil berhuruf rusak, celah latar (E12), sisa label E08 — sudah dibersihkan di kit |
| `ekspresi-cewek.png` | Lembar E01–E12 maskot cewek berjilbab (1280×720) | Sumber katalog cewek (diproses 2026-11-09). E11 menunjuk ke kiri. **E03 memakai tangan di pipi**: hindari bila film punya pose ikonik serupa |
| `maskot-cewek-tanpa-jilbab.png` | Lembar E01–E12 maskot cewek tanpa jilbab | Sumber katalog cewektj (diproses 2026-11-09). Logo dada tertutup lengan di E09/E10 (memang tidak ada logo) |
| `mulut-lipsync.png` | 8 bentuk mulut (REST, A, E, I, O, U, M/B/P, F/V) kedua maskot | Sumber sprite lipsync |
| `batik-seakun-texture.jpg` | Tekstur batik Seakun | — |

**Temuan umum:** tulisan "seakun" pada logo di gambar AI tidak terbaca. Semua sprite katalog memakai logo HD dari `maskot-cowok.png` (+ outline #14141C); logo lama di-inpaint.

## Jalur produksi sprite

1. **Wajib (per proyek):** pilih set dari katalog → `tools/pakai_maskot.py <set>` (±1 dtk). Lihat PIPELINE-MASKOT §1–2.
2. **Arsip (hanya bila pengguna sendiri meminta warna/sprite baru):** `recolor_kit.py` / `recolor_cewek.py` / `make_mascot.py` + `logo_cewek.py`. Catatan teknis di PIPELINE-MASKOT §4.

Parameter warna set katalog (arsip, untuk referensi):
- Cowok biru langit (Home Alone): hue 0,555, sat ×0,85, val +0,22, rentang tinggi 0,40–0,76.
- Cowok ungu horor (A Quiet Place): hue 0,77, sat ×0,60, val +0,08.
- Cewek berjilbab oranye keluarga (Home Alone): hue 0,065, sat ×1,15, val +0,30; jilbab krem hue 0,10.
- Cewek berjilbab rose romansa (Off Campus): hue 0,95, sat ×0,65, val +0,30; jilbab krem hue 0,10.
- Cewek tanpa jilbab koral romansa (Off Campus): hue 0,025, sat ×0,65, val +0,40, `vmax 0,80`.

### Tabel posisi mulut (piksel sprite hasil potong, sebelum upscale; arsip)

Format `(cx, cy, lebar tutup, tinggi tutup)`:

| Ekspresi | Cewek berjilbab | Cewek tanpa jilbab | Cowok |
|---|---|---|---|
| E01 | (62, 98, 16, 25) | (82, 100, 12, 18) | (90, 115, 30, 20) |
| E02 | (77, 102, 7, 8) | (74, 103, 7, 8) | — |
| E04 | — | — | (104, 112, 11, 6) |
| E06 | (53, 100, 9, 6) | (74, 99, 10, 6) | (75, 114, 11, 6) |
| E07 | (45, 100, 9, 6) | (75, 99, 12, 6) | (96, 110, 12, 7) |
| E08 | (46, 90, 15, 21) | (40, 99, 18, 19) | (96, 107, 28, 22) |
| E09 | (57, 105, 10, 6) | (62, 101, 10, 6) | — |
| E11 | (78, 93, 15, 21) | (75, 94, 13, 17) | (87, 107, 30, 18) |
| E12 | — | — | (87, 107, 30, 18) |

Pusat viseme di `mulut-lipsync.png`: x = 100, 262, 420, 580, 738, 895, 1050, 1190 (REST…F/V); y cowok 211, cewek 497 (dipakai juga untuk cewek tanpa jilbab). Cewek: viseme E → I, M/B/P tidak dipakai.

### Tabel logo & pembersihan (arsip)
Disimpan di `tools/mascot_tables.json`: cowok (`old_logo`, `place`, `erase`), cewek & cewektj (`mouth`, `logos`).

## SVG berlayer untuk rig (dibuat Edo, 2026-11-06)

File: `maskot-cowok-layered.svg` dan `maskot-cewek-layered.svg` (±13 MB, disimpan pengguna). Peta: `peta-layer-cowok.png`, `peta-layer-cewek.png`. Tampilan identik dengan SVG asli (cowok 0 piksel beda; cewek 4 piksel anti-aliasing).

### Maskot cowok (urutan bawah ke atas)
`leher`, `kaki_kiri`, `kaki_kanan`, `tangan_kiri`, `celana`, `badan_jaket` (badan + lengan kiri), `lengan_kanan` (dengan tangan), `kerah`, `celana_garis`, `kepala` → { `rambut_belakang`, `telinga_kanan`, `wajah`, `mulut`, `mata_kanan`, `mata_kiri`, `alis`, `telinga_kiri`, `garis_wajah`, `rambut_depan`, `bayangan_dagu` }

### Maskot cewek berjilbab (urutan bawah ke atas)
`kaki_kiri`, `kaki_kanan`, `tangan_kiri`, `tangan_kanan`, `tubuh` → { `badan_dasar`, `kepala` → { `jilbab_bawah`, `jilbab_atas`, `ciput`, `wajah`, `pipi`, `mulut_isi`, `jilbab_garis`, `alis`, `mulut_garis`, `mata_kiri`, `mata_kanan` }, `badan_motif_garis` }

### Batasan rig
- Lengan cewek tidak terpisah dari badan (hanya tangan). Lengan kiri cowok menyatu dengan `badan_jaket`.
- Mata dan mulut vektor hanya satu bentuk; mata tertutup dan 8 mulut perlu digambar ulang sebagai vektor.
- Motif batik = raster tertanam.
- Cewek tanpa jilbab belum punya SVG.

## Lokasi kerja ElevenLabs
- Flow aset: `Seakun – Aset Maskot (Edo)`, flow_id `EdL8OegPTSa5hdkJ6wgT`. Aset terpilih di node berlabel `FINAL – ...`.
- Character sheet tanpa jilbab: node `5i6IN6k8yBS0wgArj5sq`. Lembar ekspresi tanpa jilbab: node `GQhVAtQRlkc3Q5SXj3yD`.

## Kredit
Total kredit gambar hingga 2026-11-06: **5.510**. Jalur katalog tidak memakai kredit.

## Hanya bila pengguna meminta (tidak dikerjakan otomatis)
1. Lembar ekspresi resolusi tinggi (HD/4K) bila pengguna ingin maskot lebih tajam dari jalur ±174 px (butuh kredit + persetujuan).
2. Vektor mata tertutup dan 8 bentuk mulut untuk jalur SVG.
3. Lengan terpisah untuk gestur besar; varian E03 cewek dengan tangan terangkat terbuka.
4. Warna tema baru di luar katalog.
