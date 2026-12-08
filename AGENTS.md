# Workspace Rules - mohef-booking

Before auditing, designing, writing UI/copy, or editing any code in this project, always read and follow `.agents/skills/mohef-skills/SKILL.md`, `.agents/skills/ui-ux-pro-max-skill/SKILL.md`, and `.agents/skills/modern-web-guidance/SKILL.md` first.

## Mandatory Defaults
- Follow the `Communication Rules` in `.agents/skills/mohef-skills/SKILL.md`: respond in Indonesian, execute strictly 1 step at a time and wait for user confirmation before continuing, and do not write post-task summaries unless explicitly asked.
- For UI work: if `docs/DESIGN_DIRECTION.md` does not exist yet, discuss and establish the visual direction with the user first and save the approved result to `docs/DESIGN_DIRECTION.md` before writing any frontend UI code. If it already exists, read and follow it strictly.
- Maintain strict separation in this Decoupled Monorepo: `backend/` (NestJS + PostgreSQL) and `frontend/` (Next.js + TypeScript) communicate only via REST API contracts.
- Do not touch database schema, backend logic, or role access rules outside the active step unless explicitly requested.

## Source of Truth & Documentation (`docs/`)
- Wajib membaca dan mematuhi `docs/PRD_v0.2.md` sebagai source of truth untuk seluruh batasan fitur V1, aturan bisnis (grid 30 menit, DP 50%, tenggang 15 menit, timer pegang stik, pelepasan slot sisa >= 30 menit, 4 matriks tarif), serta kesiapan skema multi-tenant V2 sebelum membuat file atau menulis kode.
- Baca `docs/PROGRESS.md` HANYA jika kehilangan konteks proyek atau diminta secara eksplisit. Namun, WAJIB memperbarui `docs/PROGRESS.md` secara mandiri setiap kali berhasil menyelesaikan suatu langkah besar atau fitur.

## Protokol Rencana & Serah Terima Sesi
1. Setiap selesai satu langkah kerja, agen sendiri yang menentukan rencana berikutnya. Jangan pernah mengembalikan pertanyaan terbuka seperti "mau lanjut apa?" atau "bagaimana selanjutnya?". Rencana diambil dari urutan `docs/PRD_v0.2.md` dan `docs/DESIGN_DIRECTION.md`, bukan karangan baru.
2. Rencana wajib TERTULIS di file, bukan hanya di chat. Pelihara bagian `## Rencana Berikutnya` di `docs/PROGRESS.md` yang selalu berisi: (a) langkah yang sudah selesai beserta hash commit dan hasil verifikasinya, (b) langkah berikutnya yang diusulkan secara berurutan dan satu per satu, (c) keputusan yang sudah terkunci, dan (d) pertanyaan/item terbuka yang masing-masing dilengkapi rekomendasi agen. Perbarui bagian ini setiap selesai satu langkah, sebelum menyatakan langkah tersebut selesai. Ini berkas rencana, bukan ringkasan.
3. Saat sesi berakhir atau berpindah sesi: tutup sesi dengan menulis keadaan terakhir ke `docs/PROGRESS.md` (file yang berubah, status git, apa yang sudah terverifikasi, apa yang belum), sehingga sesi baru tidak perlu bertanya apa pun untuk melanjutkan. Sesi baru wajib membaca `AGENTS.md`, `docs/PROGRESS.md`, `docs/DESIGN_DIRECTION.md`, dan `docs/PRD_v0.2.md`, memeriksa `git status` dan `git log`, lalu menyatakan rencana berikutnya sendiri sebelum meminta arahan.
4. Jangan pernah menanyakan sesuatu yang jawabannya sudah ada di file. Bila benar-benar terblokir, ajukan maksimal 2 opsi bernomor beserta rekomendasi dan aksi default bila user hanya menjawab "lanjut". Satu pesan, satu keputusan.
5. Alur kerja wajib: SEBELUM mengerjakan, tawarkan langkah berikutnya (nama langkah, file yang akan disentuh, cara verifikasinya), lalu berhenti dan tunggu persetujuan user. SETELAH mengerjakan, JANGAN membuat ringkasan di chat. Cukup tulis: selesai, dan arahkan user mengecek manual hasilnya di mana (file/rute/cara ceknya). Bukti verifikasi cukup tertulis di `docs/PROGRESS.md`.
6. Pengecualian: laporkan di chat hanya bila langkah GAGAL, menyimpang dari rencana, atau butuh keputusan user. Bila ada yang belum ter-commit atau ter-push, sebutkan itu di chat; bila semua bersih, tidak perlu disebut.
7. Langkah dinyatakan selesai hanya bila: pemeriksaan yang relevan lulus dan `docs/PROGRESS.md` diperbarui. Jangan mengklaim beres bila ada yang belum tercatat.