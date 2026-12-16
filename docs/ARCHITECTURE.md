# Architecture Documentation
## Mobile POS Offline-First (Flutter)

### 1. Prinsip Arsitektur
Aplikasi ini menggunakan pendekatan **Offline-First** dengan **Feature-First Clean Architecture**:
* **Local-First Source of Truth:** UI selalu membaca data dari database lokal (SQLite/Drift), bukan langsung dari API.
* **Unidirectional Data Flow:** State dikelola secara reaktif menggunakan `flutter_riverpod` dan `Stream` dari Drift.
* **Eventual Consistency:** Perubahan data lokal dikirim ke server melalui pola *Outbox* dengan *Idempotency Key*.

---

### 2. Tech Stack
* **Framework:** Flutter (Dart 3.x)
* **Local Database:** `drift` + `sqlite3_flutter_libs`
* **State Management & DI:** `flutter_riverpod`
* **Networking:** `dio` + `connectivity_plus`
* **Hardware:** `mobile_scanner` (Barcode), `print_bluetooth_thermal` + `esc_pos_utils_plus` (Printer Thermal)
* **Utilities:** `uuid` (v4 untuk primary key), `intl` (format mata uang & tanggal)

---

### 3. Struktur Direktori
```text
lib/
├── main.dart
├── app.dart
├── core/
│   ├── database/
│   │   ├── app_database.dart         # Definisi tabel, migrasi, dan DAO
│   │   └── app_database.g.dart       # Generated code (Drift)
│   ├── network/
│   │   └── dio_client.dart           # Konfigurasi HTTP client & interceptor
│   ├── sync/
│   │   └── sync_service.dart         # Engine sinkronisasi (Push & Pull)
│   ├── printer/
│   │   └── receipt_printer.dart      # Generator ESC/POS & koneksi Bluetooth
│   └── utils/
│       └── currency_formatter.dart
└── features/
    ├── products/
    │   ├── data/                     # Repository produk
    │   ├── domain/                   # Model/Entity
    │   └── presentation/             # Halaman daftar, form, dan scanner
    ├── pos/
    │   ├── data/                     # Repository checkout
    │   ├── domain/                   # Cart state & logic
    │   └── presentation/             # Layar kasir, keranjang, dialog bayar
    └── transactions/
        ├── data/                     # Repository riwayat
        └── presentation/             # Daftar transaksi & detail struk
```

---

### 4. Desain Database Lokal (SQLite / Drift)

#### Tabel Utama
1. **`products`**
   * `id` (TEXT, PK, UUID v4)
   * `sku` (TEXT, nullable)
   * `barcode` (TEXT, nullable, indexed)
   * `name` (TEXT)
   * `price` (INTEGER — Rupiah)
   * `stock` (INTEGER)
   * `updated_at` (DATETIME)
2. **`transactions`**
   * `id` (TEXT, PK, UUID v4 — sekaligus *Idempotency Key*)
   * `total_amount` (INTEGER)
   * `paid_amount` (INTEGER)
   * `change_amount` (INTEGER)
   * `payment_method` (TEXT: `CASH` | `QRIS_STATIC`)
   * `is_synced` (BOOLEAN, default `false`)
   * `created_at` (DATETIME)
3. **`transaction_items`**
   * `id` (TEXT, PK)
   * `transaction_id` (TEXT, FK -> `transactions.id`)
   * `product_id` (TEXT, FK -> `products.id`)
   * `product_name` (TEXT — snapshot nama saat transaksi)
   * `unit_price` (INTEGER — snapshot harga saat transaksi)
   * `qty` (INTEGER)

#### Aturan Transaksi Atomic
Proses *checkout* wajib dijalankan di dalam blok `db.transaction(() async { ... })` yang mencakup:
1. Insert header ke `transactions`.
2. Insert seluruh item ke `transaction_items`.
3. Update pengurangan `stock` pada tabel `products`.

---

### 5. Mekanisme Sinkronisasi (Outbox Pattern)

#### Push (Lokal -> Server)
1. `SyncService` mendengarkan perubahan status jaringan via `connectivity_plus`.
2. Saat perangkat *online*, query seluruh baris di `transactions` dengan `is_synced = false` secara berurutan (`ORDER BY created_at ASC`).
3. Kirim payload ke endpoint `POST /api/transactions/sync` dengan header `Idempotency-Key: <transaction.id>`.
4. Jika server mengembalikan `200 OK` atau `201 Created` (atau `409 Conflict` karena sudah tercatat), ubah `is_synced = true`.
5. Jika gagal (timeout/5xx), hentikan loop dan coba lagi pada siklus berikutnya.

#### Pull (Server -> Lokal)
* Dilakukan secara berkala atau saat *Manual Sync* menggunakan parameter `?updated_since=<last_sync_timestamp>` untuk memperbarui katalog produk tanpa menimpa transaksi lokal yang belum tersinkronisasi.

---

### 6. Integrasi Hardware
* **Barcode Scanner:** Menggunakan `mobile_scanner` untuk membaca EAN-13, UPC, dan Code-128, lalu mencocokkannya dengan kolom `barcode` di SQLite lokal.
* **Thermal Printer:** Menggunakan Bluetooth Classic (SPP) via `print_bluetooth_thermal`. Byte array struk dibangun dengan `esc_pos_utils_plus` agar mendukung lebar kertas 58mm (32 karakter/baris) dan 80mm (48 karakter/baris).
