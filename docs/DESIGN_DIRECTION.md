# Design Direction: `mohef-booking`

Dokumen ini adalah acuan visual dan tata letak resmi untuk pengembangan frontend `mohef-booking` (Next.js App Router + TypeScript + Vanilla CSS Tokens & CSS Modules, tanpa Tailwind CSS). Seluruh kode warna, pemetaan status, tipografi, dan pola tata letak di bawah bersifat terkunci untuk V1 (Rental PlayStation) dan tetap luwes untuk ekspansi V2 multi-tenant (hotel/villa, personal trainer, rental kendaraan, layanan, fasilitas, kelas).

---

## 1. Arah Desain & Dials

* **Product:** Sistem reservasi sisi pelanggan (tanpa login) dan konsol operasional kasir/admin berbasis grid 30 menit anti-bentrok.
* **Character:** Hangat, berkelas, terukur.
* **World:** Lounge reservasi berarsitektur kayu krem gading, bilik hijau hutan teduh, dan karcis cetak beraksen emas lembut.
* **Moments:** Header/bingkai hijau hutan (`--forest`) yang membingkai fokus utama, kartu ringkasan harga bertinta emas (`--gold`) di atas permukaan gelap, dan status slot yang terbaca dalam sekali lirik.
* **Signature:** Kontras bingkai hijau hutan (`#0F2A24`) dengan tombol aksi emas (`#C9A24B`) dan badge VIP burgundy (`#6E1F2F`) di atas dasar krem gading (`#F8F5F0`).
* **Design Read:** `Reading this as: customer-first mobile booking flow and operational cashier/admin console for multi-venue reservations, style warm heritage lounge, dial ENERGY 2 / RHYTHM 2 / MOTION 1.`

---

## 2. Token Warna Terkunci (CSS Custom Properties)

Seluruh nilai Hex berikut **terkunci persis** dan akan didefinisikan di `frontend/src/app/globals.css`:

```css
:root {
  --bg: #F8F5F0;                 /* latar utama (krem gading) */
  --surface: #EDE6DD;            /* kartu dan permukaan */
  --surface-tint: #E9DCCB;       /* permukaan terangkat */
  --text: #1B1416;               /* teks utama */
  --text-muted: #8A8478;         /* teks redup */
  --forest: #0F2A24;             /* header, bingkai gelap */
  --forest-surface: #173B32;     /* kartu di atas latar gelap */
  --gold: #C9A24B;               /* tombol utama, harga, penanda penting (dipakai hemat) */
  --burgundy: #6E1F2F;           /* badge VIP, slot terisi */
  --caramel: #A8643A;            /* status HOLD/DP */
  --slot-available-bg: #DCEFE2;  /* slot tersedia, teks hijau gelap + ikon centang */
  --conflict: #881337;           /* status konflik */
  --border: #DED6C8;             /* garis pemisah hangat */
}
```

### Aturan Proporsi 60 / 30 / 10
* **60% Latar Krem (`--bg`):** Ruang bernapas halaman dan area gulir utama.
* **30% Permukaan (`--surface`, `--surface-tint`, serta bingkai `--forest` / `--forest-surface`):** Kartu, formulir, tabel, header, dan kartu ringkasan.
* **10% Aksen Gabungan (`--gold`, `--burgundy`, `--caramel`, `--slot-available-bg`, `--conflict`):** Dipakai hemat hanya untuk CTA utama, angka harga/penanda penting, badge VIP, dan status slot aktif.

### Aturan Keterbacaan & Kontras (Tanpa Mengubah Hex Terkunci)
* Teks utama pada permukaan krem (`--bg`, `--surface`, `--surface-tint`) wajib memakai `--text` (`#1B1416`, rasio 13.4:1 sampai 16.6:1).
* Teks di atas `--forest` (`#0F2A24`) dan `--forest-surface` (`#173B32`) memakai `--bg` (`#F8F5F0`, rasio 11.3:1 sampai 14.0:1).
* Teks warna emas (`--gold` `#C9A24B`) untuk angka harga atau penanda penting **wajib diletakkan di atas latar gelap** (`--forest` 6.36:1 atau `--forest-surface` 5.12:1). Pada latar krem, angka harga memakai `--text` (`#1B1416`) atau ditempatkan pada pill/tombol berlatar `--gold` dengan teks `--text` (`7.56:1`).
* `--text-muted` (`#8A8478`) **hanya boleh dipakai di atas `--bg` (3.42:1) dan `--surface` (3.00:1)** untuk keterangan bantu non-kritis, ikon dekoratif terukur, dan pemisah; **dilarang dipakai di atas `--surface-tint` (2.75:1)**, serta label formulir, pesan galat, dan informasi transaksi kritis wajib memakai `--text` (`#1B1416`).
* Status `HOLD/DP` (`--bg` di atas `--caramel`, rasio 4.25:1) wajib memakai `font-weight: 600` disertai ikon/label teks agar tetap tajam terbaca.

