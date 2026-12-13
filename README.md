# Personal Investment (PWA)

Aplikasi investasi pribadi sederhana untuk pemula: catat **setor** dan **tarik**,
lalu lihat keuntunganmu dalam persen per tahun dengan metode **XIRR** dan **TWR**
yang terhitung otomatis. Aplikasi ini adalah PWA, jadi bisa dipasang ke layar
utama HP dan dipakai seperti aplikasi biasa, termasuk saat offline.

## Fitur

- **Home** — nilai portofolio, keuntungan bersih, tombol Setor & Tarik,
  grafik batang return tiap periode, ringkasan, dan transaksi terakhir.
- **Transaksi** — riwayat setor/tarik dengan filter Semua / Setor / Tarik,
  dan hapus transaksi.
- **Statistik** — XIRR % per tahun, TWR % per tahun dan kumulatif,
  tabel rincian tiap sub-periode, dengan penjelasan bahasa sederhana.
- **Pengaturan** — mode terang/gelap, export ke Excel, tombol pasang ke
  layar utama, dan kosongkan data.

## Cara pakai

1. Pertama kali dibuka, aplikasi berisi **data contoh** supaya kamu bisa
   melihat hasilnya. Hapus lewat **Pengaturan → Kosongkan data** sebelum
   memasukkan data aslimu.
2. Setiap kali menambah atau menarik dana, tekan **Setor** atau **Tarik**
   di Home, lalu isi tanggal, nominal, dan **nilai portofolio tepat sebelum
   transaksi itu**. Nilai sebelum transaksi ini penting agar TWR akurat
   (untuk setoran pertama, isinya 0).
3. Perbarui **nilai portofolio saat ini** dan tanggal penilaiannya di
   halaman **Statistik** setiap kali nilai investasimu berubah, supaya
   XIRR dan TWR tetap akurat.

**XIRR** adalah keuntungan uangmu per tahun, memperhitungkan kapan dan
berapa besar kamu setor/tarik. **TWR** adalah kinerja portofoliomu per
tahun, tanpa pengaruh besar-kecilnya setoran — cocok untuk membandingkan
dengan produk atau benchmark lain.

## Pasang ke layar utama HP

### Android (Chrome)

1. Buka alamat website aplikasi ini di Chrome.
2. Ketuk tombol **Pasang ke Layar Utama** di halaman Pengaturan, atau
   ketuk menu **⋮ → Tambahkan ke layar utama / Instal aplikasi**.
3. Ketuk **Instal/Tambah**. Ikon "Investasi" muncul di layar utama.

### iPhone (Safari)

1. Buka alamat website aplikasi ini di Safari.
2. Ketuk tombol **Bagikan** (kotak dengan panah ke atas).
3. Pilih **Tambahkan ke Layar Utama**, lalu ketuk **Tambah**.

## Data kamu

Semua data tersimpan **di browser perangkatmu sendiri** (localStorage),
bukan di server. Artinya:

- Data tidak terkirim ke mana pun dan tidak bisa dilihat orang lain.
- Data di HP dan di laptop tidak saling tersinkron.
- Kalau kamu menghapus data browser / ganti HP, data ikut hilang.
  Gunakan **Pengaturan → Export ke Excel** secara berkala sebagai cadangan.

## Deploy ke GitHub Pages

Repositori ini sudah dilengkapi workflow GitHub Actions
(`.github/workflows/deploy-pages.yml`). Setiap push ke branch `main`
(atau menjalankan workflow manual dari tab **Actions**) akan:

1. Membuat ikon PNG dari `tools/generate-icons.py` (Pillow).
2. Mengaktifkan GitHub Pages bila belum aktif.
3. Mendeploy seluruh isi repositori ke GitHub Pages.

Setelah deploy selesai, alamat website bisa dilihat di tab **Actions**
pada hasil workflow, atau di **Settings → Pages**.

Untuk menjalankan lokal:

```bash
python tools/generate-icons.py   # buat ikon PNG (butuh Pillow)
python -m http.server 8000       # lalu buka http://localhost:8000
```

## Struktur file

| File | Keterangan |
| --- | --- |
| `index.html` | Seluruh aplikasi (HTML + CSS + JS dalam satu file) |
| `manifest.json` | Manifest PWA (nama, ikon, warna tema) |
| `sw.js` | Service worker agar bisa offline |
| `icons/` | Ikon aplikasi (PNG dibuat oleh script, plus `icon.svg`) |
| `tools/generate-icons.py` | Script Pillow untuk menggambar ikon PNG |
| `.github/workflows/deploy-pages.yml` | Workflow deploy GitHub Pages |
