# Progres Pengembangan - `mohef-booking`

## Langkah 1: Fondasi Infrastruktur & Docker
- **Status:** Selesai (2026-11-27)
- **Ringkasan Perubahan:**
  - Mengonfigurasi `.gitignore` di root (mengabaikan `.docker/postgres-data/`, `node_modules/`, `.next/`, `dist/`, `.env`, `.env.*` kecuali `.env.example`, log, serta `.DS_Store` dan `Thumbs.db`) dan menghapus `.docker/.gitkeep`.
  - Menyiapkan `docker-compose.yml` untuk service `postgres` (`postgres:16-alpine`), port `5433:5432`, volume persisten `./.docker/postgres-data:/var/lib/postgresql/data`, healthcheck `pg_isready`, serta skrip inisialisasi `.docker/init/01-extensions.sql` untuk mengaktifkan ekstensi `btree_gist`.
  - Membuat `.env.example` untuk konfigurasi PostgreSQL dan port aplikasi (`BACKEND_PORT`, `FRONTEND_PORT`).
  - Mengisi `README.md` berisi ringkasan arsitektur Decoupled Monorepo, panduan Docker Compose, dan struktur folder `docs/`.

## Langkah 2: Inisialisasi Backend NestJS
- **Status:** Selesai (2026-11-27)
- **Ringkasan Perubahan:**
  - Menghapus `backend/.gitkeep` dan menginisialisasi proyek NestJS 12 (ESM, TypeScript strict mode, `npm`) di `backend/`.
  - Memasang dependensi inti: `@nestjs/config`, `@nestjs/schedule`, `class-validator`, `class-transformer`, `prisma@^7.10.1`, `@prisma/client@^7.10.1`, `@prisma/adapter-pg@^7.10.1`, `pg`, `dotenv`, dan `@types/pg`.
  - Menginisialisasi Prisma dengan provider `postgresql` (`backend/prisma/schema.prisma`, `backend/prisma7.config.ts`) dengan output client di `backend/src/generated/prisma`, serta membuat `PrismaModule`/`PrismaService` global.
  - Membuat `backend/.env.example` dan `backend/.env` (`PORT=4000`, `DATABASE_URL` ke PostgreSQL Docker port `5433`, `CORS_ORIGIN=http://localhost:3000`).
  - Mengaktifkan global prefix `/api`, global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`, `transform`), CORS, shutdown hooks di `backend/src/main.ts`, mendaftarkan `ConfigModule` dan `ScheduleModule` di `backend/src/app.module.ts`, serta menambahkan endpoint `GET /api/health` dengan pengecekan koneksi database (`SELECT 1`).
  - Terverifikasi tanpa error melalui `npm run build`, `npm test`, dan `npm run test:e2e`.

## Langkah 3: Inisialisasi Frontend Next.js
- **Status:** Selesai (2026-11-27)
- **Ringkasan Perubahan:**
  - Menghapus `frontend/.gitkeep` dan menginisialisasi Next.js 16.4.6 (App Router, TypeScript strict, ESLint flat config, `src/`, tanpa Tailwind CSS, menggunakan Vanilla CSS tokens & CSS Modules) di `frontend/`.
  - Membuat `frontend/.env.example` dan `frontend/.env.local` berisi `NEXT_PUBLIC_API_URL=http://localhost:4000/api`.
  - Menyiapkan `frontend/src/lib/api.ts` (fetch wrapper + `ApiError` + `getHealthStatus`), kontrak DTO pada `frontend/src/types/` (`unit.ts`, `rate.ts`, `booking.ts`, `index.ts`) selaras PRD V1 dan kesiapan multi-tenant V2, token dasar di `frontend/src/app/globals.css`, serta placeholder rute minimal `/` (Portal Pelanggan), `/b/[code]` (Status Booking Publik), `/kasir` (Workspace Kasir), dan `/admin` (Workspace Admin).
  - Terverifikasi 0 warning dan 0 error melalui `npm run lint` dan `npm run build`.

