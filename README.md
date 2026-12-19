![Korzgun](./assets/korzgun-banner.svg)

[![X @korzgun_ai](https://img.shields.io/badge/X-@korzgun__ai-000000?style=flat&logo=x)](https://x.com/korzgun_ai)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/Korzgun/shortform-video-engine/blob/main/LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://github.com/Korzgun/shortform-video-engine)
[![Apple Silicon](https://img.shields.io/badge/Built%20for-Apple%20Silicon%20%26%20FFmpeg-black.svg)](#stack)

**[English](#english) · [Türkçe](#türkçe)**

---

## English

Deterministic **short-form video engine**, zero-bloat Apple Silicon media pipelines, and autonomous developer tools. Built from real production workloads — zero cloud bloat, zero hidden paywalls.

### Short-Form Video Pipeline

```mermaid
flowchart LR
    E["shortform-video-engine\nVoice-First timeline.json\n+ 4K FFmpeg Compositor"] --> A["shortform-audio-kit\n3-Layer Sidechain Mix\n+ CC0 SFX Catalog"]
    A --> G["shortform-video-gates\nResolution & dB Guards\n+ Reels MP4 Transcoder"]
    G --> P["meta-reels-direct\nDirect IG / Trial Reels\n& FB Graph v22+ Publish"]
```

### Open Source

- **[shortform-video-engine](https://github.com/Korzgun/shortform-video-engine)** — **Flagship Video Engine.** Deterministic Voice-First `9:16` renderer (`FFmpeg` + `ffprobe`, zero pip dependencies): `timeline.json` overlap guard, `4K` supersampled Ken Burns motion, 3-layer `-16 LUFS` audio mix, and MP4 compliance verifier.
  ```bash
  git clone https://github.com/Korzgun/shortform-video-engine.git && cd shortform-video-engine && PYTHONPATH=src python3 examples/demo_short.py
  ```
- **[shortform-audio-kit](https://github.com/Korzgun/shortform-audio-kit)** — Zero-dependency FFmpeg 3-layer broadcast audio mixer (VO + sidechain-ducked BGM + beat-synced SFX) and CC0 SFX indexer for short-form vertical video.
- **[shortform-video-gates](https://github.com/Korzgun/shortform-video-gates)** — Pre-render asset resolution guards, A/V loudness verification, and Instagram/Meta Reels MP4 compliance transcoder.
- **[meta-reels-direct](https://github.com/Korzgun/meta-reels-direct)** — Zero-middleware Python library & CLI for publishing local MP4s directly to Instagram Reels (incl. Trial Reels) and Facebook Page Reels via Meta Graph API v22+.

### Focus
- **Voice-First Video Automation** — audio duration drives every frame; zero clipped endings or speech overlap
- **Agent Orchestration** — multi-agent workflows, deterministic quality gates, closed-loop telemetry
- **Local Media Foundry** — Apple Silicon ML inference and programmatic video (`FFmpeg`, `Three.js`, `Remotion`)
- **Minimalist Tooling** — small, sharp, MIT-licensed utilities

### Stack
`Python` · `FFmpeg` · `TypeScript` · `Remotion` · `Apple Silicon ML` · `SQLite`

---

## Türkçe

Deterministik **kısa video üretim motoru**, gereksiz yükten arındırılmış Apple Silicon medya hatları ve otonom geliştirici araçları. Üretim ortamından çıkan gerçek, sıfır bağımlılıklı açık kaynak araçlar.

### Açık Kaynak

- **[shortform-video-engine](https://github.com/Korzgun/shortform-video-engine)** — **Ana Video Motoru.** Harici Python paketi gerektirmeyen **Voice-First** `9:16` dikey video motoru: ses süresine kilitli `timeline.json`, titremesiz `4K` süper örneklemeli Ken Burns kamera hareketi, 3 katmanlı `-16 LUFS` ses miksi ve MP4 doğrulama kapısı.
  ```bash
  git clone https://github.com/Korzgun/shortform-video-engine.git && cd shortform-video-engine && PYTHONPATH=src python3 examples/demo_short.py
  ```
- **[shortform-audio-kit](https://github.com/Korzgun/shortform-audio-kit)** — Dikey kısa videolar için sıfır bağımlılıklı FFmpeg 3 katmanlı yayın ses mikseri (dış ses + sidechain ile kısılan müzik + vuruşa senkron SFX) ve ses efekti indeksleyicisi.
- **[shortform-video-gates](https://github.com/Korzgun/shortform-video-gates)** — Render öncesi görsel çözünürlük kapıları, ses/görüntü (A/V) ses yüksekliği doğrulaması ve Instagram/Meta Reels uyumlu MP4 dönüştürücü.
- **[meta-reels-direct](https://github.com/Korzgun/meta-reels-direct)** — Meta Graph API v22+ üzerinden yerel MP4 dosyalarını aracı sunucu olmadan doğrudan Instagram Reels (Trial Reels dahil) ve Facebook Sayfa Reels olarak yayınlayan Python kütüphanesi ve CLI aracı.

### Odak Alanları
- **Önce Ses (Voice-First) Video Üretimi** — sahne kesimleri sese kilitlenir, söz çakışması ve kesilme yaşanmaz
- **Ajan Orkestrasyonu** — çoklu ajan iş akışları, deterministik kalite kapıları, kapalı döngü telemetri
- **Yerel Medya Stüdyosu** — Apple Silicon ML çıkarımı ve programatik video (`FFmpeg`, `Three.js`, `Remotion`)
- **Minimalist Araçlar** — küçük, keskin ve MIT lisanslı yardımcılar

### Teknoloji Yığını
`Python` · `FFmpeg` · `TypeScript` · `Remotion` · `Apple Silicon ML` · `SQLite`
