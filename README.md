# Anwar Sanusny — Konsultan Pembangunan & Arsitektur

Website portofolio 3D untuk konsultan pembangunan dan arsitektur. Saat halaman di-scroll, sebuah rumah 2 lantai **terbangun sendiri** dari pondasi sampai atap, lalu suasananya berubah dari siang ke senja dengan lampu jendela yang menyala.

**Lihat langsung:** https://anwarsanusny.vercel.app

## Isi website

| Bagian | Isi |
|---|---|
| Hero | Animasi rumah terbangun mengikuti scroll: pondasi, kolom, plat lantai, dinding, atap, taman, kolam, carport |
| Detail 3D | Klik lantai, kolam, atau carport untuk melihat model 3D yang bisa diputar beserta rinciannya |
| Profil | Latar belakang pendidikan: S1 Teknik Sipil dan S1 Ekonomi Manajemen |
| Layanan | Desain arsitektur, visualisasi 3D & BIM, estimasi biaya (RAB), manajemen konstruksi, pengawasan lapangan, perizinan (PBG/SLF) |
| Proyek | Contoh proyek hunian, publik, dan pendidikan |
| Proses | Empat tahap kerja dari konsultasi sampai serah terima |
| Kontak | Ajakan konsultasi |

Rumah contohnya: 2 lantai, 6 kamar, kolam renang, taman, dan carport 2 mobil.

## Cara kerjanya

- **Animasi scroll:** rumah dirender di **Blender (Cycles)** menjadi 160 gambar (`frames/f_001.jpg` sampai `f_160.jpg`). Website menampilkan gambar yang sesuai dengan posisi scroll, jadi hasilnya terlihat seperti video yang realistis tapi tetap ringan (sekitar 7 MB).
- **Model 3D interaktif:** saat pengunjung memilih satu bagian rumah, website beralih ke model 3D langsung memakai **Three.js 0.160** (dimuat dari CDN, tanpa proses build).
- Semua kode ada di satu file `index.html`, tanpa framework atau `npm install`.

## Struktur folder

```
index.html     halaman, gaya (CSS), dan kode 3D (JavaScript)
frames/        160 gambar render untuk animasi scroll
```

## Menjalankan di komputer sendiri

Website perlu dibuka lewat server lokal, bukan dengan klik dua kali file-nya:

```bash
python -m http.server 5173
```

Lalu buka http://localhost:5173

## Publikasi

Website di-hosting gratis di **Vercel**. Untuk mengunggah versi terbaru:

```bash
vercel deploy --prod
```

## Catatan

Data kontak, angka statistik, dan beberapa proyek di halaman masih berupa contoh dan perlu diganti dengan data asli.
