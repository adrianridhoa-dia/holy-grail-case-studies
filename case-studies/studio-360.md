# Studio 360

> Status: Private Core / Public Case Study
> Source code: not public (proprietary core)

## Problem

Membuat video walkthrough arsitektur 360 derajat biasanya butuh beberapa alat terpisah. Kamera diatur manual, render panjang mudah gagal karena memori browser penuh, dan hasil antar proyek sulit dijaga konsisten. Waktu produksi juga bertambah setiap kali ada revisi sudut pandang.

## Outcome

- Satu studio web untuk mengubah panorama 360 derajat menjadi video walkthrough.
- Kamera bisa diatur bebas dengan keyframe: arah pandang, kemiringan, sudut pandang, dan posisi.
- Render berjalan bertahap per frame, jadi memori browser tetap rendah walau video panjang.
- Hasil render konsisten: setiap frame mengikuti waktu yang sudah ditentukan, tanpa frame hilang.
- Pengaturan proyek bisa disimpan dan dimuat ulang tanpa mengulang dari awal.

## What This System Does (High-Level)

- Memuat gambar panorama 360 derajat sebagai bahan awal.
- Menyusun lintasan kamera lewat timeline dan preset gerakan arsitektur.
- Menampilkan pratinjau langsung di browser dengan kontrol kamera penuh.
- Merender frame satu per satu secara bertahap, lalu merakitnya menjadi video.
- Menyimpan dan memuat kembali berkas proyek yang ringan.
- Menyediakan galeri hasil dan pemutar video di dalam studio.

## Architecture (Sanitized)

```text
Panorama 360
     |
     v
Studio 360 (proyeksi, lintasan kamera, timeline)
     |
     +--> Pratinjau langsung di browser
     |
     +--> Render per frame (bertahap)
              |
              v
        Perakitan video
              |
              v
        Video walkthrough 360

Berkas proyek <--> Studio 360
```

## Demo

![Snapshot Studio 360](../assets/studio-360-demo.jpg)

![Pratinjau gerak Studio 360](../assets/studio-360-demo.gif)

- Snapshot: satu frame hasil render interior 360 derajat (1920x1080).
- GIF: pratinjau gerakan kamera 6 detik dari video walkthrough.
- Video lengkap tidak disertakan di repo ini.

## What Is Intentionally Private

- rumus proyeksi dan logika grafis inti
- algoritma interpolasi kamera dan aturan gerakan
- metode penyusunan prompt dan preset internal
- detail pipeline render, konfigurasi mesin, path, dan kredensial

## Notes

Ditampilkan sebagai portfolio dan case study. Implementasi inti tidak dipublikasikan.
