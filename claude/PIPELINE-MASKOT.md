# PIPELINE MASKOT — katalog tetap, tidak ada warna baru, tidak ada build ulang

**Keputusan pengguna 2026-11-09 (menggantikan aturan 2026-11-08):** *"simpan semua maskot dengan warna yang sudah dibuat. Jadi seluruh project selanjutnya hanya akan memakai maskot, ekspresi dan sprite yang ada di dalam file itu tanpa perlu create warna baju baru dan create semua lagi."*

**Keputusan pengguna 2026-11-09 (lanjutan, A Quiet Place cut-down):** *"untuk semua video berikutnya [baju hijau]. namun warna baju lain jangan dihilangkan ya. hanya hijau menjadi pilihan utama."* → **Default semua maskot = set `_hijau`** (hijau batik asli). Set warna tema tetap di katalog dan dipakai hanya bila pengguna memintanya di brief/G0.

Artinya: setiap proyek **hanya memilih set dari katalog `maskot_kit`** lalu menyalinnya. **Dilarang** menjalankan recolor (`recolor_kit.py`, `recolor_cewek.py`), membuat warna baju baru, atau membangun ulang sprite (`make_mascot.py`, ESRGAN, dll.), kecuali pengguna sendiri memintanya secara eksplisit. Aturan tampil/gerak maskot di `claude/STANDAR-PRODUKSI.md` §2 tetap berlaku.

**Bentuk kit (sejak 2026-11-09): 4 bagian** — `maskot_kit_1of4.zip` (README + tools + cowok hijau + cowok ungu horor), `maskot_kit_2of4.zip` (cowok biru keluarga + cewek hijau), `maskot_kit_3of4.zip` (cewek oranye keluarga + cewek rose romansa), `maskot_kit_4of4.zip` (cewek tanpa jilbab hijau + koral romansa). File tunggal 188 MB gagal dikirim lewat chat ("no longer available"); tiap bagian ±45 MB. Semua "maskot_kit.zip" di dokumen lain berarti keempat bagian ini.

## 1. Jalur wajib (setiap proyek) — ±1 detik
1. Minta pengguna melampirkan **keempat bagian `maskot_kit_1of4.zip` … `4of4.zip`**. Ekstrak semuanya ke `/home/claude/` → satu folder `/home/claude/maskot_kit/` utuh. Dengan default hijau, cukup bagian 1 (tools + cowok hijau), 2 (cewek hijau), dan 4 (cewek tanpa jilbab hijau) sesuai formasi.
2. Pakai set **`_hijau`** untuk setiap maskot yang tampil, kecuali pengguna meminta set tema di brief/G0:
```bash
python3 /home/claude/maskot_kit/tools/pakai_maskot.py maskot_cowok_hijau [maskot_cewek_hijau] [maskot_cewektj_hijau]
python3 /home/claude/maskot_kit/tools/pakai_maskot.py --list
```
   Saat berganti set di sesi yang sama, hapus dulu sprite `<who>_*` lama di `/home/claude/assets/` supaya tidak tercampur.
3. Catat set yang dipakai di brief, `status.md`, dan `04_motion/style_guide.md`. Warna baju tidak diajukan sebagai keputusan baru.
4. QC singkat: buka `contact.png` set tersebut dan cek kontras dengan latar dunia visual. Kalau kurang kontras, **ubah latarnya, bukan warna maskotnya.** (A Quiet Place 1:45: baju hijau di latar ruang sunyi hijau gelap tetap terbaca karena outline gelap + selisih kecerahan.)

## 2. Katalog
| Set | Bagian zip | Maskot | Warna | Asal (disetujui) | Status |
|---|---|---|---|---|---|
| `maskot_cowok_hijau` | 1 | cowok | hijau batik asli `#08A081` | set dasar; A Quiet Place 1:45 (G6 2026-11-09) | **DEFAULT** |
| `maskot_cowok_ungu_horor` | 1 | cowok | baju ungu, celana hijau pinus | A Quiet Place 2:57 (G6 2026-11-08) | opsional (horor) bila diminta |
| `maskot_cowok_biru_keluarga` | 2 | cowok | baju biru langit, celana hijau pinus | Home Alone (G6 2026-11-08) | opsional (keluarga/komedi) bila diminta |
| `maskot_cewek_hijau` | 2 | cewek berjilbab | hijau batik asli, jilbab mint | set dasar | **DEFAULT** |
| `maskot_cewek_oranye_keluarga` | 3 | cewek berjilbab | baju oranye hangat, jilbab krem, rok hijau pinus | Home Alone (G6 2026-11-08) | opsional bila diminta |
| `maskot_cewek_rose_romansa` | 3 | cewek berjilbab | baju rose, jilbab krem, rok hijau pinus | Off Campus (2026-11-09) | opsional bila diminta |
| `maskot_cewektj_hijau` | 4 | cewek tanpa jilbab | hijau batik asli | set dasar | **DEFAULT** |
| `maskot_cewektj_koral_romansa` | 4 | cewek tanpa jilbab | baju koral, rok hijau pinus | Off Campus (2026-11-09) | opsional bila diminta |