## Tahap 2 - Langkah 1: Skema Database & Seed Data (`backend/`)
- **Status:** Selesai (2026-11-27)
- **Ringkasan Perubahan:**
  - Merancang skema Prisma multi-tenant di `backend/prisma/schema.prisma` (`Tenant`, `Unit`, `RateRule`, `Booking`, `Payment`, `BookingLog`, `ScheduleBlock`) lengkap dengan `tenant_id`, kolom `Timestamptz`, enum status/pembayaran/peran, serta indeks operasional.
  - Membuat dan menerapkan migrasi `20261127073308_init_schema` serta migrasi raw SQL `20261127073400_add_booking_exclusion_constraint` yang mengaktifkan `btree_gist`, check constraint `end_at > start_at`, dan partial exclusion constraint `EXCLUDE USING GIST (unit_id WITH =, tstzrange(start_at, end_at, '[)') WITH &&) WHERE (status IN ('HOLD_DP', 'CONFIRMED', 'PLAYING'))`.
  - Membuat script seed idempoten `backend/prisma/seed.ts` (terdaftar di `backend/prisma7.config.ts` dan `backend/package.json` `prisma:seed`) untuk 1 tenant default (`Mohef PlayStation`), 4 unit `REGULER` (`PS-01` s/d `PS-04`), 2 unit `VIP` (`VIP-01` s/d `VIP-02`), dan 4 matriks tarif (`REGULER` Weekday Rp 10.000/jam, Minggu Rp 12.000/jam; `VIP` Weekday Rp 20.000/jam, Minggu Rp 25.000/jam).
  - Terverifikasi tanpa error melalui `prisma migrate dev`, `prisma generate`, `npm run prisma:seed`, `npm run build`, `npm test`, `npm run test:e2e`, serta uji langsung constraint GiST di PostgreSQL.

## Tahap 2 - Langkah 2: Modul Master Data & Mesin Ketersediaan Slot (`backend/`)
- **Status:** Selesai (2026-11-27)
- **Ringkasan Perubahan:**
  - Membuat modul resolusi tenant global (`TenantModule`, `TenantContextService`, `@TenantSlug()`) yang membaca header opsional `x-tenant-slug` dengan fallback default `mohef-playstation` dan melempar `NotFoundException` jika slug tidak ditemukan.
  - Membuat modul Master Data `catalog` dengan endpoint `GET/PATCH /api/settings`, `GET/POST /api/units`, `PATCH /api/units/:id` (menolak nonaktif unit yang masih memiliki booking aktif `HOLD_DP`/`CONFIRMED`/`PLAYING`), `GET/PUT /api/rate-rules` (4 matriks tarif), serta `GET/POST /api/schedule-blocks` dan `DELETE /api/schedule-blocks/:id` (validasi anti-tabrakan dengan booking aktif untuk unit tertentu maupun seluruh tempat).
  - Membuat modul `availability` dengan endpoint `GET /api/availability/calendar` dan `GET /api/availability/check` (validasi grid kelipatan 30 menit, jam operasional WIB/`Asia/Jakarta`, deteksi otomatis `SUNDAY` vs `WEEKDAY`, filter unit bebas/spesifik terhadap booking aktif & schedule block, serta rincian harga total dan DP 50%/pelunasan 50%).
  - Menambahkan unit test terfokus (`time-slot.util.spec.ts`, `tenant-context.service.spec.ts`, `catalog.service.spec.ts`, `availability.service.spec.ts`) serta e2e test pada `test/app.e2e-spec.ts`; terverifikasi 0 error melalui `npm test`, `npm run test:e2e`, dan `npm run build`.

## Tahap 2 - Langkah 3: Modul Transaksi Booking & Simulasi Pembayaran (`backend/`)
- **Status:** Selesai (menunggu eksekusi verifikasi manual user, 2026-11-27)
- **Ringkasan Perubahan:**
  - Menambahkan pembangkit kode booking `MHF-XXXXXX` tanpa karakter ambigu (`0/O/1/I`) di `backend/src/common/booking-code.util.ts`, utilitas deteksi error PostgreSQL exclusion constraint `23P01` di `backend/src/common/prisma-error.util.ts`, `ClockModule`/`ClockService`, serta `buildJakartaBookingInterval` dan `getCurrentJakartaSlot` di `backend/src/common/time-slot.util.ts`.
  - Membuat modul `bookings` (`POST /api/bookings/online`, `POST /api/bookings/walk-in`, `POST /api/bookings/chat`, `GET /api/bookings/public/:bookingCode`, `GET /api/bookings?date=YYYY-MM-DD`) dengan transaksi atomik, alokasi unit spesifik/otomatis, validasi walk-in sesi berjalan lunas di muka, pemetaan `23P01` ke `ConflictException` (409), dan pencatatan `BookingLog`.
  - Membuat modul `payments` (`POST /api/payments/simulate/verify` dan `POST /api/payments/simulate/expire`) dengan penanganan verifikasi DP tepat waktu (`CONFIRMED` + `DP_PAID`) serta pembayaran terlambat pasca-hold kedaluwarsa saat slot sudah terisi (`Payment.status = VERIFIED`, `Booking.status = CONFLICT_ADMIN` tanpa menimpa jadwal aktif lain).
  - Menambahkan unit test (`booking-code.util.spec.ts`, `bookings.service.spec.ts`, `payments.service.spec.ts`) dan e2e test (`test/bookings-payments.e2e-spec.ts`) dengan isolasi tanggal uji (`2030-01-06`). Terverifikasi 0 error melalui `npm test`, `npm run test:e2e`, dan `npm run build`.

