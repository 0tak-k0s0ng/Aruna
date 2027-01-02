# AI Integration Specification — Aruna (`aruna_V.1.0.0`)

Dokumen ini berisi hasil audit teknis integrasi AI yang terverifikasi langsung pada kode sumber dan konfigurasi di workspace `D:\aruna_V.1.0.0`.

> **Catatan cakupan direktori:**
> - `GDGoC_BE/` — Backend Go (`net/http`, `pgx/v5`, Firebase Admin SDK & Firestore, klien REST multi-provider AI). Berisi seluruh implementasi AI, agent, verifier, dan rules.
> - `GDGoC_FE/` — Frontend React 19 + Vite 8. Berisi komponen UI AI Auditor, AI Audit Agent, Business Insight Chat, dan Pengaturan AI.
> - `GDGoC_FE/GDG-IPB/` — **TBD / Tidak ditemukan** integrasi AI. Direktori hanya berisi satu berkas `GDGoC_FE/GDG-IPB/.gitattributes`. Tidak ada folder `GDG-IPB/` di root workspace.

---

## 1. Ringkasan Arsitektur & Alur Data

Integrasi AI di Aruna berjalan terpusat melalui backend Go (`GDGoC_BE`), tanpa panggilan langsung dari browser ke provider LLM. Semua kalkulasi keuangan dilakukan secara deterministik di Go/PostgreSQL; AI hanya menerima snapshot data yang sudah dihitung dan (untuk alur Audit) melewati gerbang verifikasi anti-halusinasi sebelum disimpan.

```mermaid
flowchart LR
    FE["GDGoC_FE<br/>React 19 + Vite 8<br/>(AuditAITab, AuditAgentPanel,<br/>BusinessInsightChat, AISettingsPanel)"]
    BE["GDGoC_BE<br/>Go net/http API<br/>(routes.go + Controllers)"]
    FS["Firebase Auth & Firestore<br/>(ID Token, RBAC,<br/>company_ai_settings, tasks)"]
    PG["Supabase PostgreSQL<br/>(ai_audit_runs, ai_audit_findings,<br/>ai_forecast_runs, ai_agent_runs,<br/>ledger & cashflow)"]
    AI["External AI Provider REST API<br/>Default: Google Gemini<br/>Opsional: OpenAI, Groq,<br/>OpenRouter, Anthropic"]
    RS["Resend REST API<br/>(Email OTP & Event Alert)"]

    FE -- "HTTPS + Bearer Firebase ID Token" --> BE
    BE -- "Verify ID Token & Load Settings/Tasks" --> FS
    BE -- "Deterministic Snapshot & Persist Runs" --> PG
    BE -- "REST JSON / Tool Calling" --> AI
    BE -- "Notification / STALE Alert" --> RS
```

### 1.1 Lima Alur AI Terverifikasi

1. **Grounded AI Auditor** (`POST /api/v1/audits/run`)
   - **Frontend:** `GDGoC_FE/src/components/dashboard/AuditAITab.jsx` (`handleRunAudit`, L76-97) memanggil `runAudit` di `GDGoC_FE/src/services/apiService.js` (L593-599).
   - **Backend:** `GDGoC_BE/internal/controllers/audit_controller.go` (`RunAudit`, L206-258) → `cashflowSvc.GetQuarterly` (snapshot deterministik + `data_sha256`) → `resolveCompanyAI` (BYOK Gemini & custom rules dari Firestore jika aktif) → `auditSvc.RunAuditWithConfig` (`GDGoC_BE/internal/services/audit_service.go`, L53-161).
   - **AI Provider:** `GeminiClient.GenerateAudit` (`GDGoC_BE/internal/ai/client.go`, L80-133).
   - **Guardrail & Penyimpanan:** Output wajib lolos `ai.VerifyAuditOutput` (`GDGoC_BE/internal/ai/verifier.go`, L39-72), lalu disimpan secara atomik ke PostgreSQL tabel `ai_audit_runs` & `ai_audit_findings` via `PostgresAuditRepo.SaveAuditRun` (`GDGoC_BE/internal/repositories/audit_repo.go`, L25-75).

2. **AI Chat Read-Only & Business Insight Chat** (`POST /api/v1/ai/chat`)
   - **Frontend:**
     - `GDGoC_FE/src/components/dashboard/AuditAITab.jsx` (`handleSendChat`, L119-148)
     - `GDGoC_FE/src/components/dashboard/BusinessInsightChat.jsx` (`handleSend`, L304-366) — menambahkan konteks KPI/neraca/antrean dari dashboard ke string pertanyaan (`buildContextualQuestion`, L26-59) dan mem-parsing respons via `GDGoC_FE/src/utils/parseAiResponse.js`.
     - Keduanya memanggil `askAIChat` (`GDGoC_FE/src/services/apiService.js`, L642-647).
   - **Backend:** `AuditController.Chat` (`GDGoC_BE/internal/controllers/audit_controller.go`, L377-545) mengumpulkan konteks resmi (`audit_run`, `findings`, `cashflow_snapshot`, `financial_report`), memanggil `effectiveGemini.GenerateChat` (`GDGoC_BE/internal/ai/client.go`, L136-158).
   - **Penyimpanan:** **Tidak disimpan** ke DB (stateless read-only; riwayat chat hanya berada di React state browser).

