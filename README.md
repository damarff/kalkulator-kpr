# Kalkulator KPR

Simulasi cicilan rumah (KPR) gratis, langsung di browser — tanpa server, tanpa
data yang keluar dari perangkatmu.

**Demo:** https://damarff.github.io/kalkulator-kpr/

![Tampilan Kalkulator KPR](screenshot.png)

## Yang bisa dihitung

- **Cicilan per bulan, dua fase:** bunga fixed selama masa fixed (1/2/3/5 tahun),
  lalu cicilan dihitung ulang dengan bunga floating sampai tenor habis.
- **Dana awal yang perlu disiapkan:** uang muka (DP) + BPHTB + provisi bank +
  notaris/AJB + biaya admin.
- **Rasio cicilan terhadap gaji** (opsional) — ada peringatan kalau cicilan
  melewati 30% gaji.
- **Total bunga dan total yang dibayar** selama tenor, plus cincin
  perbandingan pokok vs bunga.
- **Tabel angsuran per tahun** — cicilan, pokok, bunga, dan sisa pinjaman.
- **Bagikan simulasi lewat tautan** — semua input tersimpan di URL, jadi
  hasil yang sama bisa dibuka lagi atau dikirim ke orang lain.

## Rumus

- Pokok pinjaman = harga properti − uang muka.
- Cicilan bulanan (anuitas): `P·r·(1+r)^n / ((1+r)^n − 1)`, `r` = bunga/12.
- Bunga fixed dipakai selama masa fixed, lalu cicilan dihitung ulang dengan
  bunga floating dan sisa tenor.
- BPHTB = 5% × (harga − NPOPTKP Rp80 jt). Provisi 1% dari pokok. Notaris,
  AJB & balik nama estimasi 1% dari harga. Admin estimasi Rp750 rb.

Semua angka di sini estimasi untuk perencanaan, bukan penawaran bank.

## Teknologi

Satu file `index.html` (HTML + CSS + JavaScript murni), tanpa build step dan
tanpa dependensi. Font Poppins self-hosted (`assets/fonts/`, lisensi OFL).
Desain monokrom hitam-putih.

## Cara pakai

Buka `index.html` di browser, atau kunjungi demonya di atas.

## File

- `index.html` — seluruh aplikasi (satu file).
- `assets/fonts/poppins-*.woff2` — Poppins 500/600/700/800 (OFL, self-hosted).
- `screenshot.png` — tangkapan layar tampilan kalkulator.