---

## 3. Pemetaan Status Slot & Operasional

Pemetaan status slot berikut bersifat **wajib sama persis** pada seluruh antarmuka pemesanan dan kalender:

| Status UI | Kontrak API (`BookingStatus`) | Latar | Teks | Pembeda Non-Warna |
| --- | --- | --- | --- | --- |
| **Tersedia** | `AVAILABLE` | `#DCEFE2` (`--slot-available-bg`) | `#0F2A24` (hijau gelap / `--forest`) | Ikon centang + border `#DED6C8` |
| **Terpilih** | State pilihan user | `#C9A24B` (`--gold`) | `#1B1416` (gelap / `--text`) | Border solid `2px #1B1416` + ikon centang |
| **Terisi** | `CONFIRMED`, `PLAYING` | `#6E1F2F` (`--burgundy`) | `#F8F5F0` (krem / `--bg`) | Label eksplisit: ikon kunci/jadwal (`CONFIRMED`) atau timer berjalan *Pegang Stik* + penanda sisi `--gold` (`PLAYING`) |
| **HOLD/DP** | `HOLD_DP` | `#A8643A` (`--caramel`) | `#F8F5F0` (krem / `--bg`) | Border putus-putus (*dashed*) + hitung mundur 10 menit |
| **Konflik** | `CONFLICT_ADMIN` | `#881337` (`--conflict`) | `#F8F5F0` (krem / `--bg`) | Ikon peringatan + border tegas |

Status operasional tambahan pada `/kasir` dan `/admin` tetap memakai token terkunci tanpa menambah warna baru:
* **Tidak Hadir (`NO_SHOW`) & Selesai (`COMPLETED`):** Latar `--surface` (`#EDE6DD`), teks `--text` (`#1B1416`) / `--text-muted` (`#8A8478`), border `--border` (`#DED6C8`), label eksplisit (coret halus pada jam yang terlewat untuk `NO_SHOW`; slot sisa >= 30 menit kembali berstatus **Tersedia** `#DCEFE2`).
* **Blokir Jadwal (`SCHEDULE_BLOCK`):** Latar `--surface-tint` (`#E9DCCB`) dengan pola arsiran diagonal halus menggunakan `--border` (`#DED6C8`), teks `--text` (`#1B1416`), ikon gembok/maintenance.

---

## 4. Tipografi

Memakai `next/font/google` dengan pemuatan terkontrol di `frontend/src/app/layout.tsx`:

* **Judul & Heading (`--font-display`):** `Playfair Display` (weight `500`, `600`). Digunakan untuk judul halaman (`<h1>`), nama venue/merek, dan judul kartu tiket utama agar memberi karakter editorial yang tenang.
* **Teks Antarmuka & Angka (`--font-sans`):** `Plus Jakarta Sans` (weight `400`, `500`, `600`). Digunakan untuk seluruh label UI, tombol, tabel, jadwal grid, kode booking, timer, dan nominal Rupiah.
* **Angka Tabular Wajib:** Seluruh nominal Rupiah, jam grid (`19.00 - 20.00`), durasi, dan hitung mundur memakai `font-variant-numeric: tabular-nums` agar lebar angka stabil dan tidak bergeser saat timer berdetak.
* **Disiplin Tipografi:** Ukuran dasar minimum `16px` (`line-height: 1.5`), label *sentence case* (bukan ALL CAPS berjarak lebar), bobot maksimal `600` (tanpa 800-900), dan tanpa tanda em-dash pada teks antarmuka.

---

## 5. Hierarki Pengalaman: Sisi Pelanggan Dulu, Konsol Kasir Lebih Tenang

1. **Prioritas Utama: Sistem Booking Sisi Pelanggan (`/` dan `/b/[code]`):**
   * Mobile-first (`375px` sebagai kanvas utama, meluas rapi pada tablet `768px` dan desktop `1024px+`).
   * Header menggunakan `--forest` (`#0F2A24`) dengan aksen teks `--bg` (`#F8F5F0`) dan harga/penanda penting `--gold` (`#C9A24B`).
   * Menggunakan prinsip **satu keputusan per layar / langkah** untuk menjaga tampilan tetap lapang tanpa mengubah palet warna.