## Tahap 2 - Langkah 4: Operasional Lantai Kasir, Tenggang Check-in, Perubahan Jadwal, & Resolusi Admin (`backend/`)
- **Status:** Selesai (2026-11-27)
- **Ringkasan Perubahan:**
  - Menambahkan `getJakartaDateString` & `getJakartaClosingDateTime` di `backend/src/common/time-slot.util.ts` serta konstanta `BOOKING_DETAIL_INCLUDE` / `attachRemainingAmount` di `backend/src/bookings/booking.constants.ts`.
  - Membuat `BookingOperationsService` (`backend/src/bookings/booking-operations.service.ts`) dan 9 endpoint pada `BookingsController`:
    - Operasional lantai: `POST /api/bookings/:id/check-in` (validasi deadline & pelunasan sisa 50% `SETTLEMENT`), `POST /api/bookings/:id/start-play` ("Pegang Stik" dengan penyesuaian `endAt` penuh jika slot berikutnya kosong atau mempertahankan `endAt` kalender jika ada booking berikutnya), dan `POST /api/bookings/:id/complete`.
    - Kendali tenggang & jadwal: `POST /api/bookings/:id/extend-grace` (maksimal 1x, sebelum tenggang habis, sisa main efektif >= 15 menit), `POST /api/bookings/:id/reschedule` (maksimal 1x, >= 60 menit sebelum mulai, penyesuaian tarif Weekday/Minggu), `POST /api/bookings/:id/extend-duration` (kelipatan 30 menit + pembayaran langsung), dan `POST /api/bookings/:id/move-unit` (unit aktif setipe & kosong).
    - Resolusi admin: `POST /api/bookings/:id/resolve-conflict` (`REFUND` atau `REASSIGN`) dan `POST /api/bookings/:id/admin-cancel` (refund penuh `paidAmount`).
  - Menambahkan unit test (`booking-operations.service.spec.ts`), e2e test (`test/booking-operations.e2e-spec.ts` dengan isolasi tanggal `2030-02-03`/`2030-02-04`), dan `fileParallelism: false` di `backend/vitest.config.e2e.ts`. Terverifikasi 0 error melalui `npm test` (33 tests), `npm run test:e2e` (11 tests), dan `npm run build`.

## Tahap 2 - Langkah 5: Background Worker Otomatis & Notifikasi Real-Time SSE (`backend/`)
- **Status:** Selesai (2026-11-27)
- **Ringkasan Perubahan:**
  - Membuat modul `realtime` global (`RealtimeModule`, `RealtimeEventsService`, `RealtimeController`) dengan endpoint SSE `GET /api/events/stream` yang memancarkan stream event terstruktur (`BOOKING_CREATED`, `DP_VERIFIED`, `DP_EXPIRED`, `GRACE_EXTENDED`, `CHECKED_IN`, `PLAY_STARTED`, `SLOT_RELEASED_NO_SHOW`, `CONFLICT_ADMIN`, `BOOKING_UPDATED`) terisolasi per `tenantId`.
  - Menghubungkan pemancar event SSE ke seluruh perubahan status pada `BookingsService`, `BookingOperationsService`, `PaymentsService`, dan `BookingAutomationService`.
  - Membuat modul `worker` (`WorkerModule`, `BookingAutomationService` dengan `@Interval(15000)`, dan `WorkerController` `POST /api/worker/sweep`) untuk sweep atomik hold DP kedaluwarsa (`Payment.status = EXPIRED`, `Booking.status = CANCELLED`, event `DP_EXPIRED`) serta sweep no-show batas check-in (`Booking.status = NO_SHOW`, mempertahankan DP, membuka kembali slot sisa `>= 30 menit` atau memblokir sisa `< 30 menit` melalui `ScheduleBlock`, event `SLOT_RELEASED_NO_SHOW`).
  - Menambahkan unit test (`realtime-events.service.spec.ts`, `booking-automation.service.spec.ts`) serta e2e test (`test/worker-realtime.e2e-spec.ts`) untuk skenario penerimaan PRD dan stream SSE. Terverifikasi 0 error melalui `npm test`, `npm run test:e2e`, dan `npm run build`.


