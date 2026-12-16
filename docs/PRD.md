# Product Requirements Document (PRD)
## Mobile Point of Sale (POS) — Offline-First (Flutter)

### 1. Ringkasan Eksekutif
Aplikasi **Mobile POS Offline-First** ini dirancang untuk pelaku UMKM (ritel, warung, kafe, dan toko kelontong) yang membutuhkan sistem kasir cepat, andal, dan tetap beroperasi penuh tanpa koneksi internet. Seluruh transaksi disimpan secara lokal di perangkat menggunakan SQLite dan disinkronisasi secara otomatis ke server pusat saat koneksi internet tersedia.

---

### 2. Tujuan Produk
1. **Zero Downtime:** Kasir tetap dapat melayani pelanggan, memotong stok, dan mencetak struk meskipun internet mati total.
2. **Kecepatan Transaksi:** Waktu *checkout* rata-rata di bawah 15 detik untuk transaksi standar (tunai/QRIS statis).
3. **Integritas Data:** Tidak ada transaksi ganda (*duplicate*) atau stok minus yang tidak terlacak saat sinkronisasi.
4. **Dukungan Hardware Terjangkau:** Kompatibel dengan printer thermal Bluetooth 58mm/80mm dan pemindai barcode via kamera HP.

---

### 3. Target Pengguna (Personas)
* **Kasir:** Membutuhkan antarmuka sederhana, pencarian/scan produk cepat, kalkulasi kembalian otomatis, dan cetak struk instan.
* **Pemilik Toko (Owner):** Membutuhkan pengelolaan produk/stok, laporan penjualan harian, dan pemantauan status sinkronisasi data.

---

### 4. Fitur Utama (MVP Scope)

#### 4.1. Manajemen Produk & Inventori (Offline)
* Tambah, ubah, dan hapus produk (Nama, SKU, Barcode, Harga Jual, Stok, Kategori).
* Pencarian produk berdasarkan nama, SKU, atau scan barcode kamera.
* Penyesuaian stok (*stock adjustment*) dengan pencatatan riwayat perubahan.

#### 4.2. Layar Kasir (POS & Keranjang)
* Tampilan katalog produk (grid/list) dengan filter kategori.
* Penambahan item ke keranjang via tap atau scan barcode.
* Ubah jumlah (qty), hapus item, dan hitung subtotal otomatis.
* Dukungan pembayaran: **Tunai** (dengan input nominal cepat & hitung kembalian) dan **QRIS Statis**.

#### 4.3. Pencetakan Struk (Thermal Bluetooth)
* Pairing dan penyimpanan printer thermal Bluetooth 58mm/80mm terakhir yang digunakan.
* Cetak struk otomatis setelah *checkout* atau cetak ulang (*reprint*) dari riwayat transaksi.
* Format struk: Nama Toko, Nomor Transaksi, Tanggal/Waktu, Daftar Item, Total, Bayar, Kembalian.

#### 4.4. Riwayat Transaksi & Sinkronisasi
* Daftar riwayat transaksi harian beserta indikator status sinkronisasi (`Synced` / `Pending`).
* Sinkronisasi otomatis di latar belakang (*background/foreground*) saat perangkat kembali *online*.
* Tombol *Manual Sync* untuk memaksa sinkronisasi kapan saja.

---

### 5. Kebutuhan Non-Fungsional
* **Platform:** Android (min SDK 23 / Android 6.0) dan iOS (min iOS 13).
* **Performa:** Cold start aplikasi < 3 detik; penyimpanan transaksi lokal < 200ms.
* **Keandalan:** Menggunakan *atomic database transaction* untuk setiap *checkout*.
* **Mata Uang:** Simpan seluruh nilai uang dalam tipe `integer` (satuan terkecil Rupiah, tanpa floating point) untuk mencegah galat pembulatan.

---

### 6. Di Luar Cakupan MVP (Out of Scope)
* Pembayaran kartu debit/kredit via EDC terintegrasi.
* Pembayaran QRIS dinamis secara *offline*.
* Manajemen multi-cabang dan manajemen shift kasir tingkat lanjut (direncanakan untuk Fase 2).