- **Default = `_hijau` untuk semua tema.** Set tema tidak dihapus; dipakai hanya atas permintaan pengguna.
- Satu video = satu set per maskot.
- Isi tiap folder: `sprites_esr/<who>_E01..E12.png`, `sprites_lip_esr/<who>_<E>_<A|E|I|O|U|MBP>.png`, `contact.png`. `<who>` = `cowok` | `cewek` | `cewektj`. Label pembicara engine: `COWOK`→`cowok`, `CEWEK`→`cewek`, `CEWEK2`→`cewektj` (cocokkan tanpa membedakan huruf besar/kecil). `render.js` harus memuat ketiga prefiks (`cewek`, `cewektj`, `cowok`).
- Lipsync cowok: E01, E04, E06, E07, E08, E11, E12 (viseme A/E/I/O/U/MBP). Lipsync cewek & cewektj: E01, E02, E06, E07, E08, E09, E11 (viseme A/I/O/U; E→I; MBP tidak dipakai).
- Semua set sudah bersih: tanpa halo/celah putih, putih mata utuh, logo Seakun HD + outline terbaca.

## 3. Tata letak khusus per jenis maskot
- Potong bawah di layar: **cowok 20%** tinggi sprite, **cewek/cewektj 14%** (logo dada cewek lebih rendah; 20% memotong tulisan "seakun").
- Duo cewek + cowok: cewek kiri x 40 tinggi 700, cowok kanan x 575 tinggi 720. Duo dua cewek: kiri x 40, kanan x 575, tinggi 700 (geser ke x 10 / 610 bila tangan E08/E11 menabrak). Solo x 245 tinggi 720. PiP 400×400 kiri bawah. Mode D tinggi ±780.
- Engine duo cewek siap pakai: `engine_oc.html` + `build_oc.py` (Off Campus, paket kerja proyek).

## 4. Arsip (tidak dipakai di produksi)
Skrip `recolor_kit.py`, `recolor_cewek.py`, `make_mascot.py`, `prep_sprites.py`, `fix_holes.py`, `lipsprites*.py`, `esrgan.py`, `clean_sprite.py`, `clean_dir.py`, `logo_overlay.py`, `logo_cewek.py`, `goldviz.py`, dan `mascot_tables.json` tetap disimpan di `tools/` sebagai arsip. Hanya dijalankan bila **pengguna sendiri** meminta warna atau sprite baru. Bila itu terjadi, catatan teknis yang masih berlaku:
- `fix_holes.py` menghapus putih mata/bintang mata pada cewek tanpa jilbab → jangan dipakai untuk varian itu.
- Deteksi logo emas cewek harus dibatasi pita dada (berjilbab 0,55–0,82; tanpa jilbab 0,50–0,80; sat > 0,42).
- `recolor_cewek.py`: tanpa jilbab wajib `--vmax 0.80` (kalau tidak, rok E08 ikut berubah).
- ESRGAN CPU 2 core ±5–12 dtk/sprite.
- Hasil baru wajib lolos QC (§5), ditambahkan ke katalog, lalu kit dikirim ulang ke pengguna (tetap dipecah ≤ ±50 MB per bagian).

## 5. QC (hanya bila katalog berubah atas permintaan pengguna)
- [ ] Contact sheet 12 ekspresi di latar gelap: tidak ada bolong/halo putih, wajah & putih mata utuh, warna tidak bocor ke kulit/rambut/mata/air mata.
- [ ] Zoom 3× tangan & tepi rambut/jilbab: tanpa garis putih atau garis warna dasar.
- [ ] Logo: tulisan "seakun" terbaca; tidak ada sisa logo lama.
- [ ] Strip lipsync: mulut berubah.