3. **AI Audit Agent (Human-in-the-Loop Tool Calling)** (`POST /api/v1/agent/runs`, `GET /api/v1/agent/runs`, `POST /api/v1/agent/runs/{id}/review`)
   - **Frontend:** `GDGoC_FE/src/components/dashboard/AuditAgentPanel.jsx` memanggil `listAgentRuns`, `startAgentRun`, `reviewAgentRun` (`GDGoC_FE/src/services/apiService.js`, L1075-1087).
   - **Backend:** `AgentController` (`GDGoC_BE/internal/controllers/agent_controller.go`, L24-129) → `AuditAgent.Run` (`GDGoC_BE/internal/services/audit_agent.go`, L26-152) → memanggil `GeminiClient.NextAgentCall` secara berurutan (`GDGoC_BE/internal/ai/agent_calls.go`, L18-108 atau `GDGoC_BE/internal/ai/providers.go`, L139-197 untuk provider eksternal).
   - **Penyimpanan:** Riwayat run di PostgreSQL tabel `ai_agent_runs` (`GDGoC_BE/supabase/migrations/20261230120000_ai_agent_runs.sql`, `GDGoC_BE/internal/repositories/agent_runs.go`). Saat Admin menyetujui (`decision: "approve"`), tugas dibuat di **Firestore** melalui `c.Tasks.SaveTask` (`agent_controller.go`, L114-119).

4. **1Q Cashflow Forecast + Narasi AI** (`POST /api/v1/forecasts/1q`, `GET /api/v1/forecasts/{id}`)
   - **Frontend:** **TBD / Tidak ditemukan** pemanggil endpoint `/api/v1/forecasts/1q` di `GDGoC_FE/src/services/apiService.js` maupun `GDGoC_FE/src/components/dashboard/CashflowForecastTab.jsx` (komponen hanya memanggil `getQuarterlyCashflow` ke `/api/v1/cashflow/quarterly`).
   - **Backend:** `ForecastController.Create1Q` (`GDGoC_BE/internal/controllers/forecast_controller.go`, L69-221) menghitung skenario deterministik menggunakan `services.ComputeDeterministic1Q` (`GDGoC_BE/internal/services/forecast_service.go`, L57-105), lalu opsional memanggil `effectiveGenerator.GenerateChat` untuk narasi berlabel estimasi.
   - **Penyimpanan:** PostgreSQL tabel `ai_forecast_runs` (`GDGoC_BE/supabase/migrations/20261220140003_ai_forecast_runs.sql`, `GDGoC_BE/internal/repositories/forecast_repo.go`).

5. **Enterprise AI Tracer & Rules (In-Memory)** (`/api/v1/ai-traces/*`)
   - **Backend:** `EnterpriseController` (`GDGoC_BE/internal/controllers/enterprise_controller.go`, L223-336) → `EnterpriseService` (`GDGoC_BE/internal/services/enterprise_service.go`, L440-599).
   - **AI Provider:** **Tidak memanggil LLM** — hanya mencatat metadata trace (`StateHash`, `TraceDepth`, `Summary`), findings, dan invalidasi `STALE` di memori (`map[...]`). Jika mode `enterprise` dan trace menjadi `STALE`, dapat mengirim alert email via Resend (`InvalidateStaleTraces`, L524-552).
   - **Penyimpanan:** In-memory Go maps pada `EnterpriseService` (tidak persisten lintas restart).
   - **Frontend:** **TBD / Tidak ditemukan** pemanggil endpoint `/api/v1/ai-traces/*` di `GDGoC_FE/src/services/apiService.js`.

6. **Pengaturan AI Perusahaan (BYOK & Aturan Kustom)** (`GET /api/v1/ai/settings`, `PUT /api/v1/ai/settings`, `DELETE /api/v1/ai/settings/rules`)
   - **Frontend:** `GDGoC_FE/src/components/dashboard/AISettingsPanel.jsx` memanggil `getAISettings`, `updateAISettings`, `resetAICustomRules` (`GDGoC_FE/src/services/apiService.js`, L382-411).
   - **Backend:** `AISettingsController` (`GDGoC_BE/internal/controllers/ai_settings_controller.go`, L46-248).
   - **Penyimpanan:** Firestore collection `company_ai_settings/{company_id}` (didefinisikan di komentar `ai_settings_controller.go` L15 dan model `GDGoC_BE/internal/models/ai_settings.go` L38).

---

## 2. Model AI yang Dipakai

