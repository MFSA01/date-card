# 💕 Asking Love - Website Buat Ngajak Ngedate

Website lucu dan interaktif buat ngajak gebetan atau pacar jalan! Ada animasi yang gemes, tombol "No" yang kabur terus, dan alur yang bikin dia gabisa nolak deh! 😆

![Love](https://img.shields.io/badge/Made%20with-Love-ff69b4)
![HTML](https://img.shields.io/badge/HTML-5-orange)
![CSS](https://img.shields.io/badge/CSS-3-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)

## ✨ Fitur-Fitur Keren

### 🎯 Yang Bikin Seru
- **Tombol "No" yang Kabur** - Tombol "No" bakal kabur-kaburan tiap diklik, jadi susah banget nolaknya! Abis 5x coba, tombolnya makin kecil lagi wkwk
- **Alur Bertahap** - Dari nanya sampe planning date-nya lengkap, semua teratur rapih
- **Responsif** - Tampilan tetep imut di HP maupun laptop
- **Animasi Smooth** - Ada hiasan yang melayang-layang, transisi mulus, pokoknya bikin adem liatnya

### 📱 4 Step Utama

1. **Pertanyaan Pembuka** 💝
   - Tempat foto (bisa diganti sama foto lo)
   - Tulisan "Will you go on a date with me?" dengan hiasan lucu
   - Tombol Yes/No yang interaktif

2. **Pilih Tanggal & Waktu** 📅
   - Kalender buat pilih tanggal (cuma bisa tanggal kedepan ya)
   - Pilihan waktu dari pagi sampe malem
   - Tampilannya simpel dan gampang dipake

3. **Mau Makan Apa?** 🍽️
   - Ada 6 pilihan makanan dengan emoji yang estetik:
     - 🍕 Pizza
     - 🍣 Sushi
     - 🍔 Burger
     - 🍝 Pasta
     - ☕ Coffee
     - 🍰 Dessert
   - Layout 3 atas 3 bawah, ada efek hover juga

4. **Konfirmasi Akhir** 💖
   - Pesan romantis: "Be ready, I'm coming to get you!"
   - Animasi confetti emoji love yang jatuh dari atas
   - Ringkasan tanggal, waktu, dan makanan yang dipilih

## 🚀 Cara Pake

Tinggal buka file `index.html` di browser aja - gausah install apa-apa!

## 💻 Teknologi yang Dipake

- **HTML5** - Buat struktur webnya
- **CSS3** - Buat styling yang kece:
  - Flexbox & Grid layout
  - Background gradient yang cakep
  - Animasi smooth
  - Responsif di semua ukuran layar
- **Vanilla JavaScript** - Pure JS tanpa framework:
  - Update tampilan dinamis
  - Algoritma gerakin tombol "No"
  - Handle tanggal dan waktu
  - Bikin efek confetti

## 📦 Instalasi

1. Clone repository ini:
```bash
git clone https://github.com/yourusername/asking-love.git
```

2. Masuk ke folder project:
```bash
cd asking-love
```

3. Buka `index.html` di browser:
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Udah gitu doang! Gausah install dependency macem-macem.

## 🎨 Customisasi

### Ganti Foto
Ganti emoji di foto placeholder (sekitar baris 63):
```html
<div class="photo-placeholder">📸</div>
```

Atau bisa pake foto beneran:
```html
<div class="photo-placeholder">
    <img src="foto-lo.jpg" alt="Foto" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
</div>
```

### Ubah Warna
Skema warna utama pake gradient. Bisa diubah di:
- Background gradient: selector `.body` (baris ~20)
- Warna tombol: selector `.yes-btn` dan `.no-btn`
- Warna tombol makanan: selector `.food-btn`

### Tambahin Pilihan Makanan
Tambahin button di bagian food grid (sekitar baris 169):
```html
<button class="food-btn" onclick="showStep4('Makanan Lo')">
    <span class="food-icon">🍜</span>
    <span>Makanan Lo</span>
</button>
```

### Atur Pilihan Waktu
Edit pilihan di `<select>` bagian time input (sekitar baris 159).

## 📱 Browser yang Support

- ✅ Chrome (paling direkomendasiin)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Opera

Jalan di semua browser modern yang JavaScript-nya aktif.

## 🌟 Rangkuman Fitur

| Fitur | Deskripsi | Status |
|---------|-------------|--------|
| Responsive | Oke di HP & Laptop | ✅ |
| Tombol "No" Animasi | Gerak tiap diklik | ✅ |
| Validasi Tanggal | Cuma bisa pilih tanggal kedepan | ✅ |
| Efek Confetti | Animasi perayaan | ✅ |
| Validasi Form | Semua field harus diisi | ✅ |
| Transisi Smooth | Antar semua step | ✅ |

## 🤝 Kontribusi

Boleh banget kalo mau contribute! Bisa:
- Laporin bug
- Kasih saran fitur baru
- Kirim pull request
- Bantu improve dokumentasi

## 📝 Lisensi

Project ini open source dengan [MIT License](LICENSE).

## 💖 Cocok Buat

- 💑 Ngajak gebetan atau pacar ngedate
- 🎉 Cara kreatif buat ngajak jalan
- 💝 Kejutan Valentine
- 🌹 Gesture romantis
- 😊 Bikin orang tersenyum

## 🎬 Cara Kerjanya

1. Dia liat foto lo dan pertanyaannya
2. Dia coba klik "No" tapi... kejutan! Tombolnya kabur! 😄
3. Akhirnya dia klik "Yes" (soalnya tombolnya bikin penasaran!)
4. Pilih tanggal dan waktu
5. Pilih mau makan apa
6. Konfirmasi romantis dengan animasi confetti
7. Date udah fix! 🎉

## 🔧 Detail Teknis

- **Ukuran File**: < 15KB (ringan banget!)
- **Load Time**: Instan (gada dependency eksternal)
- **Performance**: Animasi smooth 60fps
- **Accessibility**: Struktur HTML yang proper

## 📸 Screenshot

*Tambahin screenshot di sini buat showcase website-nya!*

## ⭐ Dukung Project Ini

Kalo suka sama project ini, kasih ⭐ dong di GitHub!

## 📧 Kontak

Ada pertanyaan atau saran? Langsung aja reach out atau buka issue!

---

Dibuat dengan 💖 dan banyak ☕

**Inget ya**: Cara terbaik buat ngajak orang itu dengan senyuman dan niat yang tulus. Website ini cuma cara kreatif buat cair-cairin suasana aja! Semangat! 🍀
