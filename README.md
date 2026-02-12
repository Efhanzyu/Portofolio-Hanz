# Portfolio Website - Parhan

Website portfolio pribadi untuk Parhan, Mahasiswa Informatika Universitas Siliwangi dengan spesialisasi Photography dan Desain Grafis.

## 📁 Struktur Folder

```
portfolio-parhan/
│
├── index.html          # Halaman utama
├── css/
│   └── style.css      # Stylesheet dengan color palette
├── js/
│   └── script.js      # JavaScript interaktif
├── images/            # Folder untuk gambar (kosong, siap diisi)
└── README.md          # Dokumentasi
```

## 🎨 Color Palette

Website ini menggunakan color palette dari Brand Asset yang Anda berikan:

- **Rich Black** (#00072d) - Background utama
- **Dark Green** (#051650) - Background sekunder
- **Bangladesh Green** (#0d2472) - Aksen gradient
- **Caribbean Green** (#123499) - Aksen gradient
- **White** (#5ea0f3) - Teks utama
- **Primary Blue** (#1e5eff) - CTA dan highlight
- **Secondary Blue** (#0040ff) - Tombol sekunder
- **Accent Blue** (#0011cc) - Detail aksen

## ✨ Fitur Website

### 5 Section Utama:

1. **Hero Section**
   - Identitas diri (Nama & Deskripsi)
   - Call-to-action buttons
   - Social media links
   - Animasi scroll down

2. **About Section**
   - Deskripsi lengkap tentang Parhan
   - Statistik achievement (50+ Events, 2+ Years, 100+ Projects)
   - Profil profesional

3. **Skills Section**
   - 4 Skill cards dengan detail:
     * Photography (Event, Portrait, Product, Landscape)
     * Desain Grafis (Photoshop, Illustrator, Figma, Canva)
     * Video Editing (Premiere, After Effects, CapCut)
     * Programming (HTML/CSS, JavaScript, Python, PHP)
   - Progress bar untuk setiap skill
   - Animasi hover yang menarik

4. **Projects Section**
   - 6 Project cards:
     * Dokumentasi Wisuda Unsil 2024
     * Konser Musik Campus Festival
     * Seminar Nasional TI
     * Brand Identity HMIF Unsil
     * Turnamen Olahraga Antar Fakultas
     * Desain Poster Event Competition IT
   - Tag kategori untuk setiap project
   - Hover animation

5. **Contact Section**
   - Contact information cards (Email, Phone, Location, Availability)
   - Form kontak interaktif
   - Validasi form

## 🚀 Fitur Interaktif (JavaScript)

- Navbar scroll effect dengan backdrop blur
- Hamburger menu untuk mobile
- Smooth scrolling
- Active navigation highlight
- Scroll animations (Intersection Observer)
- Skill progress bar animation
- Stats counter animation
- Contact form validation
- Typing effect pada hero title
- Parallax effect
- Cursor trail effect
- Back to top button
- Responsive untuk semua device

## 📱 Responsive Design

Website fully responsive untuk:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (< 768px)

## 🎯 Cara Menggunakan

1. Buka `index.html` di browser
2. Untuk mengedit konten, buka `index.html` dengan text editor
3. Untuk mengedit styling, buka `css/style.css`
4. Untuk mengedit interaksi, buka `js/script.js`

## 📸 Menambahkan Gambar

Untuk menambahkan foto pribadi:
1. Simpan foto di folder `images/`
2. Edit di `index.html` pada section `.about-image`
3. Ganti `<div class="image-placeholder">` dengan:
   ```html
   <img src="images/foto-anda.jpg" alt="Parhan">
   ```

## 🎨 Customization

### Mengubah Warna
Edit di `css/style.css` pada bagian `:root`:
```css
:root {
    --rich-black: #00072d;
    --primary-blue: #1e5eff;
    /* dst... */
}
```

### Mengubah Konten
- **Nama**: Edit di bagian `<h1 class="hero-title">`
- **Deskripsi**: Edit di bagian `<p class="hero-subtitle">`
- **About**: Edit di bagian `.about-text`
- **Skills**: Edit di bagian `.skill-card`
- **Projects**: Edit di bagian `.project-card`

## 📧 Contact Information

Jangan lupa update informasi kontak di:
- Email: `parhan@student.unsil.ac.id`
- Telepon: `+62 812-3456-7890`
- Social media links di Hero dan Footer

## 🌟 Tips

1. Tambahkan foto project asli di folder `images/`
2. Update social media links dengan URL yang benar
3. Ganti placeholder icon dengan foto asli
4. Tambahkan more projects sesuai kebutuhan
5. Test di berbagai device untuk memastikan responsive

## 📝 Lisensi

© 2024 Parhan. All Rights Reserved.

---

**Dibuat dengan ❤️ menggunakan HTML, CSS, dan JavaScript**