## Setup & Verifikasi Lingkungan Lokal macOS Tahoe
- **Status:** Selesai (2026-12-07)
- **Ringkasan Perubahan:**
  - Sinkronisasi repositori lokal ke commit terbaru (`d6a4351` pada branch `main`).
  - Membuat file konfigurasi lokal `.env`, `backend/.env`, dan `frontend/.env.local` dengan kredensial acak baru (terisolasi dari Git).
  - Menjalankan layanan PostgreSQL 16 (`mohef-booking-postgres`) melalui OrbStack Docker Compose pada port `5433` (berjalan paralel tanpa bentrok dengan container `mohef-absensi` di port `5432`) serta memverifikasi ekstensi `btree_gist`.
  - Mengunci versi Node.js per proyek (`v22.23.5` via `fnm`) dengan menambahkan `backend/.node-version` dan `frontend/.node-version`, serta memasang seluruh dependensi secara lokal di masing-masing folder (`npm ci`).
  - Menerapkan migrasi database (`prisma migrate deploy`), menjalankan seed data awal (`Mohef PlayStation`: 6 unit & 4 matriks tarif), serta memverifikasi server Backend (`http://localhost:4000/api`) dan Frontend (`http://localhost:3000`) berjalan normal.
- **Kondisi Terkini & Langkah Berikutnya:**
  - Seluruh fondasi infrastruktur dan logika inti **Backend (Tahap 2 Langkah 1–5)** sudah selesai dan terverifikasi berjalan lokal.

## Tahap 3 - Langkah 1: Penyusunan & Persetujuan Arah Desain (`docs/DESIGN_DIRECTION.md`)
- **Status:** Selesai (2026-12-08)
- **Ringkasan Perubahan:**
  - Menyusun dan mengunci `docs/DESIGN_DIRECTION.md` berisi 13 token warna CSS (`--bg: #F8F5F0` sampai `--border: #DED6C8`), rasio proporsi 60/30/10, pemetaan status slot (`Tersedia`, `Terpilih`, `Terisi`, `HOLD/DP`, `Konflik`), aturan kontras aksesibilitas (termasuk pembatasan `--text-muted` hanya di atas `--bg` dan `--surface`, bukan `--surface-tint`), tipografi (`Playfair Display` + `Plus Jakarta Sans` dengan `tabular-nums`), hierarki pelanggan-dulu dan konsol kasir lebih tenang, serta pola tata letak 4 rute utama (`/`, `/b/[code]`, `/kasir`, `/admin`) yang telah diverifikasi terhadap `docs/PRD_v0.2.md`.

## Tahap 3 - Langkah 2: Sinkronisasi Kontrak Status & Token Global/Tipografi (`frontend/`)
- **Status:** Selesai (2026-12-08)
- **Ringkasan Perubahan:**
  - **Langkah 2a:** Menetapkan `CONFLICT_ADMIN` sebagai satu-satunya sumber kebenaran pada `frontend/src/types/booking.ts` dan `docs/DESIGN_DIRECTION.md` (selaras skema Prisma & backend).
  - **Langkah 2b:** Menerapkan 13 token warna terkunci, grid spasi kelipatan 4px (`--space-1` s/d `--space-12`), nested radius, motion tokens, aksesibilitas fokus (`--forest`), serta kelas `.tabular-nums` pada `frontend/src/app/globals.css`. Memuat `Playfair Display` (500, 600) dan `Plus Jakarta Sans` (400, 500, 600) melalui `next/font/google` di `frontend/src/app/layout.tsx`, serta menyelaraskan `frontend/src/app/placeholder.module.css` (tanpa Tailwind CSS maupun inline style).
  - Terverifikasi 0 error melalui `npx tsc --noEmit`, `npm run lint`, dan `npm run build` di `frontend/`.

