# NusaMart — Aplikasi Web E-Commerce Berbasis Database Terdistribusi

Aplikasi web E-Commerce berbasis **database terdistribusi Multi-Shard MySQL 8.0** dengan **Node.js (Express) Coordinator**, dirancang untuk memenuhi tugas mata kuliah **Komputasi Paralel dan Terdistribusi**.

## Arsitektur & Fitur Utama
- **Minimal 3 Shard MySQL 8.0 (`shard1`, `shard2`, `shard3`)** via Docker Compose (`docker-compose.yml`) maupun skrip lokal multi-instance MySQL 8.0.30 (`scripts/local/`).
- **Strategi Fragmentasi & Alokasi Terjustifikasi**:
  - `customers`, `orders`, `order_items`: **Horizontal Sharding (Co-located)** dengan shard key `customer_id` (`shard_idx = (customer_id - 1) % SHARD_COUNT`).
  - `products`: **Full Replication** di seluruh shard untuk skalabilitas baca (*round-robin load balancing*) dan ketersediaan tinggi (*automatic failover*).
- **Pola Query Terdistribusi**:
  - **Single-Shard Query**: `GET /customers/:id` (routing langsung `O(1)` ke 1 shard) & `GET /customers/:id/orders` (co-located local join).
  - **Scatter-Gather Query**: `GET /customers` (fan-out paralel ke seluruh shard, mendukung mode AP degradasi parsial maupun CP `?strict=true`).
  - **Cross-Shard Aggregation**: `GET /api/analytics/summary` (agregasi paralel `COUNT`, `SUM`, `AVG` GMV & breakdown tier lintas shard).
- **Transaksi Lintas Shard & Penanganan Kegagalan**:
  - **Two-Phase Commit (2PC)** (`POST /api/transfers`): Transfer saldo antar customer lintas shard dengan fase `PREPARE` (reserve saldo & lock) dan `COMMIT` / `ABORT` rollback otomatis jika terjadi kegagalan node atau crash simulasi.
  - **Saga Orchestration + Compensation** (`POST /api/checkout`): Reservasi stok produk lintas replika + debit wallet customer, disertai *compensating transaction* untuk mengembalikan stok jika pembayaran/node gagal.
- **Web Dashboard Interaktif**: `http://localhost:3000/`

---

## Cara Menjalankan dengan Docker Compose (Direkomendasikan)

1. Pastikan Docker dan Docker Compose sudah terpasang.
2. Jalankan cluster default **3 Shard + Web App**:
   ```bash
   docker compose up -d --build
   ```
3. Buka browser ke `http://localhost:3000`.
4. Untuk benchmark konfigurasi **1, 2, dan 3 Shard** via Docker Compose:
   ```bash
   # Mode 1 Shard
   docker compose down -v
   SHARD_COUNT=1 docker compose up -d --build shard1 app

   # Mode 2 Shard
   docker compose down -v
   SHARD_COUNT=2 docker compose up -d --build shard1 shard2 app

   # Mode 3 Shard
   docker compose down -v
   SHARD_COUNT=3 docker compose up -d --build
   ```
5. Simulasi kegagalan node pada Docker:
   ```bash
   docker stop nusamart-shard2
   # Uji endpoint /products, /customers, /customers/2, dan /api/transfers
   docker start nusamart-shard2
   ```

---

## Cara Menjalankan Secara Lokal di Windows (Multi-Instance MySQL 8.0.30)

Jika Docker belum terpasang di mesin Windows (tersedia MySQL 8.0.30 di Laragon):
1. Install dependensi Node.js:
   ```powershell
   npm install
   ```
2. Inisialisasi 3 instance MySQL lokal (port `3307`, `3308`, `3309`):
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\local\init_local_shards.ps1
   ```
3. Jalankan cluster dan server web:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\local\start_local_cluster.ps1 -ShardCount 3
   $env:SHARD_COUNT="3"
   npm run seed -- --force
   npm start
   ```
4. Jalankan pengujian E2E & simulasi kegagalan node otomatis:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\run_e2e_suite.ps1
   ```
5. Jalankan benchmark otomatis `autocannon` untuk 1, 2, dan 3 shard:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\benchmark_all.ps1
   ```

---

## Perintah Benchmark Autocannon
```bash
npx autocannon -c 20 -d 15 http://localhost:3000/customers/7
npx autocannon -c 20 -d 15 http://localhost:3000/customers
npx autocannon -c 20 -d 15 http://localhost:3000/products
```

## Dokumen Laporan & Presentasi
- Laporan Word (Editable): `docs/Laporan_Database_Terdistribusi_NusaMart.docx`
- Laporan PDF: `docs/Laporan_Database_Terdistribusi_NusaMart.pdf`
- Slide Presentasi PDF: `docs/Presentasi_Database_Terdistribusi_NusaMart.pdf`
