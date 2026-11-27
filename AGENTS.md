# POS Web Application Execution Guide (VMD POS)

Dokumen ini adalah spesifikasi eksekusi untuk **AI Coding Agent** dalam membangun aplikasi *Point of Sale* (POS) web modern dengan peningkatan fitur operasional tingkat lanjut (*offline-first*, *multi-tier pricing*, *split payment*, *hold order*, *shift reconciliation*, dan *keyboard/touch-friendly UX*).

---

## 1. Tech Stack & Arsitektur Wajib

- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, Zustand (state keranjang & UI), Dexie.js (IndexedDB untuk penyimpanan & antrean *offline-first*).
- **Backend:** Golang (Go 1.22+), Fiber v2 (HTTP framework), `github.com/jackc/pgx/v5` (driver PostgreSQL), `github.com/google/uuid`.
- **Database:** PostgreSQL 15+ dengan ekstensi `pgcrypto` / `uuid-ossp`.
- **Arsitektur Folder:**
  ```text
  pos-advanced/
  ├── AGENTS.md
  ├── docker-compose.yml
  ├── backend-go/
  │   ├── cmd/api/main.go
  │   ├── internal/
  │   │   ├── config/
  │   │   ├── database/
  │   │   ├── handlers/
  │   │   ├── middleware/
  │   │   ├── models/
  │   │   └── services/
  │   ├── migrations/
  │   │   └── 001_init_pos_schema.sql
  │   ├── go.mod
  │   └── .env.example
  └── frontend-next/
      ├── src/
      │   ├── app/
      │   │   ├── (backoffice)/
      │   │   └── pos/
      │   ├── components/
      │   │   └── pos/
      │   ├── lib/
      │   │   ├── api.ts
      │   │   ├── db-offline.ts
      │   │   ├── printer.ts
      │   │   └── pricing.ts
      │   └── store/
      │       └── useCartStore.ts
      ├── package.json
      └── .env.example
  ```

---

## 2. Aturan Eksekusi untuk Agent AI

1. **Urutan Pengerjaan (Jangan Lompat Tahap):**
   - **Fase 1:** Siapkan `docker-compose.yml` (PostgreSQL) dan `backend-go/migrations/001_init_pos_schema.sql`.
   - **Fase 2:** Bangun *Backend Golang* (koneksi DB, migrasi, auth/PIN guard, endpoints produk, shift, dan *batch sync* transaksi).
   - **Fase 3:** Bangun *Frontend Next.js* (`db-offline.ts`, `pricing.ts`, `useCartStore.ts`, layar `/pos` *split-screen*, dan *sync worker*).
   - **Fase 4:** Integrasi *end-to-end*, *seed data* contoh UMKM Indonesia (Rupiah `IDR`, produk, varian, harga grosir), dan *unit/integration tests*.
2. **Integritas Data Keuangan & Stok:**
   - Gunakan `NUMERIC(15,2)` / `NUMERIC(12,2)` di PostgreSQL—jangan gunakan `float` untuk uang atau stok.
   - Setiap pemotongan stok, pencatatan transaksi, pembayaran (*split payment*), dan perubahan kas shift di *backend* WAJIB berjalan di dalam **DB Transaction (`BEGIN ... COMMIT / ROLLBACK`)**.
   - Gunakan `id` (`UUIDv4`) yang dibuat di *client* saat transaksi terjadi agar *offline sync* bersifat *idempotent* (`ON CONFLICT (id) DO NOTHING` atau cek status transaksi).
3. **Standar UI & UX:**
   - Gunakan Bahasa Indonesia yang natural dan ringkas pada label antarmuka kasir.
   - Format mata uang default: **Rupiah (`Rp 15.000`)**.
   - Pastikan tombol aksi utama di layar kasir nyaman disentuh di layar tablet (`min-h-[48px]`) sekaligus mendukung *keyboard shortcuts*.

---

## 3. Skema Database PostgreSQL (`001_init_pos_schema.sql`)

Agent AI harus membuat file migrasi ini dan menjalankannya saat *startup* atau via skrip migrasi:

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- 1. Toko & Pengguna
CREATE TABLE IF NOT EXISTS stores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(150) NOT NULL,
    address TEXT,
    phone VARCHAR(30),
    tax_percentage NUMERIC(5,2) NOT NULL DEFAULT 0,
    receipt_footer TEXT DEFAULT 'Terima kasih atas kunjungan Anda',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    pin_code VARCHAR(6),
    role VARCHAR(20) NOT NULL CHECK (role IN ('owner', 'supervisor', 'cashier')),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Katalog Produk, Varian & Harga Bertingkat (Grosir)
CREATE TABLE IF NOT EXISTS categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    sort_order INT NOT NULL DEFAULT 0
);

