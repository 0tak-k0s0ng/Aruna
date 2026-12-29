<div align="center">

# Anara

**Platform Dashboard Keuangan Perusahaan, Buku Besar *Double-Entry*, dan AI Auditor Berpagar**

[![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![React](https://img.shields.io/badge/React-19.3-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.4-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![PostgreSQL](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Gemini](https://img.shields.io/badge/Google-Gemini%20API-4285F4?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev/)

[**Live Demo**](https://www.arunaid.web.id/) · [**API Health**](https://api.arunaid.web.id/health) · [**Backend Repo**](https://github.com/icalxxz/aruna) · [**Frontend Repo**](https://github.com/Nartzero/Aruna_FE)

> [!NOTE]
> *Nama produk publik pada dokumen ini adalah **Anara**. Di dalam kode sumber internal, beberapa direktori, aset, dan repositori masih menggunakan alias pengembangan **aruna.org** (`GDGoC_BE` dan `GDGoC_FE`).*

</div>

---

## 1. Project Header

**Anara** adalah platform manajemen keuangan perusahaan terintegrasi yang menggabungkan pencatatan akuntansi *double-entry* yang presisi, kontrol akses berbasis peran dan divisi (*multi-role & scoped RBAC*), alur persetujuan berjenjang (*dual-approval*), serta **AI Auditor & 1Q Cashflow Forecaster** berbasis aturan berversi (*anti-hallucination*).

Seluruh kalkulasi finansial dihitung secara deterministik pada sisi server dan basis data (tanpa floating-point), sementara AI berperan sebagai auditor independen, pendeteksi anomali, asisten tanya-jawab *read-only*, dan narator proyeksi arus kas satu kuartal (90 hari).

### Tautan Proyek

| Komponen | Tautan | Status |
| :--- | :--- | :--- |
| **Live Demo (Frontend)** | `https://www.arunaid.web.id/` | Perlu diisi sebelum publish |
| **Live API (Backend)** | `https://api.arunaid.web.id/health` | Perlu diisi sebelum publish |
| **Repositori Backend** | [`github.com/icalxxz/aruna`](https://github.com/icalxxz/aruna) | Tersedia |
| **Repositori Frontend** | [`github.com/Nartzero/Aruna_FE`](https://github.com/Nartzero/Aruna_FE) | Tersedia |
| **Video Demo / Pitch Deck** | `[ISI_URL_VIDEO_ATAU_DECK]` | Opsional / jika ada |

### Tim & Kontributor

| Nama Anggota / Peran | Tanggung Jawab Teknis Utama |
| :--- | :--- |
| **Muhammad Nauval Raihan & Faishal Candra Adilah**<br>*Full-Stack & AI Developer* | • Mengkoordinasi jalannya pengembangan aplikasi secara keseluruhan.<br>• Mengembangkan antarmuka pengguna (*frontend*) berbasis React dan Vite.<br>• Mengelola backend serta basis data Firebase dan PostgreSQL melalui Supabase untuk pencatatan transaksi, buku besar, dan pelaporan keuangan.<br>• Mengintegrasikan Gemini 2.5 Flash untuk modul AI Auditor dan Business Insight Agent.<br>• Melakukan pengujian fungsional (*testing*) dan proses *deployment* aplikasi ke Vercel. |
| **Muhammad Ar Raafi Fadhlil Iskandar & Aditya Antariksa**<br>*System Analyst & Technical Writer* | • Merumuskan analisis masalah, kebutuhan pengguna, dan batasan ruang lingkup sistem.<br>• Merancang arsitektur sistem, alur kerja pengguna dan interaksi agen (*user & agent workflow*), serta skema basis data/ERD.<br>• Menyusun dokumentasi proposal teknis secara menyeluruh sesuai ketentuan format kompetisi.<br>• Melakukan pengecekan kualitas akhir (*quality control*) agar kesesuaian antara fitur aplikasi dan isi proposal terjaga. |

---

## 2. Key Features

Seluruh fitur di bawah ini telah terimplementasi pada backend (`GDGoC_BE`) maupun antarmuka dashboard (`GDGoC_FE`):

- **Akses Multi-Peran & Verifikasi OTP Email** — Pendaftaran perusahaan baru, gabung anggota, kontrol peran berjenjang (Admin, Supervisor, Staff, Executive), pembatasan ruang lingkup divisi (*Sales*, *Procurement*, *Treasury*, *Assets*), serta verifikasi OTP login dan reset kata sandi melalui email.
- **Mode Operasional Adaptif** — Dukungan tiga skala organisasi yang menyesuaikan kompleksitas menu dan aturan kontrol: *Lean* (UMKM), *Growth* (Menengah), dan *Enterprise* (Besar hingga 12 divisi).
- **Buku Besar *Double-Entry* & *Dual-Approval*** — Pencatatan jurnal berimbang dengan alur status bertahap dari draf, peninjauan berjenjang oleh Supervisor dan Admin, penolakan disertai alasan, hingga pembalikan (*reversal*) untuk jurnal yang sudah terposting secara permanen.
- **Sub-Ledger AR/AP, Kasir & Aset Tetap** — Pengelolaan terpisah untuk bagan akun (COA), periode fiskal, data mitra/pelanggan/pemasok, faktur piutang & utang, pembayaran dan alokasi, akun bank, transaksi rekonsiliasi, serta pencatatan aset tetap beserta penyusutannya.
- **Riwayat Revisi & Permintaan Perubahan** — Setiap pengajuan edit/hapus data oleh Supervisor masuk ke antrean persetujuan Admin lengkap dengan pelacakan versi revisi dan notifikasi dalam aplikasi.
- **Laporan Keuangan & Arus Kas Kuartalan** — Ringkasan keuangan eksekutif, grafik laporan, perhitungan arus kas kuartalan deterministik, dan fitur ekspor laporan keuangan.
- **AI Auditor, Pendeteksi Anomali & Tanya-Jawab Berpagar** — Pemeriksaan otomatis atas snapshot data keuangan menggunakan aturan audit berversi dan verifikasi silang terhadap angka asli basis data, dilengkapi antarmuka obrolan *read-only* untuk menanyakan hasil audit.
- **Proyeksi Arus Kas 1 Kuartal (90 Hari)** — Simulasi tiga skenario arus kas (*conservative*, *base*, *optimistic*) yang dihitung secara matematis di backend, diperkaya narasi analisis AI berlabel estimasi.
- **Manajemen Tugas & Notifikasi Operasional** — Pembagian tugas tim, peringatan progres, pengajuan hasil kerja, persetujuan Admin, serta lonceng notifikasi aktivitas terbaru.
- **Pengaturan AI & Kesiapan Tutup Buku** — Panel konfigurasi aturan AI per perusahaan, daftar periksa penutupan periode (*checklist*), serta proses *roll-forward* saldo awal antar periode fiskal.

---

## 3. Tech Stack

| Layer | Teknologi | Keterangan |
| :--- | :--- | :--- |
| **Frontend** | React 19, Vite 8, JavaScript (ES Modules), Oxlint | Single Page Application dengan *lazy-loading* per modul dashboard |
| **Backend** | Go (`go 1.26.0`), `net/http` (`ServeMux`), `pgx/v5`, `godotenv` | REST API modular dengan middleware Auth, RBAC, Cache TTL, CORS, dan Logger |
| **Database (Ledger)** | Supabase (PostgreSQL) | Buku besar *double-entry*, trigger keseimbangan & *immutability*, Row Level Security (RLS), `NUMERIC(18, 2)` |
| **Auth & Identity** | Firebase Authentication & Cloud Firestore (`firebase-admin-go/v4`) | Verifikasi ID token, manajemen keanggotaan, antrean perubahan, tugas, dan notifikasi |
| **Email Service** | Resend REST API | Pengiriman kode OTP login/reset kata sandi & notifikasi rotasi kode dengan *idempotency key* |
| **AI & Grounding** | Google Gemini API (`gemini-2.5-flash` default) | Structured JSON Output, aturan modular berversi (`internal/ai/rules/v1.0.0/`), dan verifier anti-halusinasi |
| **Infrastruktur & Deploy** | Docker (Alpine multi-stage), Railway (Backend), Vercel (Frontend) | Konfigurasi tersedia di `GDGoC_BE/Dockerfile`, `GDGoC_BE/railway.toml`, dan `GDGoC_FE/vercel.json` |

---

## 4. System Prerequisites

Pastikan lingkungan lokal Anda memenuhi versi minimum berikut sebelum menjalankan proyek:

| Alat / Runtime | Versi Minimum | Keterangan |
| :--- | :--- | :--- |
| **Go** | `1.26.0` | Wajib sesuai `GDGoC_BE/go.mod` |
| **Node.js** | `20.19+` atau `22.12+` | `[Verifikasi versi pasti]` — direkomendasikan untuk Vite 8 & React 19 |
| **npm** | `10+` | Bawaan Node.js untuk mengelola dependensi `GDGoC_FE` |
| **Git** | Terbaru | Untuk mengelola dan mengkloning repositori |
| **Supabase CLI** *(opsional)* | Terbaru | Dijalankan via `npx supabase` untuk push migrasi SQL |
| **Docker** *(opsional)* | `24+` | Untuk membangun dan menguji container produksi backend |

### Layanan Eksternal yang Dibutuhkan
- Project **Supabase** (PostgreSQL)
- Project **Firebase** (Authentication & Cloud Firestore + *Service Account JSON*)
- Akun **Resend** (API key & domain pengirim terverifikasi untuk mode produksi)
- **Google Gemini API Key** (dari Google AI Studio untuk fitur AI Auditor, Chat, & Forecast)

---

## 5. Environment Variables

> [!IMPORTANT]
> Gunakan hanya *placeholder* non-sensitif di repositori publik. **Jangan pernah meng-commit** berkas `.env`, `firebase-service-account.json`, private key, atau API key asli.

### A. Backend (`GDGoC_BE/.env`)

Salin dari `GDGoC_BE/.env.example`:

```env
# Aplikasi
APP_ENV=development
APP_PORT=8080
# Catatan: Railway/Cloud otomatis menyuntikkan PORT (prioritas lebih tinggi dari APP_PORT)

# Supabase PostgreSQL (gunakan Transaction/Session Pooler URL untuk stabilitas IPv4)
DATABASE_URL=postgresql://postgres:YOUR_DB_PASSWORD@db.YOUR_PROJECT_REF.supabase.co:5432/postgres?sslmode=require

# CORS (pisahkan dengan koma; sesuaikan domain frontend saat produksi)
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173

# Firebase Admin SDK, Firestore & Cache Keanggotaan
FIREBASE_PROJECT_ID=your_firebase_project_id
# Untuk lokal: arahkan ke file JSON lokal (sudah di-ignore oleh .gitignore)
FIREBASE_CREDENTIALS_FILE=./secrets/firebase-service-account.json
# Untuk cloud/Railway: isi string JSON utuh atau base64 (kosongkan jika memakai file lokal)
FIREBASE_CREDENTIALS_JSON=
MEMBER_CACHE_TTL_SECONDS=60

# Resend Email & Verifikasi OTP
RESEND_API_KEY=re_your_resend_api_key
RESEND_FROM_EMAIL=no-reply@your-verified-domain.com
OTP_SECRET=replace_with_long_random_secret_string
OTP_TTL_SECONDS=300
OTP_RESEND_COOLDOWN_SECONDS=30

# Legacy opsional (rotasi kode perusahaan)
CODE_PEPPER=replace_with_long_random_pepper_string
ROUTINE_CODE_ROTATION_DAYS=7

# Google Gemini AI Auditor & 1Q Forecaster
AI_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_api_key
AI_MODEL=gemini-2.5-flash
AI_TIMEOUT_SECONDS=45
AI_MAX_RETRIES=2
AI_RULES_DIR=./internal/ai/rules
AI_RULES_VERSION=v1.0.0
FORECAST_HORIZON_DAYS=90
AI_ANOMALY_RISK_THRESHOLD=70
```

### B. Frontend (`GDGoC_FE/.env`)

Salin dari `GDGoC_FE/.env.example`:

```env
VITE_FIREBASE_API_KEY=your_firebase_web_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project_id.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
VITE_API_BASE_URL=http://localhost:8080
```

### Ringkasan Variabel Kritis Produksi (`APP_ENV=production`)

| Variabel | Wajib di Produksi | Catatan Keamanan |
| :--- | :---: | :--- |
| `DATABASE_URL` | Ya | Wajib menggunakan `sslmode=require` |
| `FIREBASE_PROJECT_ID` | Ya | Sesuaikan dengan project Firebase aktif |
| `FIREBASE_CREDENTIALS_JSON` | Ya *(cloud)* | Disarankan diinjeksi lewat secret manager (Railway Variables) |
| `RESEND_API_KEY` | Ya | Gunakan key dengan izin terbatas pengiriman email |
| `RESEND_FROM_EMAIL` | Ya | **Ditolak** jika masih memakai `onboarding@resend.dev` di produksi |
| `OTP_SECRET` / `CODE_PEPPER` | Ya | String acak panjang dan unik per environment |
| `GEMINI_API_KEY` | Disarankan | Diperlukan agar fitur AI Auditor, Chat, dan Narasi Forecast aktif |

---

## 6. Getting Started

### Menjalankan dengan Docker (Recommended)

Cara tercepat untuk menjalankan **backend** dan **frontend** secara bersamaan tanpa perlu menginstal Go maupun Node.js di host. Layanan eksternal (**Supabase PostgreSQL, Firebase Auth/Firestore, Resend, dan Gemini API**) tetap berjalan di luar container dan terhubung melalui environment variable.

1. **Clone repositori**
   ```bash
   git clone https://github.com/0tak-k0s0ng/Aruna.git
   cd Aruna
   ```

2. **Siapkan file `.env` untuk backend dan frontend (Docker Compose)**
   ```bash
   # Backend runtime env
   cp GDGoC_BE/.env.example GDGoC_BE/.env

   # Frontend build-time env (dibaca oleh docker-compose.yml)
   cp .env.example .env
   ```
   Lengkapi nilai di `GDGoC_BE/.env` (termasuk `DATABASE_URL`, `FIREBASE_*`, `RESEND_*`, dan `GEMINI_API_KEY`) serta variabel `VITE_*` di `.env` root.  
   Jika menggunakan file JSON service account lokal, letakkan di `GDGoC_BE/secrets/firebase-service-account.json` (otomatis di-mount *read-only* oleh Compose dan **tidak pernah masuk ke Docker image**).

3. **Bangun dan jalankan semua service**
   ```bash
   docker compose up --build
   ```

4. **Akses aplikasi**
   - **Frontend (Web App):** `http://localhost:3000`
   - **Backend (REST API):** `http://localhost:8080`
   - **Health Check:** `http://localhost:8080/health`

> [!IMPORTANT]
> Variabel **`VITE_*`** disuntikkan oleh Vite saat **build time** (bukan *runtime*). Jika Anda mengubah `VITE_API_BASE_URL` atau kredensial `VITE_FIREBASE_*` di `.env`, jalankan ulang **`docker compose up --build`** agar perubahan masuk ke bundle frontend.

---

### Menjalankan Tanpa Docker (Manual / Lokal)

#### Langkah 1 — Kloning Repositori

Jika mengkloning langsung dari repositori terpisah:

```bash
mkdir anara && cd anara
git clone https://github.com/icalxxz/aruna.git GDGoC_BE
git clone https://github.com/Nartzero/Aruna_FE.git GDGoC_FE
```

### Langkah 2 — Konfigurasi Lingkungan & Migrasi Database (Backend)

```bash
cd GDGoC_BE

# 1. Salin template environment variable lalu lengkapi nilainya
cp .env.example .env

# 2. Letakkan service account Firebase secara lokal (folder secrets/ sudah masuk .gitignore)
mkdir -p secrets
# Salin firebase-service-account.json milik Anda ke ./secrets/firebase-service-account.json

# 3. Terapkan seluruh migrasi skema & kebijakan RLS ke Supabase PostgreSQL
npx supabase db push --remote
```

Daftar migrasi yang akan dijalankan berurutan dari `GDGoC_BE/supabase/migrations/`:
1. `20261220140001_init_ledger_schema.sql` — Skema inti *double-entry ledger*, trigger validasi & *immutability*
2. `20261220140002_rls_policies.sql` — Kebijakan Row Level Security (isolasi tenant)
3. `20261220140003_ai_forecast_runs.sql` — Penyimpanan hasil proyeksi arus kas 1Q
4. `20261220140004_sub_ledger_schema.sql` — Sub-ledger AR/AP, pembayaran, rekonsiliasi bank, & aset tetap
5. `20261225180001_enterprise_expansion_schema.sql` — Mode operasional, RBAC queue, checklist periode, & AI Tracer
6. `20261228180001_subledger_workflow_revisions.sql` — Alur revisi dan *optimistic locking* sub-ledger
7. `20261228190001_gatekeeper_workflow_statuses.sql` — Status persetujuan berjenjang (*gatekeeper*)
8. `20261228194501_fiscal_period_lifecycle.sql` — Siklus hidup periode fiskal

> [!NOTE]
> *Saat ini belum ada berkas seed otomatis terpisah di dalam repositori. Data awal perusahaan dan akun Admin dibuat melalui alur pendaftaran (`POST /api/v1/auth/bootstrap`) pada aplikasi. `[Tambahkan instruksi seed jika tim menyiapkan skrip SQL demo]`.*

### Langkah 3 — Jalankan Backend Secara Lokal

```bash
# Masih di dalam folder GDGoC_BE
go mod tidy
go build ./...
go test -v ./internal/...
go run ./cmd/api
```

Server API akan berjalan di `http://localhost:8080`.

### Langkah 4 — Instal & Jalankan Frontend Secara Lokal

Buka terminal baru:

```bash
cd GDGoC_FE

# 1. Salin template environment variable lalu lengkapi kredensial Firebase Web
cp .env.example .env

# 2. Instal dependensi
npm install

# 3. Jalankan dev server Vite
npm run dev
```

Buka browser ke `http://localhost:5173`. Untuk memeriksa kualitas kode & build produksi:

```bash
npm run lint
npm run build
```

---

## 7. Usage Example

### A. Verifikasi Kesiapan Server (Public Endpoints)

```bash
# Status dasar server, koneksi DB, dan konfigurasi Firebase
curl -s http://localhost:8080/health

# Ping live PostgreSQL
curl -s http://localhost:8080/health/db

# Cek status AI rules, checksum SHA-256, model aktif, dan konfigurasi email (tanpa membocorkan secret)
curl -s http://localhost:8080/api/v1/ai/status
```

### B. Alur Inti: Buat Draft Jurnal → Ajukan → *Dual-Approval*

Seluruh endpoint `/api/v1/*` yang terproteksi membutuhkan header `Authorization: Bearer <FIREBASE_ID_TOKEN>`.

```bash
# 1. Membuat draft jurnal double-entry (total debit wajib sama dengan total kredit)
curl -X POST http://localhost:8080/api/v1/journals \
  -H "Authorization: Bearer <FIREBASE_ID_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "period_id": "<PERIOD_UUID>",
    "journal_number": "JRN-2026-0001",
    "entry_date": "2026-12-29T00:00:00Z",
    "description": "Penerimaan pembayaran piutang pelanggan",
    "lines": [
      { "account_id": "<CASH_ACCOUNT_UUID>", "debit": 150000000, "credit": 0, "description": "Kas masuk" },
      { "account_id": "<AR_ACCOUNT_UUID>", "debit": 0, "credit": 150000000, "description": "Pelunasan piutang" }
    ]
  }'

# 2. Mengajukan jurnal untuk peninjauan
curl -X POST http://localhost:8080/api/v1/journals/<JOURNAL_ID>/submit \
  -H "Authorization: Bearer <FIREBASE_ID_TOKEN>"

# 3. Persetujuan oleh Supervisor / Admin
curl -X POST http://localhost:8080/api/v1/journals/<JOURNAL_ID>/approve \
  -H "Authorization: Bearer <APPROVER_ID_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "decision": "approved",
    "review_note": "Bukti transaksi dan akun tujuan sudah sesuai."
  }'
```

### C. Alur Inti: Simulasi Proyeksi Arus Kas 1 Kuartal (90 Hari)

```bash
curl -X POST http://localhost:8080/api/v1/forecasts/1q \
  -H "Authorization: Bearer <ADMIN_OR_SUPERVISOR_ID_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "period_id": "<PERIOD_UUID>",
    "horizon_days": 90,
    "opening_cash": "500000000.00",
    "scheduled_ar": "250000000.00",
    "scheduled_ap": "120000000.00",
    "fixed_opex": "180000000.00"
  }'
```

Respons akan mengembalikan tiga skenario deterministik (*conservative*, *base*, *optimistic*), hash snapshot `data_sha256`, serta narasi analisis Gemini yang berlabel estimasi.

---

## 8. Demo Credentials

> [!WARNING]
> **Jangan pernah mencantumkan kredensial akun produksi di repositori publik.** Bagian ini khusus untuk akun *sandbox* evaluasi juri.

Saat ini kredensial demo evaluasi **belum disimpan** di dalam repositori. Silakan isi tabel di bawah ini sebelum penjurian atau arahkan juri ke halaman pendaftaran mandiri pada lingkungan sandbox.

| Peran Evaluasi | Email Akun Sandbox | Kata Sandi Demo | Akses / Skenario Uji |
| :--- | :--- | :--- | :--- |
| **Admin** | `[ISI_EMAIL_DEMO_ADMIN]` | `[ISI_PASSWORD_DEMO_ADMIN]` | Akses penuh, kelola anggota, AI settings, final approval |
| **Supervisor** | `[ISI_EMAIL_DEMO_SUPERVISOR]` | `[ISI_PASSWORD_DEMO_SUPERVISOR]` | Review jurnal/sub-ledger, AI Auditor, 1Q Forecast |
| **Staff** | `[ISI_EMAIL_DEMO_STAFF]` | `[ISI_PASSWORD_DEMO_STAFF]` | Input draft jurnal & dokumen sesuai *scope* divisi |

### Alternatif Pengujian Mandiri
1. Buka URL demo frontend (`[ISI_URL_DEMO_FRONTEND]`).
2. Daftar menggunakan email uji coba milik Anda untuk membuat ruang kerja perusahaan baru (*bootstrap Admin*).
3. Pilih mode operasional (*Lean*, *Growth*, atau *Enterprise*) untuk menjelajahi fitur sesuai skala organisasi.
4. *(Opsional)* Tambahkan keterangan apakah OTP login sandbox dimatikan atau menggunakan alamat email aktif agar juri tidak terhambat saat masuk.

---

## 9. License & Acknowledgments

### Lisensi

Proyek ini dilisensikan di bawah **MIT License**. Lihat berkas [LICENSE](./LICENSE) untuk rincian lengkap.

### Ucapan Terima Kasih & Kredit
- **Komunitas & Penyelenggara Event** — Terima kasih kepada `[ISI_NAMA_EVENT_ATAU_KOMUNITAS — mis. GDGoC IPB]` atas wadah kompetisi, bimbingan, dan proses peninjauan proyek.
- **Tim Pengembang Anara**:
  - **Muhammad Nauval Raihan & Faishal Candra Adilah** (*Full-Stack & AI Developer*) — koordinasi pengembangan, frontend React/Vite, backend & basis data Firebase/Supabase PostgreSQL, integrasi Gemini 2.5 Flash (AI Auditor & Business Insight Agent), *testing*, serta *deployment* ke Vercel.
  - **Muhammad Ar Raafi Fadhlil Iskandar & Aditya Antariksa** (*System Analyst & Technical Writer*) — analisis masalah/kebutuhan/ruang lingkup, perancangan arsitektur sistem, *user & agent workflow*, skema basis data/ERD, penyusunan proposal teknis, dan *quality control*.
- **Library & Layanan Pendukung**:
  - [Go](https://go.dev/) & [`jackc/pgx`](https://github.com/jackc/pgx) untuk API dan koneksi PostgreSQL berkinerja tinggi
  - [React](https://react.dev/), [Vite](https://vitejs.dev/), & [Oxlint](https://oxc.rs/) untuk antarmuka web modern
  - [Supabase](https://supabase.com/) untuk PostgreSQL & Row Level Security
  - [Firebase](https://firebase.google.com/) untuk autentikasi & Cloud Firestore
  - [Resend](https://resend.com/) untuk pengiriman email transaksional OTP
  - [Google Gemini API](https://ai.google.dev/) untuk kapabilitas AI Auditor dan narasi proyeksi arus kas
  - [Railway](https://railway.app/) & [Vercel](https://vercel.com/) untuk platform deployment
