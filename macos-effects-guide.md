# macOS Effects untuk Portofolio

Panduan implementasi tiga efek: **Genie (minimize)**, **Close (tombol merah)**, dan **Dock Magnification**. Efek-efek ini sudah diimplementasikan di portofolio menggunakan **CSS murni + Vanilla JS**.

> **Status:** ✅ Semua efek sudah aktif di `style.css` dan `main.js`

---

## 1. Genie Effect (Minimize ke Dock)

### Konsep

Genie asli macOS bekerja seperti ini:

1. Bagian **bawah** window menyempit dulu menuju posisi ikon di Dock.
2. Bagian **atas** menyusul belakangan, jadi bentuk window terlihat seperti corong yang meliuk.
3. Seluruh window berpindah ke koordinat ikon Dock.

### Implementasi (CSS clip-path + keyframes)

Efek genie diimplementasikan dengan CSS `@keyframes` yang menganimasikan `clip-path: polygon()` secara bertahap dari kotak penuh → corong → garis tipis, sekaligus dengan `scale` dan `translateY` ke arah dock.

**Kelas CSS yang dipakai:**
- `.minimizing` — animasi genie minimize (corong ke bawah, 0.65s)
- `.restoring` — animasi genie restore / kebalikannya (0.5s)

```css
/* Keyframes utama */
@keyframes genieMinimize {
  0%   { clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%); transform: scale(1); }
  40%  { clip-path: polygon(5% 0%, 95% 0%, 65% 100%, 35% 100%); transform: scale(0.7) translateY(25vh); }
  75%  { clip-path: polygon(20% 0%, 80% 0%, 55% 100%, 45% 100%); transform: scale(0.3) translateY(50vh); }
  100% { clip-path: polygon(44% 0%, 56% 0%, 52% 100%, 48% 100%); transform: scale(0.08) translateY(65vh); }
}
```

**Alur JS:**
1. Tombol kuning diklik → tambah class `minimizing`
2. Setelah `animationend` → sembunyikan window, tandai `data-was-minimized="true"`
3. Saat ikon dock diklik untuk restore → tambah class `restoring` (genie terbalik)

**Tips:**
- `transform-origin: 50% 100%` supaya penyusutan terasa menarik ke bawah
- `pointer-events: none` selama animasi berjalan
- `will-change: transform, clip-path, opacity` untuk performa

### Referensi: Level B — Genie "asli" dengan strip (GSAP)

**Ide:** duplikat konten window jadi `N` strip horizontal (misal 40 strip). Tiap strip digeser horizontal sesuai kurva easing yang berbeda berdasarkan posisinya.

Rumus per strip `i` (dengan `t = i / N`, `p` = progress animasi 0 sampai 1):

```text
// strip bawah (t mendekati 1) bergerak duluan, strip atas menyusul
localP   = clamp((p - (1 - t) * delay) / (1 - delay), 0, 1)
eased    = easeInOutCubic(localP)

// geser ke arah x ikon Dock
offsetX  = (dockX - stripCenterX) * eased
// lebar menyempit mengikuti kurva
scaleX   = 1 - (1 - minWidthRatio) * eased
// turun ke Dock
offsetY  = (dockY - stripY) * eased
```

**Alur kerja:** saat minimize, sembunyikan window asli, tampilkan wrapper berisi strip, jalankan timeline, lalu sembunyikan wrapper di akhir. Cloning DOM berat, jadi **sangat disarankan** screenshot window ke `<canvas>` (misalnya pakai `html-to-image`) lalu pecah canvas-nya, bukan clone DOM.

---

## 2. Close Effect (Tombol Merah)

### Implementasi (CSS murni — sudah aktif)

Beda dengan minimize: tidak ada liukan, cuma **fade out cepat + scale down tipis**. Saat dibuka, kebalikannya (scale naik dari ~0.92 ke 1 dengan fade in).

**Kelas CSS yang dipakai:**
- `.closing` — fade out + scale(0.92), 0.22s
- `.opening` — fade in + scale(0.92 → 1), 0.28s

```css
.window.closing {
  animation: windowClose 0.22s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes windowClose {
  0%   { opacity: 1; transform: scale(1); }
  100% { opacity: 0; transform: scale(0.92); }
}

.window.opening {
  animation: windowOpen 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes windowOpen {
  0%   { opacity: 0; transform: scale(0.92); }
  100% { opacity: 1; transform: scale(1); }
}
```

**Alur JS:**
1. Tombol merah diklik → tambah class `closing`
2. Tunggu `animationend` → `display: none`, hapus class `closing`
3. Saat dibuka kembali dari dock → tambah class `opening` (jika bukan restore dari minimize)

> **Catatan penting:** Gunakan event `animationend` (bukan `setTimeout`) supaya timing selalu tepat bahkan di perangkat lambat.

---

## 3. Dock Magnification (Fisheye)