## Rencana Berikutnya

### (a) Langkah yang Sudah Selesai, Commit, & Hasil Verifikasi
- **Fondasi Infrastruktur, Scaffold Backend/Frontend, & Backend Tahap 2 Langkah 1–5:** Commit `4518375`, `0690af6`, `03c149b`, `d6a4351` (branch `main`, ter-push). Verifikasi: migrasi Prisma + exclusion constraint GiST, seed `Mohef PlayStation` (6 unit, 4 matriks tarif), `npm test`, `npm run test:e2e`, `npm run build` backend lulus; `npm run lint` & `npm run build` frontend lulus.
- **Setup & Verifikasi Lingkungan Lokal macOS Tahoe:** Commit `4ef4871` (branch `main`, ter-push). Verifikasi: PostgreSQL 16 port `5433` via OrbStack paralel dengan `mohef-absensi` (`5432`), Node `v22.23.5` per proyek via `fnm`, migrasi + seed, backend `:4000` dan frontend `:3000` berjalan normal.
- **Tahap 3 Langkah 1 (`docs/DESIGN_DIRECTION.md`) & Langkah 2a (`CONFLICT_ADMIN`):** Commit `32087a1` (branch `main`, ter-push). Verifikasi: 13 token warna terkunci + aturan kontras diverifikasi terhadap `docs/PRD_v0.2.md`, nol sisa `CONFLICT_REVIEW` di `frontend/` dan `docs/DESIGN_DIRECTION.md`, `npx tsc --noEmit` lulus.
- **Tahap 3 Langkah 2b (Token Global & Tipografi `frontend/`):** Selesai (2026-12-08), **belum di-commit / belum di-push** (working tree: `frontend/src/app/globals.css`, `frontend/src/app/layout.tsx`, `frontend/src/app/placeholder.module.css`, `docs/PROGRESS.md`, serta penambahan protokol di `AGENTS.md`). Verifikasi: `npx tsc --noEmit` (0 error), `npm run lint` (0 warning, 0 error), dan `npm run build` (`next build` 16.4.6 Turbopack, 5/5 rute terkompilasi) lulus.

### (b) Langkah Berikutnya yang Diusulkan (Berurutan, Satu per Satu)
1. **Tahap 3 - Langkah 3a — Rute `/` Langkah 1 (Pilih Tipe & Unit):** Membangun shell Portal Pelanggan (header `--forest`, akses "Cek Kode Booking" menuju `/b/[code]`, indikator progres 4 langkah) dan layar Langkah 1 untuk memilih tipe `Reguler`/`VIP` (badge `--burgundy`) serta opsi `Bebas (Alokasi Otomatis)` atau nomor unit spesifik dari API (`GET /api/settings`, `GET /api/units`, `GET /api/rate-rules`).
2. **Tahap 3 - Langkah 3b — Rute `/` Langkah 2 (Pilih Tanggal & Durasi):** Pemilih tanggal dengan label otomatis `Tarif Hari Biasa` atau `Tarif Hari Minggu` serta pemilih durasi kelipatan 30 menit (`30 mnt`, `1 jam`, `1,5 jam`, `2 jam`, `3 jam`, dan stepper `+/- 30 mnt`).
3. **Tahap 3 - Langkah 3c — Rute `/` Langkah 3 (Pilih Jam Mulai):** Grid slot 30 menit terhubung ke `GET /api/availability/calendar` dan `GET /api/availability/check` memakai pemetaan warna status terkunci (`#DCEFE2` tersedia + centang, `#C9A24B` terpilih, `#6E1F2F` terisi, `#A8643A` HOLD/DP), hanya mengizinkan jam mulai yang mencukupi durasi terpilih tanpa bentrok.
4. **Tahap 3 - Langkah 3d — Rute `/` Langkah 4 (Data Pelanggan & Ringkasan DP 50%):** Formulir Nama + WhatsApp tanpa login, kartu ringkasan berlatar `--forest` / `--forest-surface` dengan sorotan DP 50% `--gold`, batas check-in `+15 menit`, ketentuan DP hangus bila *no-show*, dan tombol utama `--gold` memanggil `POST /api/bookings/online` lalu mengarahkan ke `/b/[code]`.
5. **Tahap 3 - Langkah 4 — Rute `/b/[code]` (Tiket & Status Booking Publik):** Kartu tiket status real-time via SSE (`/api/events/stream`), hitung mundur `HOLD_DP`/`CONFIRMED`/`PLAYING`, simulasi pembayaran DP, rincian pelunasan 50%, dan alur *reschedule* mandiri (maksimal 1x, >= 60 menit sebelum mulai).
6. **Tahap 3 - Langkah 5 — Rute `/kasir` (Workspace Operasional Kasir):** Top bar `--forest` (`56px`), banner peringatan tenggang menit ke-15, timeline grid 30 menit sticky, side drawer aksi cepat (`check-in`, `start-play`, `extend-grace`, `extend-duration`, `move-unit`, `reschedule`, `complete`), modal Walk-in 100% & Booking Jadwal DP 50% dengan input nominal ribuan ala ATM, dan sinkronisasi SSE live.
7. **Tahap 3 - Langkah 6 — Rute `/admin` (Workspace Pengelola & Admin):** Sidebar `--forest` (`220px` desktop, tab horizontal mobile/tablet) dengan 4 modul V1: Antrean Konflik (`CONFLICT_ADMIN`), Manajemen Unit, 4 Matriks Tarif (grid 2x2 dengan pratinjau tarif 30 menit), serta Blokir Jadwal & Jam Operasional.