CREATE TABLE IF NOT EXISTS products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
    category_id UUID REFERENCES categories(id) ON DELETE SET NULL,
    name VARCHAR(150) NOT NULL,
    sku VARCHAR(60),
    barcode VARCHAR(100),
    has_variants BOOLEAN NOT NULL DEFAULT FALSE,
    track_stock BOOLEAN NOT NULL DEFAULT TRUE,
    image_url TEXT,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS product_variants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    sku VARCHAR(60),
    barcode VARCHAR(100),
    cost_price NUMERIC(15,2) NOT NULL DEFAULT 0,
    sell_price NUMERIC(15,2) NOT NULL DEFAULT 0,
    stock_qty NUMERIC(12,2) NOT NULL DEFAULT 0,
    min_stock_alert NUMERIC(12,2) NOT NULL DEFAULT 5
);

CREATE TABLE IF NOT EXISTS price_tiers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    variant_id UUID NOT NULL REFERENCES product_variants(id) ON DELETE CASCADE,
    min_qty NUMERIC(12,2) NOT NULL,
    unit_price NUMERIC(15,2) NOT NULL
);

-- 3. Shift Kasir & Arus Kas Laci (Cash Drawer)
CREATE TABLE IF NOT EXISTS cashier_shifts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    store_id UUID NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id),
    opened_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    closed_at TIMESTAMPTZ,
    opening_cash NUMERIC(15,2) NOT NULL DEFAULT 0,
    expected_cash NUMERIC(15,2) NOT NULL DEFAULT 0,
    actual_cash NUMERIC(15,2),
    cash_difference NUMERIC(15,2),
    status VARCHAR(20) NOT NULL CHECK (status IN ('open', 'closed')) DEFAULT 'open',
    notes TEXT
);

CREATE TABLE IF NOT EXISTS cash_movements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    shift_id UUID NOT NULL REFERENCES cashier_shifts(id) ON DELETE CASCADE,
    type VARCHAR(10) NOT NULL CHECK (type IN ('in', 'out')),
    amount NUMERIC(15,2) NOT NULL,
    reason VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Transaksi, Item, Pembayaran (Split) & Audit Void
CREATE TABLE IF NOT EXISTS transactions (
    id UUID PRIMARY KEY,
    store_id UUID NOT NULL REFERENCES stores(id),
    shift_id UUID REFERENCES cashier_shifts(id),
    cashier_id UUID NOT NULL REFERENCES users(id),
    invoice_number VARCHAR(60) UNIQUE NOT NULL,
    customer_type VARCHAR(20) NOT NULL DEFAULT 'regular', -- 'regular' | 'reseller' | 'member'
    subtotal NUMERIC(15,2) NOT NULL DEFAULT 0,
    discount_amount NUMERIC(15,2) NOT NULL DEFAULT 0,
    tax_amount NUMERIC(15,2) NOT NULL DEFAULT 0,
    grand_total NUMERIC(15,2) NOT NULL DEFAULT 0,
    status VARCHAR(20) NOT NULL CHECK (status IN ('completed', 'held', 'voided')) DEFAULT 'completed',
    void_reason TEXT,
    voided_by UUID REFERENCES users(id),
    synced_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS transaction_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id UUID NOT NULL REFERENCES transactions(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL REFERENCES product_variants(id),
    product_name_snapshot VARCHAR(200) NOT NULL,
    qty NUMERIC(12,2) NOT NULL,
    cost_price_snapshot NUMERIC(15,2) NOT NULL DEFAULT 0,
    unit_price NUMERIC(15,2) NOT NULL,
    discount_amount NUMERIC(15,2) NOT NULL DEFAULT 0,
    subtotal NUMERIC(15,2) NOT NULL,
    note VARCHAR(255)
);

CREATE TABLE IF NOT EXISTS transaction_payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id UUID NOT NULL REFERENCES transactions(id) ON DELETE CASCADE,
    payment_method VARCHAR(30) NOT NULL CHECK (payment_method IN ('cash', 'qris', 'transfer', 'debit')),
    amount NUMERIC(15,2) NOT NULL,
    reference_number VARCHAR(100)
);

