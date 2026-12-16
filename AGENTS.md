# AGENTS.md
## Panduan Kerja AI Coding Agent — Mobile POS Offline-First (Flutter)

Dokumen ini berisi aturan, konvensi, dan alur kerja yang wajib diikuti oleh setiap AI agent (seperti Codex, Claude Code, Gemini, atau Cursor) saat berkontribusi pada repositori ini.

---

### 1. Konteks Proyek
* **Tujuan:** Aplikasi kasir (POS) mobile *offline-first* berbasis Flutter.
* **Prioritas Utama:** Stabilitas transaksi offline, integritas data SQLite, dan kemudahan penggunaan di layar kecil.
* **Dokumen Referensi:** Selalu rujuk `PRD.md` untuk kebutuhan bisnis dan `ARCHITECTURE.md` untuk struktur teknis sebelum membuat perubahan besar.

---

### 2. Perintah Penting (Commands)
* **Install dependencies:**
  ```bash
  flutter pub get
  ```
* **Generate Drift / Riverpod code (WAJIB setelah mengubah tabel atau provider):**
  ```bash
  dart run build_runner build --delete-conflicting-outputs
  ```
* **Analisis statis & linting:**
  ```bash
  flutter analyze
  ```
* **Menjalankan unit & widget test:**
  ```bash
  flutter test
  ```

---

### 3. Aturan Wajib (Hard Constraints)
1. **Jangan Pernah Gunakan `double` untuk Uang:** Semua harga, total, bayar, dan kembalian wajib menggunakan `int` (satuan Rupiah).
2. **Offline-First Mutlak:** UI tidak boleh memblokir transaksi kasir hanya karena tidak ada internet. Semua operasi tulis utama masuk ke SQLite terlebih dahulu.
3. **Atomic Checkout:** Penyimpanan transaksi, item transaksi, dan pengurangan stok wajib berada di dalam satu `db.transaction(...)`.
4. **UUID untuk Primary Key:** Jangan gunakan `autoIncrement()` untuk tabel yang akan disinkronisasi ke server (`products`, `transactions`, `transaction_items`). Gunakan `Uuid().v4()`.
5. **Snapshot Data Transaksi:** Saat menyimpan `transaction_items`, selalu salin `productName` dan `unitPrice` saat itu agar perubahan harga di masa depan tidak mengubah nota lama.
6. **Jangan Edit File `.g.dart` Secara Manual:** Selalu gunakan `build_runner`.

---

### 4. Konvensi Kode
* **Arsitektur:** Ikuti struktur *feature-first* (`lib/features/<nama_fitur>/...`).
* **State Management:** Gunakan `flutter_riverpod`. Hindari `setState` untuk state bisnis (keranjang, daftar produk, status printer).
* **Error Handling:** Tangani error hardware (Bluetooth mati, izin kamera ditolak) dan error jaringan dengan pesan ramah pengguna dalam Bahasa Indonesia.
* **Penamaan:**
  * File: `snake_case.dart`
  * Class/Enum: `PascalCase`
  * Variabel/Method: `camelCase`

---

### 5. Checklist Sebelum Menyelesaikan Tugas
Sebelum menandai tugas selesai atau membuat Pull Request, pastikan:
- [ ] `dart run build_runner build --delete-conflicting-outputs` berhasil tanpa error (jika ada perubahan schema/codegen).
- [ ] `flutter analyze` menghasilkan 0 issues.
- [ ] `flutter test` lulus seluruhnya, terutama test untuk kalkulasi keranjang dan transaksi database lokal.
- [ ] Tidak ada API key, token, atau kredensial yang di-hardcode di dalam kode sumber.