| Provider | Model Default / Env | Tier / Mode Penggunaan | Parameter Generasi | Lokasi File & Baris / Fungsi |
| :--- | :--- | :--- | :--- | :--- |
| `gemini` *(default)* | `gemini-2.5-flash` (fallback default) atau `AI_MODEL` | Structured JSON Audit (`GenerateAudit`) | `temperature: 0.0`, `responseMimeType: "application/json"`, `responseSchema` dari `v1.0.0/response_schema.json` | `GDGoC_BE/internal/config/env.go` L71; `GDGoC_BE/internal/ai/client.go` L35-37, L104-116 |
| `gemini` *(default)* | `gemini-2.5-flash` atau `AI_MODEL` | Read-only Chat & Narasi Forecast (`GenerateChat`) | `temperature: 0.1`, tanpa `maxOutputTokens` eksplisit | `GDGoC_BE/internal/ai/client.go` L136-158 |
| `gemini` *(default)* | `gemini-2.5-flash` atau `AI_MODEL` | Tool-Calling Agent (`NextAgentCall`) | `functionCallingConfig.mode = "ANY"`, `allowedFunctionNames = allowed` | `GDGoC_BE/internal/ai/agent_calls.go` L18-108 |
| `openai` | `AI_PROVIDER_MODEL` *(wajib bila `AI_PROVIDER=openai`)* | Audit, Chat, Forecast, Agent | Chat: tanpa `temperature`/`max_tokens` eksplisit; Agent: `tool_choice: "required"` | `GDGoC_BE/internal/ai/providers.go` L22, L31-34, L78-89, L156-160 |
| `groq` | `AI_PROVIDER_MODEL` *(contoh di doc: `llama-3.3-70b-versatile`)* | Audit, Chat, Forecast, Agent | Sama seperti adaptor OpenAI-compatible | `GDGoC_BE/internal/ai/providers.go` L23; `GDGoC_BE/doc/AI_PROVIDERS.md` L13 |
| `openrouter` | `AI_PROVIDER_MODEL` | Audit, Chat, Forecast, Agent | Sama seperti adaptor OpenAI-compatible | `GDGoC_BE/internal/ai/providers.go` L24 |
| `anthropic` | `AI_PROVIDER_MODEL` | Audit, Chat, Forecast, Agent | Chat: `max_tokens: 4096`; Agent: `max_tokens: 1024`, `tool_choice: {"type": "any"}`; tanpa `temperature` eksplisit | `GDGoC_BE/internal/ai/providers.go` L25, L82-86, L155-158 |

**Catatan tambahan:**
- Label UI `GDGoC_FE/src/components/dashboard/AISettingsPanel.jsx` L207 & L208 menampilkan teks statis `"Gemini 2.5 Flash"` sebagai fallback pesan ketika `server_provider === 'gemini'` dan tidak memakai custom API key.
- Konfigurasi BYOK per perusahaan (`company_ai_settings.gemini_api_key`) **hanya aktif** ketika server provider adalah `gemini` (`GDGoC_BE/internal/controllers/audit_controller.go` L173; `GDGoC_BE/internal/controllers/forecast_controller.go` L142).
- `AuditAgent` (`GDGoC_BE/cmd/api/main.go` L227-232) **selalu** memakai `geminiClient` level server, tidak memanggil `resolveCompanyAI` (BYOK/custom rules perusahaan tidak berlaku di AI Audit Agent).

---

## 3. Daftar API Eksternal, SDK, MCP Server, Webhook, dan Tool

### 3.1 API Eksternal & SDK

