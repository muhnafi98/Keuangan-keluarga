# DompetKeluarga

Pencatat keuangan rumah tangga berbasis web, berbahasa Indonesia, dalam satu file HTML.

## Fitur
- Dashboard: total saldo, pendapatan, pengeluaran, surplus, dan grafik 6 bulan
- Dompet Bank, E-Wallet, dan Tunai, dengan verifikasi/penyesuaian saldo
- Transaksi pemasukan, pengeluaran, dan transfer, termasuk biaya admin
- Budget per kategori, kategori kustom, dan target tabungan bulanan/tahunan
- Backup/restore JSON dan ekspor CSV
- Tampilan responsif untuk HP dan desktop

## Cara menjalankan
Buka `index.html` di browser. Tidak perlu instalasi atau proses build, tetapi perlu internet karena library dimuat dari CDN.

Atau dengan server lokal:

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000.

## Teknologi
HTML, JavaScript, Tailwind CSS, Chart.js, Lucide Icons, dan font Inter (semuanya lewat CDN).

## Data & privasi
Data disimpan di `localStorage` browser pada perangkat Anda dan tidak dikirim ke server oleh kode aplikasi. Menghapus data browser akan menghapus catatan, jadi lakukan **Export JSON** secara berkala.

## Deploy dengan GitHub Pages
Buka **Settings > Pages**, pilih **Deploy from a branch**, lalu `main` dan `/ (root)`.
