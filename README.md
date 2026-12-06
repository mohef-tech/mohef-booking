# mohef-booking

Sistem manajemen reservasi dan operasional lantai usaha (V1: Rental PlayStation) dengan arsitektur **Decoupled Monorepo** (API-First) yang siap dikembangkan menjadi multi-tenant pada V2.

> **Untuk siapa:** pemilik rental dan usaha berbasis reservasi yang butuh jadwal lantai yang rapi — tanpa bentrok booking dan tanpa mencatat manual.

## Yang Didapat Pengguna

- **Halaman status booking publik:** pelanggan melihat ketersediaan dan status booking tanpa harus bertanya.
- **Kalender operasional kasir:** jadwal lantai tampil dalam grid 30 menit — bentrok langsung terlihat dan dicegah sistem.
- **Panel admin:** kelola reservasi dan operasional dari satu tempat.
- **Pembaruan real-time:** perubahan jadwal langsung terlihat lewat SSE, tanpa refresh.
- **Siap berkembang:** arsitektur API-first dan fondasi multi-tenant untuk V2 (banyak cabang/usaha dalam satu deployment).

## Arsitektur Decoupled Monorepo

- `backend/`: NestJS (TypeScript) + PostgreSQL, menangani REST API, aturan bisnis kalender grid 30 menit, background worker (`@nestjs/schedule`), dan pembaruan real-time (SSE).
- `frontend/`: Next.js (TypeScript), menyediakan halaman publik status booking pelanggan, kalender operasional kasir, dan panel admin.
- Komunikasi antara `frontend/` dan `backend/` hanya melalui kontrak REST API.

## Menjalankan Database (Docker Compose)

PostgreSQL 16 berjalan pada port host `5433` (memetakan ke `5432` kontainer) agar tidak bentrok dengan port `5432` milik `mohef-pos`, dengan data persisten di `.docker/postgres-data/` dan aktivasi otomatis ekstensi `btree_gist` (untuk constraint `EXCLUDE USING GIST` + `tstzrange`).

1. (Opsional) Salin file konfigurasi lingkungan:
   ```bash
   cp .env.example .env
   ```
2. Jalankan service PostgreSQL:
   ```bash
   docker compose up -d
   ```
3. Periksa status dan healthcheck kontainer:
   ```bash
   docker compose ps
   ```

Kredensial database lokal diatur lewat file `.env` (disalin dari `.env.example`) dan tidak ditulis di README ini.

## Struktur Folder `docs/`

- `docs/PRD_v0.2.md`: Source of truth spesifikasi produk V1, aturan bisnis, state machine booking, dan fondasi multi-tenant V2.
- `docs/DESIGN_DIRECTION.md`: Arah visual dan sistem desain antarmuka (dibuat sebelum pengembangan UI frontend).
- `docs/PROGRESS.md`: Log progres penyelesaian setiap langkah pengembangan.

## Butuh Sistem Reservasi Serupa?

Mohef Tech membangun sistem reservasi dan operasional untuk rental, lapangan, studio, dan usaha berbasis jadwal lainnya. Konsultasikan kebutuhan Anda lewat WhatsApp: [Hubungi Mohef Tech](https://wa.me/6282336744354).
