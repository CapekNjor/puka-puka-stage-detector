# Puka Puka Stage Detector

> **Sudah digabung!** Detector ini sekarang jadi satu web dengan PukaEngine
> (main + solve + detector) di
> **https://CapekNjor.github.io/puka-puka-engine-web/** — panel 🔍 Stage
> Detector ada di mode ✏️ Susun Papan, di sebelah editor. Web ini tetap
> jalan sebagai versi standalone, tapi versi gabungan yang jadi utama.

Deteksi stage Challenge Puka Puka Fight (hololive Dreams) dari susunan papan.
Buka `index.html` — jalan 100% offline, tanpa upload, tanpa OCR, tanpa server.

Live (GitHub Pages): https://CapekNjor.github.io/puka-puka-stage-detector/

## Cara pakai

1. Buka https://CapekNjor.github.io/puka-puka-stage-detector/ (atau buka
   `index.html` langsung dari file).
2. Susun papan di editor manual: pilih bidak dari palet (biru = kamu,
   merah = lawan), lalu ketuk / tahan-seret di papan.
3. Detector mencocokkan susunan papan ke library Stage 1–50 dan menjawab
   itu stage berapa, lengkap dengan tangan kedua pihak.
4. Kalau ada sel yang salah, ketuk selnya untuk mengganti — kandidat
   terdekat ditampilkan dengan sel yang berbeda di-highlight.

## Fitur

- Editor papan manual dengan palet bidak, drag-painting, undo (Ctrl+Z),
  shortcut angka 1–8, penghitung Leader dan bidak per pihak.
- Library Stage 1–50 yang bisa di-browse / dicari (papan 3×4 dan 4×4).
- Tanpa OCR: tidak ada upload screenshot, tidak ada dependensi eksternal,
  tidak ada data yang keluar dari browser kamu.
- Satu file `index.html` mandiri — download dan buka di mana saja.

## Data

Library Stage 1–50 direkam dari screenshot mode Solo Challenge
(`workspace/puka-puka-stages/stages.json` di repo pembuatnya): tiap stage
ada papan + tangan, diverifikasi 1 Leader per pihak, fingerprint tiap
papan unik.

## Aturan papan

Papan 4 kolom × 3 baris (beberapa stage 4×4). Bidak: Leader, Whale,
Dolphin, Turtle. Kamu maju ke kanan, lawan maju ke kiri.