| Layanan | Endpoint / Base URL | Env Var / Auth | Timeout & Retry | Fallback | Lokasi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google Gemini REST API** (tanpa SDK Go resmi) | `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent` | `GEMINI_API_KEY`; Audit/Chat memakai query param `?key=...`; Agent memakai header `x-goog-api-key` | Timeout `AI_TIMEOUT_SECONDS` (default `45s`). Audit/Chat: retry `AI_MAX_RETRIES` (default `2`) untuk HTTP `429`/`>=500`/network error dengan linear backoff `attempt * 300ms`. **Agent: tanpa retry.** | Error dikembalikan ke controller (`502` di Audit/Chat, `422` di Agent). Di Forecast: fallback ke teks statis `"Narasi AI tidak tersedia; gunakan angka simulasi deterministik di atas sebagai estimasi."` | `GDGoC_BE/internal/ai/client.go` L14, L160-232; `GDGoC_BE/internal/ai/agent_calls.go` L61-108; `GDGoC_BE/internal/controllers/forecast_controller.go` L137, L169 |
| **OpenAI Chat Completions** | `https://api.openai.com/v1/chat/completions` | `AI_API_KEY` via `Authorization: Bearer <key>` | Timeout `AI_TIMEOUT_SECONDS` (default `45s`). **Tanpa retry.** | Tidak ada fallback antar provider | `GDGoC_BE/internal/ai/providers.go` L22, L47-76 |
| **Groq (OpenAI-compatible)** | `https://api.groq.com/openai/v1/chat/completions` | `AI_API_KEY` via `Authorization: Bearer <key>` | Timeout `AI_TIMEOUT_SECONDS` (default `45s`). **Tanpa retry.** | Tidak ada fallback antar provider | `GDGoC_BE/internal/ai/providers.go` L23, L47-76 |
| **OpenRouter (OpenAI-compatible)** | `https://openrouter.ai/api/v1/chat/completions` | `AI_API_KEY` via `Authorization: Bearer <key>` | Timeout `AI_TIMEOUT_SECONDS` (default `45s`). **Tanpa retry.** | Tidak ada fallback antar provider | `GDGoC_BE/internal/ai/providers.go` L24, L47-76 |
| **Anthropic Messages API** | `https://api.anthropic.com/v1/messages` | `AI_API_KEY` via `x-api-key` + `anthropic-version: 2023-06-01` | Timeout `AI_TIMEOUT_SECONDS` (default `45s`). **Tanpa retry.** | Tidak ada fallback antar provider | `GDGoC_BE/internal/ai/providers.go` L25, L48-60 |
| **Resend REST API** (Email OTP & alert STALE trace) | `https://api.resend.com/emails` | `RESEND_API_KEY` via `Authorization: Bearer <key>`, `Idempotency-Key` header | Timeout hardcoded `15s`. **Tanpa retry.** | Error di-ignore (`_, _ = ...`) pada `EnterpriseService.InvalidateStaleTraces` & `SubmitRoleChangeRequest` | `GDGoC_BE/internal/services/email_service.go` L17, L34, L84-97, L181-194; `GDGoC_BE/internal/services/enterprise_service.go` L270, L544 |
| **Firebase Auth & Cloud Firestore SDK** | Google Cloud / Firebase (`firebase.google.com/go/v4 v4.23.0`, `cloud.google.com/go/firestore v1.29.2`) | `FIREBASE_PROJECT_ID`, `FIREBASE_CREDENTIALS_FILE` atau `FIREBASE_CREDENTIALS_JSON` | Default SDK | Jika init gagal saat startup, log warning dan fitur terkait berjalan non-aktif (`nil`) | `GDGoC_BE/go.mod` L6-7; `GDGoC_BE/cmd/api/main.go` L63-86 |
| **Supabase PostgreSQL** | `github.com/jackc/pgx/v5 v5.13.0` | `DATABASE_URL` | Default `pgxpool` | Jika koneksi gagal saat startup, log warning; `AgentController` tidak diregistrasi (`nil`) | `GDGoC_BE/go.mod` L8; `GDGoC_BE/cmd/api/main.go` L50-61, L227-232 |
| **Firebase Web SDK** (Frontend) | `firebase ^13.5.1` | `VITE_FIREBASE_*` | Default SDK (single-flight token refresh di `apiService.js`) | Fallback ke `fallbackToken` | `GDGoC_FE/package.json` L13; `GDGoC_FE/src/services/apiService.js` L15-39 |

### 3.2 MCP Server & Webhook

- **MCP Server:** **TBD / Tidak ditemukan** di kode maupun konfigurasi workspace.
- **Webhook (inbound maupun outbound):** **TBD / Tidak ditemukan** di kode maupun konfigurasi workspace.

### 3.3 Daftar Tool yang Dipanggil oleh AI Audit Agent

Didefinisikan di `GDGoC_BE/internal/ai/agent_calls.go` (L28-52), `GDGoC_BE/internal/ai/providers.go` (L124-137), dan dieksekusi oleh `GDGoC_BE/internal/services/audit_agent.go` (L39-151):

| Nama Tool | Parameter | Aksi Backend |
| :--- | :--- | :--- |
| `plan_tasks` | `steps` (string, wajib, dipisahkan koma) | Wajib menjadi panggilan pertama. Harus berisi tepat 4 langkah: `(get_journals, calculate_cashflow)` dalam urutan apa pun, lalu `analyze_financial_metrics`, lalu `propose_review_task` atau `finish`. |
| `get_journals` | — | Memanggil `a.Journals.ListJournals(ctx, company)` dan menghitung jurnal `approved_posted` / `posted` untuk periode terkait. |
| `calculate_cashflow` | — | Memanggil `a.Cashflow.GetQuarterly(ctx, company, period)` (deterministik). |
| `analyze_financial_metrics` | — | Memanggil `a.Cashflow.GetQuarterly(ctx, company, period)` lalu membuat ringkasan statis berbasis apakah `NetCashflow < 0`. |
| `propose_review_task` | `title` (3-200 karakter, wajib), `reason` (3-3000 karakter, wajib) | Mengubah status run menjadi `pending_review` untuk ditinjau Admin (`approve`/`reject`/`revise`). |
| `finish` | — | Mengakhiri pemeriksaan dengan status `completed` tanpa usulan tugas. |

---

