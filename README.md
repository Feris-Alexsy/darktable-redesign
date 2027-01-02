# darktable studio — Modern RAW Workflow UI/UX Redesign

![Status](https://img.shields.io/badge/status-prototype-blue)
![Tech](https://img.shields.io/badge/stack-HTML%20%2B%20TailwindCSS%20%2B%20Vanilla%20JS-orange)
![License](https://img.shields.io/badge/license-MIT-green)

A UI/UX redesign of **darktable** (open-source RAW photo workflow app) with a modern, beginner-friendly, and fast-access approach — while preserving its professional-grade features.

🔗 **Live Demo:** [https://feris-alexsy.github.io/darktable-studio/](https://feris-alexsy.github.io/darktable-studio/)

---

## 🎯 Background & Problem

**darktable** is a very powerful open-source RAW photo editor. However, based on my experience and observation, there are several key issues:

1. **Beginner-unfriendly interface** — too many panels, technical terms, and small icons that confuse new users.
2. **Slow when you need speed** — users who just want to edit quickly end up hunting through menus.
3. **Competitors like Lightroom are more intuitive**, but paid and limited (subscription, storage, closed ecosystem).
4. **Need for a free alternative that still feels premium** — without sacrificing speed and workflow clarity.

---

## 💡 Design Goals

- Simplify the RAW workflow without removing core features.
- Make navigation more intuitive for new users.
- Deliver a Lightroom-like clarity while staying free and open-source friendly.
- Provide quick access to the most-used functions (import, rating, pick/reject, edit, export).

---

## ✨ Results & Solutions

The result is an interactive, **functional** UI/UX prototype (not just a static mockup), including:

- **Lighttable Mode** — photo grid with rating filter, color labels, search, sorting, and quick actions.
- **Darkroom Mode** — editor with live sliders (Exposure, Contrast, Highlights, Temperature, Saturation, Warmth, Vignette), dynamic RGB histogram, and clickable history stack.
- **Before/After Preview** — hold button to view the original photo.
- **Import & Export Modals** — simulated import/export flow with format options.
- **Broken File Handling** — actionable error cards (relink/delete), not just broken icons.
- **Keyboard Shortcuts** — `P` (Pick), `X` (Reject), `1–5` (Rating), `D` (Darkroom), `Esc`.
- **Consistent Design System** — color tokens, Inter typography, uniform components.

---

## 🛠️ Process & AI Collaboration

This project was developed independently with **Gemini** and **DeepSeek** as design and coding assistants. I requested recommendations that fit my needs, then selected, adapted, and refined the most sensible solutions.

**Constraints faced:**
- No design/developer team.
- No paid tools available.
- Limited free-tier AI access.

**How I handled it:**
- Used AI as a *co-pilot* for idea exploration and alternative solutions.
- Learned from each recommendation to understand the *why*, not just the *what*.
- Built alternative solutions executable with limited resources.

---

## 🧰 Tech Stack

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript (state management, interactions, live filters)
- SVG artwork generator (no external image dependencies)

> **Note:** Because it uses Tailwind CDN and Google Fonts, styling requires internet on first load. An offline-ready version can be developed further.

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Feris-Alexsy/darktable-studio.git

   
# darktable studio — Modern RAW Workflow UI/UX Redesign

![Status](https://img.shields.io/badge/status-prototype-blue)
![Tech](https://img.shields.io/badge/stack-HTML%20%2B%20TailwindCSS%20%2B%20Vanilla%20JS-orange)
![License](https://img.shields.io/badge/license-MIT-green)

Redesign antarmuka **darktable** (aplikasi open-source RAW photo workflow) dengan pendekatan UI/UX modern yang lebih ramah pemula, lebih cepat diakses, dan tetap mempertahankan kekuatan fitur profesionalnya.

🔗 **Live Demo:** [https://feris-alexsy.github.io/darktable-studio/](https://feris-alexsy.github.io/darktable-studio/)

---

## 🎯 Latar Belakang & Masalah

**darktable** adalah aplikasi pengolah foto RAW open-source yang sangat powerful. Namun, berdasarkan pengalaman dan pengamatan saya, ada beberapa masalah utama:

1. **Tampilan sulit dipahami pemula** — terlalu banyak panel, istilah teknis, dan ikon kecil yang membingungkan pengguna baru.
2. **Kesulitan saat butuh cepat** — ketika pengguna ingin langsung mengedit, mereka malah harus mencari-cari menu di sana-sini.
3. **Kompetitor seperti Lightroom lebih intuitif**, tetapi berbayar dan terbatas (subscription, storage, ekosistem tertutup).
4. **Kebutuhan akan alternatif gratis yang tetap terasa premium** — tanpa mengorbankan kecepatan dan kejelasan alur kerja.

---

## 💡 Tujuan Desain

- Menyederhanakan alur kerja RAW tanpa menghilangkan fitur inti.
- Membuat navigasi lebih intuitif untuk pengguna baru.
- Menghadirkan pengalaman yang mendekati Lightroom dari segi kejelasan, namun tetap gratis dan open-source friendly.
- Memberi akses cepat ke fungsi yang paling sering dipakai (import, rating, pick/reject, edit, export).

---

## ✨ Hasil & Solusi

Hasilnya adalah prototipe UI/UX interaktif yang **fungsional** (bukan sekadar mockup statis), mencakup:

- **Mode Lighttable** — grid foto dengan filter rating, color label, pencarian, sorting, dan quick action.
- **Mode Darkroom** — editor dengan slider live (Exposure, Contrast, Highlights, Temperature, Saturation, Warmth, Vignette), histogram RGB dinamis, dan history stack yang bisa diklik.
- **Before/After Preview** — tahan tombol untuk melihat foto asli.
- **Import & Export Modal** — simulasi alur impor dan ekspor dengan opsi format.
- **Penanganan File Bermasalah** — kartu error yang actionable (relink/hapus), bukan sekadar ikon rusak.
- **Keyboard Shortcuts** — `P` (Pick), `X` (Reject), `1–5` (Rating), `D` (Darkroom), `Esc`.
- **Design System konsisten** — token warna, tipografi Inter, komponen seragam.

---

## 🛠️ Proses & Kolaborasi AI

Proyek ini dikembangkan secara mandiri dengan bantuan **Gemini** dan **DeepSeek** sebagai asisten desain dan coding. Saya meminta rekomendasi yang sesuai kebutuhan, lalu memilih, menyesuaikan, dan menyempurnakan solusi yang paling masuk akal.

**Keterbatasan yang dihadapi:**
- Tidak ada tim desain/developer.
- Alat berbayar tidak tersedia.
- Akses AI versi gratis yang terbatas.

**Cara saya menyikapinya:**
- Memanfaatkan AI sebagai *co-pilot* untuk eksplorasi ide dan alternatif solusi.
- Belajar dari setiap rekomendasi untuk memahami *why*, bukan hanya *what*.
- Menyusun solusi alternatif yang bisa dieksekusi sendiri dengan sumber daya terbatas.

---

## 🧰 Teknologi

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript (state management, interaksi, filter live)
- SVG artwork generator (tanpa dependensi gambar eksternal)

> **Catatan:** Karena menggunakan Tailwind CDN dan Google Fonts, tampilan membutuhkan koneksi internet saat pertama kali dimuat. Versi offline-ready dapat dikembangkan lebih lanjut.

---

## 🚀 Cara Menjalankan

1. Clone repositori ini:
   ```bash
   git clone https://github.com/Feris-Alexsy/darktable-studio.git
