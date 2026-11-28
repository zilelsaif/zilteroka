# ZilTeroka

**Versi semasa: v0.5.1**

Portal rasmi ringan untuk permainan pendidikan ZilTeroka. Projek ini dibina dengan HTML5, CSS3 dan JavaScript vanilla, tanpa framework, tracking, akaun, pangkalan data atau storan pelayar.

## Struktur

```text
zilteroka/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   └── main.js
└── assets/
    ├── brand/
    ├── games/
    ├── icons/
    └── ui/
```

## Menukar URL game

Semua URL game berada dalam objek `games` di `js/main.js`. Isi nilai `url` bagi setiap game. Jika nilainya kosong, butang “Main Sekarang” kekal dipaparkan tetapi tidak akan meninggalkan halaman.

```js
const games = {
  kedaiMatematik: {
    url: "https://...",
    artworkUrl: "assets/games/kedai-matematik.webp",
    logoUrl: "assets/games/kedai-matematik-logo.webp"
  }
};
```

`artworkUrl` dan `logoUrl` ialah slot untuk aset rasmi. Biarkan nilainya kosong untuk menggunakan placeholder sedia ada. Jika fail tidak dapat dimuatkan, kad kembali kepada simbol dan label placeholder secara automatik. Nisbah visual kad dan seni bina kad tidak perlu diubah apabila aset dimasukkan.

Versi semasa menggunakan aset rasmi tempatan untuk Kedai Matematik, Makmal Cilik dan Detektif Bahasa. Salinan produksi yang dioptimumkan disimpan dalam `assets/games/`; fail sumber asal kekal di projek game masing-masing.

Setiap kad menggunakan satu promotional key art WebP 1600 × 900 dengan logo rasmi sudah digabungkan ke dalam komposisi. `logoEmbedded: true` menghalang layer logo kedua daripada dipaparkan.

## Changelog

### v0.5.1 — Kedai Adik Beta Integration

- Added Kedai Adik as the fifth playable ZilTeroka game.
- Added centralized live launch configuration and accessible game information.
- Added Kedai Adik guidance for parents and teachers.
- Added optimized promotional key art and responsive five-game catalogue layout.

### v0.5.0 — Production & Installability Polish

- Added installable web-app manifest.
- Integrated ZilTeroka app icons, including dedicated maskable variants.
- Added social sharing metadata and preview.
- Added custom Cloudflare Pages 404 experience.
- Improved production metadata.
- Added lightweight connectivity handling.
- Added robots and sitemap support.
- No offline support is claimed; this release does not add a service worker.

### v0.4.3 — Mata Helang Beta & KubiKata Preview

- Moved Mata Helang: Cari Kata to playable games.
- Added Beta / In Development status.
- Added Mata Helang game information and Parent/Teacher guidance.
- Added KubiKata to upcoming games.
- Refreshed game catalogue.

### v0.4.2 — Google Play Availability

- Added Google Play availability for Kedai Matematik.
- Added web / Play Store launch choices.
- Retained centralized game-link configuration.

### v0.4.1 — Brand Icon & Favicon Polish

- Added native SVG ZilTeroka favicon.
- Added 16px and 32px browser icons.
- Added Apple touch icon.
- Prepared 192px and 512px app icons for future PWA support.

### v0.4.0 — Contact Section

- Tambah section Hubungi ZilTeroka dengan dua identiti rasmi.
- Tambah pautan e-mel, Telegram dan Facebook yang jelas dan accessible.
- Tambah profile picture production WebP tempatan untuk ZilTeroka dan Zil-el-Saif.
- Tambah penjelasan privasi bagi komunikasi melalui platform luar.

### v0.3.0 — Parent & Teacher Guidance

- Tambah panduan Ibu Bapa & Guru.
- Objektif dan kemahiran diterangkan untuk setiap game.
- Cadangan penggunaan dan tempoh sesi disediakan.
- Panduan akses, trust dan privasi dikekalkan selaras dengan laman.
- Modal panduan responsif dan accessible menggunakan accordion native.

### v0.2.0

- Pautan pelancaran game aktif kini berfungsi melalui satu konfigurasi pusat.
- Panel maklumat interaktif disediakan untuk setiap game aktif.
- Penambahbaikan aksesibiliti meliputi dialog semantik, kawalan papan kekunci, pengurusan fokus dan penguncian scroll latar.

Alamat e-mel footer masih menggunakan placeholder `hello@example.com` dan perlu diganti sebelum penerbitan.

## Jalankan secara tempatan

Fail boleh dibuka terus dalam pelayar. Untuk server tempatan, jalankan mana-mana static server dari folder ini, contohnya:

```powershell
npx serve .
```

## Aset

Kad game menggunakan placeholder abstrak tempatan. Gantikan dengan aset rasmi WebP atau AVIF apabila tersedia. Elakkan hotlink aset pihak ketiga.

## Deploy ke Cloudflare Pages

1. Push folder projek ini ke repository GitHub `zilteroka`.
2. Di Cloudflare Pages, pilih **Create a project** dan sambungkan repository.
3. Tetapkan production branch kepada `main`.
4. Framework preset: `None`.
5. Build command: kosong.
6. Build output directory: `/`.
7. Deploy. Setiap push seterusnya ke `main` akan mencetuskan deployment automatik.

Cadangan URL produksi: `https://zilteroka.pages.dev`.

## Privasi

Versi ini tidak mengandungi analytics, pixel, iklan, borang pendaftaran, cookies tracking atau `localStorage`.