CREATE INDEX IF NOT EXISTS idx_products_store_active ON products(store_id, is_active);
CREATE INDEX IF NOT EXISTS idx_variants_barcode ON product_variants(barcode);
CREATE INDEX IF NOT EXISTS idx_transactions_store_created ON transactions(store_id, created_at DESC);
CREATE INDEX IF NOT EXISTS idx_transactions_shift ON transactions(shift_id);
```

---

## 4. Kontrak API Backend Golang

Buat REST API dengan prefix `/api/v1` (dan *middleware* CORS + JWT/Bearer Auth + verifikasi PIN supervisor untuk aksi sensitif seperti `void`):

- `GET /health` — Cek status server & koneksi PostgreSQL.
- `POST /api/v1/auth/login` — Login user (`email`, `password`), mengembalikan token & profil user/toko.
- `POST /api/v1/auth/verify-pin` — Validasi `pin_code` untuk `supervisor` atau `owner` (dipakai saat *void* atau diskon besar).
- `GET /api/v1/catalog` — Mengambil `categories`, `products`, `product_variants`, dan `price_tiers` untuk toko aktif (mendukung *query* `?updated_after=` untuk sinkronisasi hemat *bandwidth*).
- `POST /api/v1/products` & `PATCH /api/v1/variants/:id/stock` — CRUD produk, varian, harga bertingkat, dan penyesuaian stok.
- `POST /api/v1/shifts/open` — Membuka shift baru dengan `opening_cash`.
- `POST /api/v1/shifts/:id/cash-movements` — Mencatat kas masuk/keluar (`in`/`out`) selama shift berjalan.
- `POST /api/v1/shifts/:id/close` — Menutup shift: menghitung `expected_cash = opening_cash + cash_sales + cash_in - cash_out`, menyimpan `actual_cash` dan `cash_difference`.
- `POST /api/v1/transactions/sync` — Menerima *array* transaksi (`transactions[]` beserta `items[]` dan `payments[]`):
  - Untuk transaksi `completed`: memotong `product_variants.stock_qty` (jika `products.track_stock = true`), memperbarui `expected_cash` shift jika ada pembayaran `cash`, dan menyimpan transaksi secara *idempotent*.
  - Untuk transaksi `held`: menyimpan status *hold order* tanpa memotong stok permanen (atau menandai reservasi sesuai kebijakan yang didokumentasikan).
- `POST /api/v1/transactions/:id/void` — Membatalkan transaksi (`status = 'voided'`), mengembalikan stok varian, dan menyesuaikan `expected_cash` shift.
- `GET /api/v1/reports/summary?from=&to=` — Ringkasan omzet kotor/bersih, estimasi laba kotor (`unit_price - cost_price_snapshot`), metode pembayaran, dan top produk.

---

## 5. Spesifikasi Frontend Next.js (`/pos` & Backoffice)

### A. Offline-First & Sync Engine (`src/lib/db-offline.ts`)
- Gunakan **Dexie.js** untuk menyimpan salinan lokal:
  - `catalogProducts`, `catalogVariants`, `priceTiers`, `categories`
  - `pendingTransactions` (`syncStatus: 'pending' | 'synced' | 'error'`, `errorMessage`)
  - `activeShift`
- Saat menekan **Bayar**:
  1. Simpan transaksi ke `pendingTransactions` di IndexedDB terlebih dahulu.
  2. Perbarui stok lokal di IndexedDB agar tampilan *real-time*.
  3. Jika `navigator.onLine`, segera kirim ke `POST /api/v1/transactions/sync`; jika *offline*, biarkan berstatus `pending` dan tampilkan *badge* jumlah antrean sinkronisasi.
  4. Jalankan *background sync listener* pada event `online` dan interval periodik (misal tiap 30 detik).

### B. Kalkulasi Harga & Grosir (`src/lib/pricing.ts` & `useCartStore.ts`)
- Hitung harga satuan item berdasarkan `qty` item di keranjang dan daftar `price_tiers` pada varian tersebut (ambil `unit_price` tertinggi dari `price_tiers` yang memenuhi `qty >= min_qty`; jika tidak ada, pakai `sell_price`).
- Dukung:
  - Tambah/kurang `qty`, input jumlah manual, hapus item, catatan item (`note`), diskon per item & diskon keseluruhan.
  - **Hold Order:** Simpan keranjang aktif ke daftar *Held Orders* dan kosongkan keranjang untuk melayani pelanggan berikutnya; bisa dipanggil kembali kapan saja.
  - **Split Payment:** Izinkan 1 atau lebih metode pembayaran (`cash`, `qris`, `transfer`, `debit`) selama total bayar `>= grand_total`, lalu hitung otomatis `change_amount` (kembalian).

### C. Layar Kasir Split-Screen (`/pos`)
- **Kiri (65%):**
  - *Search bar* dengan *auto-focus* (mendukung *barcode scanner* via keyboard `Enter`).
  - Filter kategori horizontal.
  - Grid produk responsif menampilkan nama, varian/harga, dan sisa stok.
- **Kanan (35%):**
  - Header status koneksi (*Online / Offline*), tombol *Antrean Hold*, dan tombol *Tutup Shift*.
  - Daftar item keranjang + ringkasan *Subtotal*, *Diskon*, *Pajak*, *Total Akhir*.
  - Tombol **Bayar** besar + *shortcut keyboard* (`F2` fokus cari/barcode, `F8` buka modal bayar, `Escape` tutup modal).
- **Cetak Struk (`src/lib/printer.ts`):**
  - Sediakan fungsi cetak struk format 58mm/80mm menggunakan **Web Serial / Web Bluetooth (ESC/POS)** dengan *fallback* ke *print layout* browser (`window.print()`) bila perangkat tidak mendukung Web Serial/Bluetooth.

---

## 6. Kriteria Selesai (*Definition of Done*)

Anggap implementasi selesai jika agent AI sudah:
1. Menjalankan `docker compose up -d` dan memverifikasi migrasi `001_init_pos_schema.sql` sukses di PostgreSQL.
2. Menjalankan *backend* Golang tanpa *error* kompilasi dan menguji endpoint utama (`POST /auth/login`, `GET /catalog`, `POST /shifts/open`, `POST /transactions/sync`, `GET /reports/summary`).
3. Menjalankan *frontend* Next.js (`npm run build` / `npm run dev` lolos tanpa *TypeScript error*) dan memverifikasi alur transaksi baik saat *online* maupun saat simulasi *offline* di *browser*.