## 4. Prompt Engineering, Schema Output/Tool-Calling, dan Guardrails

### 4.1 Prompt & Rules Berversi

File aturan dimuat saat startup oleh `ai.LoadRules` (`GDGoC_BE/internal/ai/loader.go`, L33-106) dari `GDGoC_BE/internal/ai/rules/`:

- `GDGoC_BE/internal/ai/rules/manifest.json` — menunjuk `active_version: "v1.0.0"`, `effective_date: "2026-12-20"`.
- `GDGoC_BE/internal/ai/rules/v1.0.0/system_rules.md` — 6 aturan inti Bahasa Indonesia:
  1. Grounding mutlak ke snapshot + `data_sha256`.
  2. Larangan fabrikasi ID transaksi/jurnal/nominal.
  3. Larangan menghitung ulang saldo/arus kas akhir.
  4. Kepatuhan audit & immutability (larang saran hapus/edit jurnal `posted`, wajib *reversal* & *dual-approval*).
  5. Wajib melabeli proyeksi 1Q sebagai **estimasi / skenario**.
  6. Wajib mematuhi `response_schema.json`.
- `GDGoC_BE/internal/ai/rules/v1.0.0/audit_policy.json` — `anomaly_risk_threshold: 70`, `require_transaction_id_citation: true`, `allowed_severities` (`low`/`medium`/`high`/`critical`), `allowed_categories` (6 kategori), `max_findings_per_run: 50`.
- `GDGoC_BE/internal/ai/rules/v1.0.0/forecast_policy.json` — `default_horizon_days: 90`, `require_estimate_label: true`, bobot basis points (`conservative`, `base`, `optimistic`).
- Checksum deterministik SHA-256 gabungan seluruh 4 file dihitung di `loader.go` (L79-97) dan dicatat di `ai_audit_runs.rules_sha256` & `ai_forecast_runs.rules_sha256`.

### 4.2 Override Prompt Khusus Chat, Forecast & Agent

- **Chat Read-Only (`buildChatSystemRules`, `GDGoC_BE/internal/controllers/audit_controller.go`, L69-82):** Meng-append instruksi override ke `system_rules.md` agar model mengabaikan JSON schema, menjawab dalam Bahasa Indonesia natural, tidak mengalikan/membagi nominal Rupiah dengan 100, dan tidak menampilkan UUID transaksi mentah kecuali diminta.
- **Kustomisasi Aturan per Perusahaan (`BuildCustomSystemRules`, `GDGoC_BE/internal/models/ai_settings.go`, L76-103):** Meng-append 10 skor kuisioner (skala 1-5) dan `custom_description` (min. 20 karakter) dari Admin ke akhir `baseRules`.
- **Narasi Forecast (`GDGoC_BE/internal/controllers/forecast_controller.go`, L164-168):** Prompt inline meminta ringkasan naratif Bahasa Indonesia dan mewajibkan label `ESTIMASI / SKENARIO` tanpa mengubah angka.
- **AI Audit Agent (`GDGoC_BE/internal/services/audit_agent.go`, L39, L74):** Prompt inline memaksa planner memilih `plan_tasks` terlebih dahulu lalu satu alat yang diperbolehkan di setiap iterasi (maksimal 5 iterasi setelah perencanaan).

### 4.3 Schema Output & Tool-Calling

- **Audit JSON Schema:** `GDGoC_BE/internal/ai/rules/v1.0.0/response_schema.json`
  - Required top-level: `rule_version`, `data_sha256`, `executive_summary`, `reported_net_cashflow`, `findings`.
  - Required per finding: `severity` (enum `low|medium|high|critical`), `category`, `title`, `description`, `transaction_ids` (array string).
- **Tool-Calling Schema:**
  - Gemini (`GDGoC_BE/internal/ai/agent_calls.go`, L28-52): menggunakan `functionDeclarations` + `toolConfig.functionCallingConfig.mode = "ANY"` + `allowedFunctionNames`.
  - OpenAI/Groq/OpenRouter (`GDGoC_BE/internal/ai/providers.go`, L147-160): menggunakan `tools` (`type: "function"`) + `tool_choice: "required"` + `additionalProperties: false`.
  - Anthropic (`GDGoC_BE/internal/ai/providers.go`, L149-158): menggunakan `input_schema` + `tool_choice: {"type": "any"}`.

### 4.4 Guardrails & Anti-Hallucination

1. **Hard Verification Gate (`GDGoC_BE/internal/ai/verifier.go`, L39-72):** `VerifyAuditOutput` menolak dan **tidak menyimpan** hasil audit jika:
   - `rule_version` tidak cocok.
   - `data_sha256` tidak cocok (case-insensitive).
   - `executive_summary` kosong.
   - `reported_net_cashflow` tidak valid atau berbeda dari ground truth Go/SQL (`utils.Money`).
   - Ada `finding` tanpa `transaction_ids`, atau ada `transaction_id` yang tidak ada di allowlist snapshot.