### (c) Keputusan yang Sudah Terkunci
- **Desain & Styling:** `docs/DESIGN_DIRECTION.md` terkunci — 13 token warna CSS (`--bg` sampai `--border`), proporsi 60/30/10, `Playfair Display` + `Plus Jakarta Sans` via `next/font/google`, `tabular-nums` untuk seluruh angka/jam/timer/Rupiah, Vanilla CSS + CSS Modules (tanpa Tailwind CSS dan tanpa inline style untuk token warna).
- **Kontrak Status Konflik:** `CONFLICT_ADMIN` adalah satu-satunya nilai status konflik pada skema Prisma, backend, `frontend/src/types/booking.ts`, dan `docs/DESIGN_DIRECTION.md`.
- **Arsitektur & Batasan Perubahan:** Decoupled Monorepo (`backend/` dan `frontend/` hanya berkomunikasi via REST API & SSE); backend dan kontrak API tidak diubah tanpa persetujuan user.
- **Lingkungan Lokal:** macOS Tahoe Intel tanpa Homebrew, Node `v22.23.5` per proyek via `fnm`, PostgreSQL 16 di port `5433` (terisolasi dari `mohef-absensi` port `5432`).

### (d) Pertanyaan & Item Terbuka (Beserta Rekomendasi)
- **Rekonsiliasi nama status di `docs/PRD_v0.2.md`:** `docs/PRD_v0.2.md` (baris 124 dan 134) masih menulis `CONFLICT_REVIEW`, sedangkan Prisma, backend, dan frontend memakai `CONFLICT_ADMIN`. **Rekomendasi:** Pertahankan `docs/PRD_v0.2.md` tidak diubah selama pembangunan 4 rute frontend, lalu rekonsiliasi `CONFLICT_REVIEW` menjadi `CONFLICT_ADMIN` sekaligus setelah Tahap 3 selesai atas arahan user.
- **Mekanisme Login Gate `/kasir` & `/admin`:** `docs/PRD_v0.2.md` dan `docs/DESIGN_DIRECTION.md` mencantumkan login Username/Email & Password untuk Kasir/Admin, sementara Tahap 2 backend belum memiliki modul autentikasi. **Rekomendasi:** Selesaikan rute publik pelanggan (`/` dan `/b/[code]`) terlebih dahulu; sebelum memulai `/kasir`, tetapkan apakah memakai endpoint auth backend baru atau gerbang sesi sementara V1.

### Status Serah Terima Terakhir (2026-12-08)
- **Commit terakhir (`HEAD`):** `32087a1` (`main`, sinkron dengan `origin/main`).
- **File berubah belum ter-commit:** `AGENTS.md`, `docs/PROGRESS.md`, `frontend/src/app/globals.css`, `frontend/src/app/layout.tsx`, `frontend/src/app/placeholder.module.css`.
- **Sudah terverifikasi:** `npx tsc --noEmit`, `npm run lint`, `npm run build` di `frontend/`.
- **Belum dikerjakan:** Pembangunan 4 rute antarmuka frontend (dimulai dari Tahap 3 - Langkah 3a: rute `/` Langkah 1).