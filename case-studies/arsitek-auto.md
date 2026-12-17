# Arsitek-Auto

> Status: Private Core / Public Case Study
> Source code: not public (proprietary core)

## Problem

Alur kerja arsitektur dan BIM melibatkan banyak langkah berulang: menerjemahkan brief, menyiapkan model, memeriksa kelengkapan, lalu menyusun dokumen proyek. Pekerjaan ini memakan waktu dan rawan tidak konsisten antar proyek.

## Outcome

- Alur kerja dari brief sampai dokumen proyek menjadi satu proses terkoordinasi.
- Pemeriksaan kelengkapan berjalan otomatis di beberapa titik.
- Waktu penyusunan dokumen berkurang dan hasil lebih konsisten.

## What This System Does (High-Level)

- Menerima brief proyek sebagai titik awal.
- Mengoordinasikan beberapa tahap kerja secara berurutan dan paralel.
- Menjaga konsistensi data antar tahap.
- Menyiapkan ringkasan dan dokumen keluaran untuk diperiksa manusia.

## Architecture (Sanitized)

```text
Brief Proyek
     |
     v
Orkestrator Alur Kerja
     |
     +--> Tahap Model dan Data
     |
     +--> Tahap Pemeriksaan Kelengkapan
     |
     v
Paket Dokumen Proyek
```

## What Is Intentionally Private

- logika orkestrasi dan aturan keputusan
- detail integrasi perangkat lunak BIM
- struktur data dan format internal
- konfigurasi, path, dan kredensial

## Notes

Ditampilkan sebagai portfolio dan case study. Implementasi inti tidak dipublikasikan.
