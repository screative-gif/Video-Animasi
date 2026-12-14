# Video-Animasi — Context Tim Produksi Seakun

Repo ini menyimpan **context inti** project claude.ai **CREATIVE SEAKUN**: skill 5 agent AI, panduan dan standar produksi, identitas brand, dan aset acuan maskot. Repo ini tidak menyimpan hasil produksi per chat (brief, naskah, VO, EDL, render).

## Tim agent

| Agent | Peran | Skill |
|---|---|---|
| Dimas | Producer / Main Agent: brief, koordinasi, QC, paket publikasi | `skills/dimas-producer/SKILL.md` |
| Sefti | Script Writer & Film Researcher | `skills/sefti-script-research/SKILL.md` |
| Edo | Motion Graphic, Animation Director & VFX | `skills/edo-motion-vfx/SKILL.md` |
| Vina | Voice Over (ElevenLabs) | `skills/vina-voice-over/SKILL.md` |
| Adam | Video Editor | `skills/adam-video-editor/SKILL.md` |

Alur wajib: Dimas (G0) → Sefti (G1) → Edo look dev (G2) → Vina (G3) → Adam animatic (G4) → Edo animasi (G5) → Adam fine cut → Dimas QC (G6). Persetujuan pengguna di G0, G1, G2, dan G6.

## Struktur repo

```text
README.md                         # file ini
claude/
  PROJECT-INSTRUCTIONS.md         # instruksi project claude.ai (salin ke Project instructions)
  PANDUAN-TIM-PRODUKSI.md         # alur kerja tim + aturan hemat token
  STANDAR-PRODUKSI.md             # standar teknis hasil (ukuran, maskot, subtitle, audio, QC)
  TOOLCHAIN-PRODUKSI.md           # alat produksi per agent & per tahap
  PIPELINE-MASKOT.md              # katalog maskot tetap (maskot_kit) + jalur pakai
skills/<agent>/SKILL.md           # skill tiap agent
brand/
  BRAND.md                        # palet, font, subtitle, layout, bahasa gerak
  TALENT.md                       # maskot Seakun: karakter, ekspresi, formasi
  ASET-MASKOT-PRODUKSI.md         # catatan teknis aset maskot (arsip)
assets/                           # gambar acuan maskot, ekspresi, lipsync, tekstur batik
```

## Yang sengaja tidak disimpan

- `projects/<tanggal-slug>/` — hasil tiap room chat (brief, riset, naskah, VO, edit, publish). Tetap ada di project claude.ai dan diabaikan lewat `.gitignore`.
- `maskot_kit_*.zip` dan file render (MP4/WAV) — terlalu besar; simpan di Drive/komputer.
- `maskot-*-layered.svg` — disimpan pengguna di luar repo.

## Memakai repo ini di project claude.ai

1. Di project, klik **+ → Add from GitHub** lalu pilih `screative-gif/Video-Animasi`.
2. Pilih folder `claude/`, `skills/`, dan `brand/` (dan `assets/` bila perlu gambar acuan).
3. Salin isi `claude/PROJECT-INSTRUCTIONS.md` ke **Project instructions**.

Kalau ada skill atau dokumen inti yang berubah di project, perbarui juga file yang sama di repo ini supaya keduanya tetap sinkron.