2. **Konsol Kasir & Admin (`/kasir` dan `/admin`):**
   * Memakai **token warna yang persis sama**, namun **satu tingkat lebih tenang**: dominan `--bg` (`#F8F5F0`) dan `--surface` (`#EDE6DD`), header bar ramping (`56px`) memakai `--forest`, sedangkan `--gold` dibatasi hanya untuk tombol aksi primer dan angka nominal kunci.
   * Tidak ada dekorasi berlebih agar nyaman dipantau selama shift panjang.

---

## 6. Tata Letak & Pola UX 4 Rute Utama

### A. `/` (Portal Pelanggan: Satu Keputusan per Langkah)
Alur booking dipecah menjadi 4 langkah terarah dengan indikator progres ringkas di bagian atas agar layar mobile tidak padat:
1. **Langkah 1: Pilih Tipe & Unit.** Pilih `Reguler` atau `VIP` (badge VIP memakai `--burgundy` `#6E1F2F` teks `--bg`), lalu pilih **Bebas (Alokasi Otomatis)** atau **Nomor Unit Spesifik** (untuk kebutuhan *save game* lokal).
2. **Langkah 2: Pilih Tanggal & Durasi.** Pilih tanggal (menampilkan label otomatis `Tarif Hari Biasa` atau `Tarif Hari Minggu`) serta durasi kelipatan 30 menit (`30 mnt`, `1 jam`, `1,5 jam`, `2 jam`, `3 jam`, atau stepper `+/- 30 mnt`).
3. **Langkah 3: Pilih Jam Mulai.** Grid slot 30 menit dengan pemetaan status terkunci (`#DCEFE2` tersedia + ikon centang, `#C9A24B` terpilih, `#6E1F2F` terisi, `#A8643A` HOLD/DP). Hanya jam mulai yang mencukupi durasi terpilih tanpa bentrok yang dapat dipilih.
4. **Langkah 4: Data & Ringkasan DP 50%.** Input **Nama** dan **Nomor WhatsApp** (tanpa login akun), diikuti kartu ringkasan berlatar `--forest` / `--forest-surface` yang menampilkan unit, tanggal, jam mulai-selesai, batas check-in `+15 menit`, total biaya, **DP 50% dibayar sekarang** (sorotan `--gold`), **sisa pelunasan 50% di kasir**, ketentuan DP hangus bila *no-show*, dan tombol utama `--gold` **Bayar DP (Hold 10 Menit)**.

*Catatan:* Header juga menyediakan akses ringkas **"Cek Kode Booking"** untuk langsung membuka `/b/[code]`.

### B. `/b/[code]` (Tiket & Status Booking Publik)
* Satu kolom terpusat (`max-width: 520px`), responsif mobile-first, tersinkron real-time melalui **SSE**.
* **Kartu Header Tiket (`--forest` + `--forest-surface`):** Menampilkan status booking saat ini (memakai warna status terkunci + ikon), kode booking dengan tombol salin, serta indikator koneksi real-time.
* **Blok Hitung Mundur:**
  * `HOLD_DP`: hitung mundur sisa 10 menit pembayaran DP + tombol simulasi pembayaran QRIS/VA.
  * `CONFIRMED`: menampilkan batas check-in efektif (`Jam Mulai + 15 mnt` atau hasil perpanjangan tenggang) beserta hitung mundur; menampilkan peringatan jelas saat mencapai menit ke-15.
  * `PLAYING`: menampilkan timer sesi berjalan sejak tombol *Mulai Main (Pegang Stik)* ditekan serta jam selesai efektif.
* **Kartu Rincian Pelunasan (`--surface`):** Detail unit, jadwal, DP 50% terbayar, sisa 50% di kasir (termasuk penyesuaian selisih jika *reschedule* lintas Hari Biasa/Minggu), dan tombol **Ubah Jadwal (Reschedule)** yang aktif sesuai aturan PRD (maksimal `1x`, paling lambat 1 jam sebelum jam mulai).

### C. `/kasir` (Workspace Operasional Kasir)
* Jika belum login, menampilkan *login gate* (Username/Email & Password) di rute yang sama.
* **Top Bar (`--forest`, tinggi `56px`):** Pemilih tanggal, filter cepat (`Semua`, `Reguler`, `VIP`, `Perlu Perhatian`), indikator SSE live, serta dua tombol aksi cepat: **+ Walk-in Langsung** (`--gold`) dan **+ Booking Jadwal** (outline terang).
* **Banner Peringatan Tenggang:** Muncul tenang di atas grid bila ada booking mendekati atau melewati menit ke-15 batas check-in.
* **Timeline Grid 30 Menit (`--bg` & `--surface`):**
  * Sumbu kiri (*sticky*): Daftar unit dikelompokkan `Reguler` dan `VIP` (badge `--burgundy`).
  * Sumbu atas (*sticky*): Slot waktu kelipatan 30 menit dengan garis penanda waktu berjalan.
  * Klik sel **Tersedia** (`#DCEFE2`) langsung membuka modal transaksi dengan unit & jam terisi otomatis; klik blok booking membuka **Side Drawer Detail** di sisi kanan tanpa meninggalkan grid.
