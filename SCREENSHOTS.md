# Screenshots — REQUIRED, 3-4 asli

Status 2026-12-02: **BELUM ADA screenshot asli.**
Percobaan headless Chrome di VM ini gagal sebelumnya: `/opt/meta-chromium/chrome`
menolak start dengan error "Hatch WebGL domain policy is required for
browser startup". Playwright tidak terpasang. Jadi TIDAK ada screenshot
palsu / hasil render tiruan di folder ini — jangan buat yang palsu.

## Yang harus diambil (di Chrome desktop)
Buka `game/index.html` di Chrome desktop, mainkan dengan mouse,
ambil 3-4 screenshot PNG asli (1280x800 disarankan). Setiap screenshot
harus menunjukkan, dalam satu layar: beds dengan tanaman di beberapa
tahap tumbuh, watering can di tangan gardener, seed + harvest inventory,
dan season calendar.

1. `01-garden-overview.png` — Layar awal: kalender musim Spring Day 1 di
   atas, seed inventory kiri, 20 bed di tengah dengan sprout / growing /
   mature sekaligus, gardener + watering can dan harvest inventory kanan
2. `02-watering.png` — Saat menyiram: tool Watering Can terpilih, satu bed
   baru disiram (💧 100%), tanaman sprout/growing terlihat
3. `03-harvest.png` — Saat panen: tanaman mature bercahaya (border emas),
   harvest inventory bertambah, coins bertambah
4. `04-season-change.png` — Setelah beberapa Next Day: musim berubah
   (mis. Summer aktif di kalender), tanaman di tahap berbeda, harvest
   inventory sudah terisi beberapa

Setiap screenshot harus menangkap game yang sedang berjalan di browser
desktop, bukan mockup, bukan gambar hasil edit. File-file itu yang
nantinya masuk ke `screenshots/` di commit yang di-submit, karena
check `entry_pictures`: screenshot untuk judging harus yang ada di
`screenshots/` di commit yang di-submit.

## Cara mengambil (Chrome desktop)
- Buka file `game/index.html` (atau serve lokal, lalu buka di Chrome)
- Mainkan: klik seed → klik bed kosong untuk menanam, klik Watering Can
  → klik bed untuk menyiram, klik tanaman mature untuk panen, tombol
  Next Day untuk ganti hari/musim
- Screenshot: Chrome menu / Ctrl+Shift+S / tool screenshot OS,
  simpan dengan nama di atas ke folder ini
- Verifikasi: buka tiap PNG, pastikan beds multi-tahap, watering can,
  kedua inventory, dan kalender musim terlihat jelas