2. **Aritmetika Deterministik:** `ComputeDeterministic1Q` (`GDGoC_BE/internal/services/forecast_service.go`, L57-105) memakai integer minor units + basis points (`applyBps`, tanpa `float64`).
3. **Human-in-the-Loop & Optimistic Locking (Agent):** AI Agent tidak dapat langsung membuat tugas; hanya mengusulkan (`pending_review`). `AgentRunRepo.Update` (`GDGoC_BE/internal/repositories/agent_runs.go`, L53-66) melakukan conditional update `WHERE ... AND status=$5` untuk mencegah race condition.
4. **RBAC & Segregation of Duties (SoD):**
   - Endpoint AI Audit, Chat, Agent Start/List, Forecast, dan AI Settings dibatasi `RoleAdmin` & `RoleSupervisor` (`GDGoC_BE/internal/routes/routes.go`, L258-294).
   - `POST /api/v1/agent/runs/{id}/review`, `PUT /api/v1/ai/settings`, dan `DELETE /api/v1/ai/settings/rules` hanya `RoleAdmin`.
   - `EnterpriseService.ReviewFinding` (`GDGoC_BE/internal/services/enterprise_service.go`, L581-583) melarang pembuat trace menyetujui temuan sendiri (`ErrSelfApprovalForbidden`).
5. **Masking Secret:** `models.CompanyAISettings.GeminiAPIKey` diberi tag `json:"-"` (`GDGoC_BE/internal/models/ai_settings.go`, L42) dan respons API hanya mengirim `masked_api_key`. Endpoint `GET /api/v1/ai/status` hanya mengembalikan boolean `api_key_configured` (`GDGoC_BE/internal/routes/routes.go`, L89-111).

---

## 5. Konfigurasi Env & Rahasia

Hanya mencantumkan **nama variabel** (tanpa nilai sensitif). Sumber: `.env.example`, `docker-compose.yml`, `GDGoC_BE/.env.example`, `GDGoC_FE/.env.example`, `GDGoC_BE/internal/config/env.go`, `GDGoC_BE/internal/ai/providers.go`, dan `GDGoC_BE/doc/AI_PROVIDERS.md`.

### 5.1 Backend (`GDGoC_BE`)

| Nama Variabel | Kategori | Wajib di Prod (`ValidateProduction`) | Catatan |
| :--- | :--- | :---: | :--- |
| `AI_PROVIDER` | AI | Tidak | Default `gemini`. Nilai valid: `gemini`, `openai`, `groq`, `openrouter`, `anthropic` |
| `GEMINI_API_KEY` | AI (Secret) | Tidak | Digunakan saat `AI_PROVIDER=gemini` |
| `AI_MODEL` | AI | Tidak | Default `gemini-2.5-flash` (untuk `gemini`) |
| `AI_API_KEY` | AI (Secret) | Tidak | **Tidak ada di `GDGoC_BE/.env.example`**, dibaca langsung di `providers.go` L31 untuk provider non-Gemini |
| `AI_PROVIDER_MODEL` | AI | Tidak | **Tidak ada di `GDGoC_BE/.env.example`**, dibaca langsung di `providers.go` L31 untuk provider non-Gemini |
| `AI_TIMEOUT_SECONDS` | AI | Tidak | Default `45` |
| `AI_MAX_RETRIES` | AI | Tidak | Default `2` |
| `AI_RULES_DIR` | AI | Tidak | Default `./internal/ai/rules` |
| `AI_RULES_VERSION` | AI | Tidak | Default `v1.0.0` |
| `FORECAST_HORIZON_DAYS` | AI | Tidak | Default `90` |
| `AI_ANOMALY_RISK_THRESHOLD` | AI | Tidak | Default `70` (rentang `0-100`) |
| `APP_ENV`, `APP_PORT`, `PORT` | App | Tidak | `PORT` memiliki prioritas lebih tinggi dari `APP_PORT` |
| `DATABASE_URL` | DB (Secret) | Ya | Koneksi PostgreSQL / Supabase |
| `SUPABASE_URL`, `SUPABASE_KEY` | DB (Legacy) | Tidak | Terdaftar di `GDGoC_BE/.env.example` |
| `CORS_ALLOWED_ORIGINS` | Security | Tidak | Daftar origin dipisah koma |
| `FIREBASE_PROJECT_ID` | Auth | Ya | Project ID Firebase |
| `FIREBASE_CREDENTIALS_FILE` | Auth (Secret) | Salah satu (`FILE`/`JSON`) | Default `./secrets/firebase-service-account.json` |
| `FIREBASE_CREDENTIALS_JSON` | Auth (Secret) | Salah satu (`FILE`/`JSON`) | Raw JSON atau base64 |
| `MEMBER_CACHE_TTL_SECONDS` | Cache | Tidak | Default `60` |
| `RESEND_API_KEY` | Email (Secret) | Ya | API key Resend |
| `RESEND_FROM_EMAIL` | Email | Tidak (ditolak jika `onboarding@resend.dev`) | Default `no-reply@aruna.org` |
| `OTP_SECRET` | Auth (Secret) | Salah satu (`OTP_SECRET`/`CODE_PEPPER`) | Secret signing OTP |
| `OTP_TTL_SECONDS`, `OTP_RESEND_COOLDOWN_SECONDS` | Auth | Tidak | Default `300` dan `60` (`env.go` L103; `.env.example` menulis `30`) |
| `CODE_PEPPER`, `ROUTINE_CODE_ROTATION_DAYS` | Auth (Legacy) | Tidak | Default rotasi `7` hari |