* **Side Drawer Aksi Cepat:**
  * `CONFIRMED`: **Check-in & Pelunasan 50%**, **Perpanjang Tenggang** (`+5/+10/+15 mnt`, otomatis nonaktif untuk durasi 30 mnt atau bila sisa main < 15 mnt), **Pindah Unit Setipe**, dan **Reschedule**.
  * `PLAYING`: **Mulai Main (Pegang Stik)** (menampilkan info apakah jam selesai bergeser penuh atau terkunci oleh booking berikutnya), **Extend (+30/+60 mnt)**, dan **Pindah Unit Setipe**.
* **Modal Transaksi Walk-in & Chat Booking:**
  * Pemisah tegas antara **Walk-in Main Langsung** (lunas 100% di muka, WhatsApp opsional) dan **Booking Jadwal Mendatang** (wajib Nama + WhatsApp, DP 50%).
  * Input nominal uang diterima memakai **format ribuan otomatis ala ATM** (`tabular-nums`, tombol pecahan cepat / uang pas, serta kalkulasi kembalian instan).

### D. `/admin` (Workspace Pengelola & Admin)
* Jika belum login, menampilkan *login gate* (Username/Email & Password) di rute yang sama.
* **Navigasi:** Sidebar ramping (`220px` berlatar `--forest` di desktop; tab horizontal di tablet/mobile) + area kerja tenang (`--bg`, `max-width: 1120px`).
* **4 Modul Inti V1:**
  1. **Antrean Konflik (`CONFLICT_ADMIN`):** Tampil paling atas dengan lencana jumlah berlatar `--conflict` (`#881337`) bila > 0. Memuat detail pembayaran terlambat yang bentrok serta aksi resolusi (alokasi ulang slot atau pembatalan/refund).
  2. **Manajemen Unit:** Tabel daftar unit (`Kode`, `Nama`, `Tipe Reguler/VIP`, `Status Aktif`) dengan drawer tambah/ubah unit.
  3. **4 Matriks Tarif:** Grid 2x2 untuk `Reguler x Hari Biasa`, `Reguler x Hari Minggu`, `VIP x Hari Biasa`, dan `VIP x Hari Minggu`, memakai input nominal ribuan otomatis ala ATM dan pratinjau otomatis tarif 30 menit (`0.5 x tarif/jam`).
  4. **Blokir Jadwal & Jam Operasional:** Form blokir jadwal (*maintenance*/turnamen) per unit pada grid 30 menit, daftar blokir aktif, dan pengaturan jam operasional tenant.

---

## 7. Standar Teknis & Aksesibilitas Wajib

* **Styling:** Vanilla CSS custom properties di `frontend/src/app/globals.css` + CSS Modules per komponen/halaman. Dilarang memakai Tailwind CSS atau inline style untuk token warna.
* **Spasi & Radius:** Grid spasi kelipatan `4px` (`--space-1` sampai `--space-12`). Nested radius konsisten: tag kecil `4-6px`, tombol/input `8-10px`, kartu `12-16px`, modal/drawer `16-20px`.
* **Interaksi & Fokus:** Target sentuh minimal `44x44px`, `cursor: pointer` pada seluruh elemen interaktif aktif, `:focus-visible` yang kontras (>= 3:1), navigasi keyboard lengkap (`Tab`, `Enter`/`Space`, `Escape`), dan patuh pada `prefers-reduced-motion: reduce`.
* **Ikon & Animasi:** Satu set ikon garis SVG (`16-18px`, `stroke-width: 1.5`), nol emoji pada chrome UI. Transisi dibatasi pada `color`, `background-color`, `border-color`, `opacity`, dan `transform` (`120-180ms cubic-bezier(0.22, 1, 0.36, 1)`).
* **Kesiapan Multi-Tenant V2:** Seluruh penamaan komponen dan salinan antarmuka tidak mengunci label pada PlayStation secara kaku di level sistem desain, sehingga mudah diadaptasi ke mode booking V2 (`NIGHTLY_UNIT`, `FLEET_RENTAL`, `SERVICE_APPOINTMENT`, `FACILITY_RESERVATION`, `SESSION_QUOTA`).