### Konsep

Skala tiap ikon ditentukan oleh **jarak horizontal kursor ke tengah ikon**. Makin dekat, makin besar. Ikon tetangga ikut membesar dengan skala bertahap, jadi muncul efek gelombang.

### Implementasi (Vanilla JS — sudah aktif)

Menggunakan **cosine falloff** untuk kurva yang halus dan natural:

```js
// Konstanta yang bisa dituning
const BASE_SCALE = 1;      // skala normal
const MAX_SCALE = 1.55;    // skala maksimum saat tepat di bawah kursor
const MAX_Y = -12;         // angkat ke atas (px)
const RANGE = 150;         // radius pengaruh kursor (px)

// Per-icon di setiap mousemove event
const dist = Math.abs(cursorX - iconCenterX);
const t = Math.max(0, 1 - dist / RANGE);
const eased = (1 - Math.cos(t * Math.PI)) / 2;  // cosine falloff

const scale = BASE_SCALE + (MAX_SCALE - BASE_SCALE) * eased;
const yShift = MAX_Y * eased;

// Set CSS custom property
item.style.setProperty('--dock-scale', scale);
item.style.setProperty('--dock-y', yShift + 'px');
```

**CSS yang mengkonsumsi variabel:**

```css
.dock-item .dock-item-icon {
  transform: scale(var(--dock-scale)) translateY(var(--dock-y));
  transition: transform 180ms cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

**Keunggulan vs class-based:**
- **Kontinu** — bukan langkah diskrit (mag-1, mag-2), tapi kurva halus
- **Responsif** — mengikuti posisi kursor secara real-time
- **Performa baik** — hanya menganimasikan `transform`

### Tuning

| Parameter | Efek |
|---|---|
| `RANGE` lebih besar | Gelombang lebih lebar, lebih banyak tetangga ikut membesar |
| `MAX_SCALE` lebih besar | Ikon utama lebih menonjol |
| `MAX_Y` lebih negatif | Ikon terangkat lebih tinggi |
| CSS `transition` lebih pendek | Respons lebih snappy |

### Opsi Alternatif: CSS murni dengan `:has()`

Paling ringan, tapi tidak sehalus versi JS (hanya langkah diskrit, bukan gelombang kontinu).

```css
.dock-icon:hover { transform: scale(1.7); }
.dock-icon:has(+ .dock-icon:hover),
.dock-icon:hover + .dock-icon { transform: scale(1.4); }
.dock-icon:has(+ .dock-icon + .dock-icon:hover),
.dock-icon:hover + .dock-icon + .dock-icon { transform: scale(1.15); }
```

---

## 4. Checklist Kualitas

- ✅ **Performa:** animasikan hanya `transform`, `opacity`, dan `clip-path`. Hindari animasi `top/left`. Pakai `will-change` seperlunya, jangan di semua elemen.
- ✅ **`backdrop-filter` mahal:** jangan animasikan elemen yang memakai `backdrop-filter` besar secara terus-menerus. Kalau patah-patah, matikan blur sementara selama animasi minimize.
- ✅ **Aksesibilitas:** hormati preferensi pengguna.

  ```css
  @media (prefers-reduced-motion: reduce) {
    * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
  }
  ```

- ✅ **Touch device:** Dock Magnification berbasis hover dinonaktifkan di layar sentuh (`window.innerWidth <= 768`).
- **Safari:** `clip-path` animasi dan `backdrop-filter` kadang butuh prefix `-webkit-`. Tes di Safari.
- **Z-index & overflow:** pastikan container Dock tidak `overflow: hidden` supaya ikon yang membesar tidak terpotong.

---

## 5. Ringkasan File yang Dimodifikasi

| File | Efek yang Ditambahkan |
|---|---|
| `style.css` | Genie minimize/restore keyframes, Close effect keyframes, Opening animation, Dock fisheye CSS custom properties |
| `main.js` | Close handler (`animationend`), Genie minimize/restore handler, Distance-based dock fisheye (`mousemove` + cosine falloff) |

> **Konten web portfolio (HTML, data, layout) tidak diubah.** Perubahan hanya di layer animasi dan interaksi.

---

## 6. Referensi untuk Dilihat

Cari dengan kata kunci berikut:

- `React macOS Dock Framer Motion`
- `Magic UI Dock` (komponen Dock siap pakai berbasis Framer Motion)
- `macOS genie effect CSS` / `genie effect javascript`
- `html-to-image` (untuk teknik screenshot window sebelum dipecah jadi strip)

---

## Urutan Pengerjaan ✅

1. ~~Dock Magnification (fisheye distance-based)~~ — ✅ Selesai
2. ~~Close effect (fade + scale)~~ — ✅ Selesai
3. ~~Genie Level A (clip-path + restore)~~ — ✅ Selesai
4. Genie Level B (strip) — Opsional, hanya kalau Level A masih kurang mirip.