### 5.2 Frontend (`GDGoC_FE`) & Docker Root (`.env.example` / `docker-compose.yml`)

| Nama Variabel | Lokasi | Catatan |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | Root & `GDGoC_FE` | Disuntikkan saat *build time* |
| `VITE_FIREBASE_API_KEY` | Root & `GDGoC_FE` | Kredensial publik Firebase Web SDK |
| `VITE_FIREBASE_AUTH_DOMAIN` | Root & `GDGoC_FE` | Kredensial publik Firebase Web SDK |
| `VITE_FIREBASE_PROJECT_ID` | Root & `GDGoC_FE` | Kredensial publik Firebase Web SDK |
| `VITE_FIREBASE_STORAGE_BUCKET` | Root & `GDGoC_FE` | Kredensial publik Firebase Web SDK |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Root & `GDGoC_FE` | Kredensial publik Firebase Web SDK |
| `VITE_FIREBASE_APP_ID` | Root & `GDGoC_FE` | Kredensial publik Firebase Web SDK |
| `BACKEND_PORT`, `FRONTEND_PORT` | Root `.env.example` / `docker-compose.yml` | Default `8080` dan `3000` |

---

## 6. Temuan Gap & Risiko

| # | Kategori | Temuan Terverifikasi | Dampak / Risiko | Lokasi Relatif |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Keamanan / Isolasi Tenant** | Tabel `ai_agent_runs` **tidak mengaktifkan Row Level Security (RLS)**, berbeda dengan `ai_forecast_runs`, serta `company_id` bertipe `text` (bukan `UUID REFERENCES companies(id)`). | Potensi isolasi tenant hanya bergantung pada klausa `WHERE company_id=$1` di kode Go tanpa perlindungan lapis kedua di DB. | `GDGoC_BE/supabase/migrations/20261230120000_ai_agent_runs.sql` L1-9; bandingkan dengan `20261220140003_ai_forecast_runs.sql` L24-28 |
| 2 | **Error Handling / Observability** | `doGenerateWithRetry` hanya melakukan retry pada jalur Gemini `GenerateAudit`/`GenerateChat`. **Tidak ada retry** di `NextAgentCall` (Gemini) maupun di `providerRequest` (OpenAI/Groq/OpenRouter/Anthropic). | Gangguan transien (HTTP 429/5xx) langsung menggagalkan seluruh run agen multi-langkah atau request provider non-Gemini. | `GDGoC_BE/internal/ai/agent_calls.go` L61-108; `GDGoC_BE/internal/ai/providers.go` L62-75 |
| 3 | **Inkonsistensi Auth Header** | Endpoint Gemini di `client.go` mengirim API key melalui **query string** (`?key=...`), sedangkan `agent_calls.go` mengirim melalui header `x-goog-api-key`. | Query string berisiko bocor di log HTTP proxy / akses jika logging URL aktif. | `GDGoC_BE/internal/ai/client.go` L165 vs `GDGoC_BE/internal/ai/agent_calls.go` L67 |
| 4 | **Inkonsistensi Metadata & BYOK** | Pada `AuditService.RunAuditWithConfig`, field `run.RuleVersion`, `run.RulesSHA256`, dan `run.ModelName` selalu diambil dari `s.rules` dan `s.modelName` (default server), bukan dari `customRules` / model aktual. Selain itu, `AuditAgent` tidak memakai BYOK/custom rules perusahaan. | Jejak audit (`ai_audit_runs`) tidak mencerminkan apakah aturan kustom perusahaan dipakai; BYOK diabaikan pada AI Audit Agent. | `GDGoC_BE/internal/services/audit_service.go` L129-134; `GDGoC_BE/cmd/api/main.go` L227-232 |
| 5 | **Bug / Gap Validasi Status & Env** | Endpoint publik `GET /api/v1/ai/status` hanya memeriksa `deps.Config.GeminiAPIKey != ""` untuk `api_key_configured`, sehingga bernilai `false` jika memakai `AI_PROVIDER` non-Gemini dengan `AI_API_KEY`. Selain itu, `AI_API_KEY` dan `AI_PROVIDER_MODEL` tidak terdokumentasi di `GDGoC_BE/.env.example`. | Status readiness AI menyesatkan saat memakai OpenAI/Groq/OpenRouter/Anthropic; risiko salah konfigurasi deployment. | `GDGoC_BE/internal/routes/routes.go` L103; `GDGoC_BE/.env.example` L33-42 |
| 6 | **Hardcoded Fallback & Parameter** | Teks `"Gemini 2.5 Flash"` di-hardcode di UI; `timeout` fallback `45*time.Second` dan `retries: 1` di-hardcode saat inisialisasi BYOK di `forecast_controller.go`; `max_tokens` Anthropic (`4096`/`1024`) di-hardcode di `providers.go`. | UI bisa menampilkan nama model yang tidak sesuai env server; perilaku BYOK Forecast berbeda dari konfigurasi env global (`AI_TIMEOUT_SECONDS`, `AI_MAX_RETRIES`). | `GDGoC_FE/src/components/dashboard/AISettingsPanel.jsx` L207-208; `GDGoC_BE/internal/controllers/forecast_controller.go` L143; `GDGoC_BE/internal/ai/providers.go` L83, L156 |
| 7 | **Kualitas JSON / Provider Non-Gemini** | Untuk provider eksternal (`c.External()`), `GenerateAudit` tidak memakai structured output / JSON mode native dan langsung melakukan `json.Unmarshal([]byte(raw), &out)`. | Respons yang dibungkus markdown ```` ```json ... ``` ```` atau teks tambahan akan gagal di-parse dan mengembalikan error. | `GDGoC_BE/internal/ai/client.go` L81-93 |
| 8 | **Persistensi & Duplikasi UI** | `EnterpriseService` menyimpan `aiTraces`, `aiFindings`, `aiTraceRules`, `checklists`, dan `executiveSnapshots` di **in-memory map** saja. Selain itu, daftar 10 kuisioner `AI_QUESTIONS` terduplikasi di frontend dan backend, serta `OTP_RESEND_COOLDOWN_SECONDS` default berbeda antara `.env.example` (`30`) dan `env.go` (`60`). | Data enterprise AI Tracer hilang saat server restart; perubahan pertanyaan kuisioner harus diedit di dua tempat. | `GDGoC_BE/internal/services/enterprise_service.go` L48-61; `GDGoC_FE/src/components/dashboard/AISettingsPanel.jsx` L9-20 vs `GDGoC_BE/internal/models/ai_settings.go` L15-26; `GDGoC_BE/.env.example` L28 vs `GDGoC_BE/internal/config/env.go` L103 |
| 9 | **Konteks & Verifikasi Chat** | `AuditController.Chat` tidak menjalankan `VerifyAuditOutput` pada jawaban narasi (karena respons berupa prosa bebas). `BusinessInsightChat.jsx` menggabungkan konteks dashboard yang berasal dari browser ke dalam teks `question`. | Angka yang muncul dalam prosa chat tidak divalidasi secara terprogram terhadap ground truth DB; konteks yang dikirim klien dipercaya langsung sebagai bagian dari prompt pengguna. | `GDGoC_BE/internal/controllers/audit_controller.go` L505-512; `GDGoC_FE/src/components/dashboard/BusinessInsightChat.jsx` L26-59, L314-332 |
| 10 | **Integrasi Frontend Belum Terhubung** | Endpoint `POST /api/v1/forecasts/1q` dan `/api/v1/ai-traces/*` ada di backend router, tetapi belum ada pemanggilnya di frontend. | Fitur 1Q AI Forecast narrative & Enterprise AI Tracer tidak dapat diakses dari UI saat ini. | `GDGoC_BE/internal/routes/routes.go` L288-294, L382-389; `GDGoC_FE/src/components/dashboard/CashflowForecastTab.jsx`; `GDGoC_FE/src/services/apiService.js` |
| 11 | **Ketiadaan Constraint Verifier `audit_policy.json`** | `max_findings_per_run` (50), `allowed_severities`, dan `allowed_categories` di `audit_policy.json` tidak diperiksa oleh `VerifyAuditOutput` di `verifier.go`. | Model dapat mengembalikan `category` di luar daftar atau jumlah temuan > 50 (pada provider non-Gemini tanpa schema enforcement). | `GDGoC_BE/internal/ai/rules/v1.0.0/audit_policy.json` L5-14; `GDGoC_BE/internal/ai/verifier.go` L39-72 |
| 12 | **Risiko Dual-Write Agent Review** | Pada `AgentController.Review`, tugas disimpan ke **Firestore** sementara status run disimpan di **PostgreSQL**. Jika update akhir PostgreSQL gagal setelah `SaveTask` berhasil, status tetap `executing` meskipun tugas sudah tercipta. | Potensi ketidaksinkronan status antara `ai_agent_runs` dan koleksi tugas Firestore (juga dicatat di `AI_AGENT_GUIDE.md` L22-23). | `GDGoC_BE/internal/controllers/agent_controller.go` L111-126; `AI_AGENT_GUIDE.md` L22-23 |
