# Zunft

**Talk about the job. Get the invoice.**

Zunft is a mobile back office for German craft businesses (*Handwerk*): plumbers, electricians, painters, carpenters. A craftsman finishes a job, speaks a short voice note in the van, and Zunft turns it into a checked, itemised quote or invoice as a DIN 5008 PDF, optionally as a machine-readable e-invoice. Around that core it runs the whole small business: customers, jobs, a team calendar, time tracking, receipts, photos and the monthly overview for the tax advisor.

Built for the self-employed craftsman up to a firm of about ten people. The app speaks German by default and 12 other languages for the crew.

> 📊 New here? The slide deck [`docs/Zunft_Overview.pptx`](docs/Zunft_Overview.pptx) walks through the whole project in plain language.

---

## At a glance

| | |
|---|---|
| **Platform** | Flutter (Android; iOS-ready code), Supabase (Postgres, Auth, Storage, Edge Functions) |
| **AI** | Deepgram Nova-2 (German speech-to-text), Google Gemini (structured parsing, receipt reading, translation) |
| **Scale of the build** | ~18,700 lines of Dart, ~4,000 lines of SQL in 31 migrations, 3 Edge Functions |
| **Tests** | **800+ automated tests**: 630 app tests, 125 SQL/security tests, 48 server-logic tests, plus a 60-step test plan for real phones |
| **Languages** | 13 app languages, including right-to-left Arabic and Persian |
| **Works offline** | Yes: notes, edits and photos queue on the phone and sync later |

---

## How it works

```mermaid
flowchart LR
    A["🎙️ Voice note<br/>⌨️ typed note<br/>🧾 receipt photo"] --> B["📱 Offline queue<br/>on the phone"]
    B --> C["☁️ Edge Function<br/>process-capture"]
    C --> D["Deepgram<br/>speech → text"]
    C --> E["Gemini<br/>text → structured JSON"]
    E --> F["🛡️ Validation &<br/>money maths in code"]
    F --> G["👷 Review screen<br/>craftsman checks & edits"]
    G --> H["📄 DIN 5008 PDF<br/>+ ZUGFeRD / XRechnung"]
```

1. **Capture.** Speak, type, or photograph a receipt, always attached to a job.
2. **Queue.** Saved on the phone first; uploaded when there is signal. Nothing is lost in a basement.
3. **Understand.** Speech becomes text; Gemini turns the text into line items: labour, material or flat fee, quantity, unit, price.
4. **Verify.** The server re-validates everything the AI returned and does the arithmetic itself.
5. **Review.** The craftsman sees every position, with warnings for anything uncertain ("price not mentioned"), and edits before anything is issued.
6. **Issue.** A numbered quote or invoice, as a professional PDF with the company logo, optionally with an embedded e-invoice.

---

## Feature tour

### 🎙️ Capture: speak first, type never
- **Voice notes** with listen-before-send and replay.
- **Typed notes** as a full alternative.
- **Your own language.** A Turkish, Polish or Arabic-speaking worker speaks in their language; Gemini transcribes *and* translates, and every resulting line is flagged for confirmation.
- **Many notes, one invoice.** Every worker on a job adds notes; the boss bills them together.

### 🧾 Receipts (Belege)
- Photograph, scan (ML Kit document scanner) or import a PDF of a supplier receipt.
- Gemini copies only what is **printed**; code decides net vs gross and checks the sums.
- **Duplicate detection by content** (receipt number + date + total, not just by file), so the same Bauhaus receipt is never booked twice.
- Material can be passed on to the customer with a markup.

### 📄 Quotes, invoices and e-invoices
- **DIN 5008** business-letter layout, with the company logo.
- **Labour vs material split** for § 35a EStG, so private customers can claim the labour share on their taxes.
- **E-invoices:** ZUGFeRD / Factur-X (PDF/A-3 with embedded EN 16931 XML) and **XRechnung 3.0** for public-sector customers (Leitweg-ID). Validated with the Mustang validator in automated tests.
- **Immutable once issued.** Mistakes are corrected with a cancellation invoice (Stornorechnung), following GoBD record-keeping principles.
- **Open invoices list** with a friendly payment-reminder text (it gets firmer after 14 days) and a record of every reminder sent.

### 👥 Team and roles
- Four roles: **Owner** and **Büro** (managers) see everything; **Meister** and **Geselle** (employees) see only the jobs they are assigned to.
- Invite by **QR code** or an 8-character code.
- Per-person hourly rates (visible to managers only).
- Leaving a business never deletes anyone's account or their notes.

### 📅 Scheduler
- Day and week calendar with a person filter.
- Assign workers, get a **double-booking warning**.
- One tap to call the customer or open the route in Maps.
- Share an appointment as a calendar file, or send a ready-made confirmation text by WhatsApp/SMS.
- **Local reminders** that work offline, plus **push notifications** (Firebase) when the boss creates or changes your appointment.

### ⏱️ Time tracking
- Start/stop timer on a job or appointment, always visible above the tabs.
- Manual entries; weekly lists per person; CSV export.
- When billing, the app asks whether to use the **tracked hours or the spoken hours**, so time is never billed twice.

### 📸 Job photos
- Before / after / other photos on each job, uploaded through the same offline queue.
- Thumbnails generated on the phone for fast lists.
- The boss gets a **push notification** when a worker adds a photo (throttled to one per 5 minutes).

### 📊 Business overview
- Monthly and yearly totals: invoices, cancellations, VAT per rate, labour vs material, paid vs open, receipts.
- **Full data export:** one ZIP with every customer, job, note, invoice PDF, receipt and photo as CSV and files. Your data is always yours, even after the subscription ends.

### 🌍 13 languages
German, English, Turkish, Arabic, Albanian, Polish, Romanian, Russian, Ukrainian, Croatian, Serbian, Bulgarian, Persian. Right-to-left layouts for Arabic and Persian. Push messages arrive in each person's own language. Documents for customers stay German on purpose.

---

## The invisible engineering

The features you *don't* see are where most of the work went.

### 🔐 Security
- **Fingerprint / face lock** (`local_auth`): optional per phone, kicks in after the app was in the background, falls back to the phone PIN, and covers every screen, including deep links from notifications.
- **Row-level security on every table.** The database itself decides who can see what: an employee can't read a colleague's appointment even with a hand-crafted API call. These rules are covered by 125 SQL tests.
- **No secret keys in the app.** Gemini, Deepgram, Firebase and service keys live only on the server. The app talks to the AI only through an authenticated Edge Function.
- **Prompt-injection defence.** Text on a photographed receipt is treated as data, never as instructions; every AI answer is schema-checked and re-validated before use.
- **Shared phone safety.** Signing out unregisters the phone from push, so a borrowed phone never shows someone else's messages.

### 🧮 The AI never does the maths
All money is stored as **integer cents**, and every total, VAT amount and sum is calculated in code, on the server and again on the phone. The AI only *reads* and *copies*; it is never trusted with arithmetic. Limits on quantities, prices and line counts catch any value that is impossible on the face of it.

### 📶 Offline first
- A local SQLite database (Drift) with an **outbox**: every change is stored locally and pushed in foreign-key order (customers → jobs → appointments → time entries).
- Conflict rule: an unsent local edit is never overwritten by a pull.
- Uploads are **idempotent**: each capture has an ID, so a retry after a dropped connection never creates a duplicate.
- The app starts without a connection (profile and business are cached per user).

### 🗂️ Data protection by design
- **Recording retention:** voice recordings are deleted automatically 7-90 days after a job closes (a nightly scheduled job). The text and positions stay.
- Orphaned photo files are cleaned up automatically.
- Duplicate customers are found by phone, e-mail or address, never by name alone, and can be merged without losing history.

### 💳 Subscription enforcement in the database
Trial, active, grace period and read-only states are enforced by **database triggers**, not just hidden buttons. When a subscription ends, nothing new can be created, but reading, exporting and cancelling invoices still work, so a business can always get its records out.

### 🔔 Push pipeline
Database trigger → `pg_net` → Edge Function → Firebase Cloud Messaging v1 (JWT signed with WebCrypto). The person who made the change is never notified; dead device tokens are removed automatically.

---

## Architecture

```mermaid
flowchart TB
    subgraph Phone["📱 Flutter app"]
        UI["Screens<br/>(Riverpod)"] --> DB[("Drift / SQLite<br/>+ outbox")]
        UI --> Q["Capture queue"]
        UI --> PDF["PDF + e-invoice<br/>generator"]
    end
    subgraph Cloud["☁️ Supabase"]
        PG[("Postgres<br/>RLS · triggers · RPCs")]
        ST["Storage<br/>(private buckets)"]
        EF1["process-capture"]
        EF2["notify-appointment"]
        EF3["purge-recordings"]
        CRON["pg_cron"]
    end
    DB <-->|sync| PG
    Q --> ST
    Q --> EF1
    EF1 --> DG["Deepgram"]
    EF1 --> GM["Gemini"]
    PG -->|pg_net| EF2 --> FCM["Firebase"]
    CRON --> EF3
```

| Layer | Technology |
|---|---|
| App | Flutter, Riverpod, Drift (SQLite), `pdf` (PDF/A-3), `record`, ML Kit document scanner, `mobile_scanner` (QR), `local_auth`, `flutter_local_notifications`, `firebase_messaging` |
| Backend | Supabase Postgres (RLS, triggers, `SECURITY DEFINER` RPCs, `pg_cron`, `pg_net`, Vault), Storage, Auth |
| Server logic | Deno Edge Functions (TypeScript) |
| AI | Deepgram Nova-2 (German STT), Gemini (`gemini-3.5-flash-lite`) with JSON response schemas |
| Quality | GitHub Actions CI: `flutter analyze`, `flutter test`, Deno tests, SQL tests, and an Android APK build |

### Repository layout
```
zunft_app/            Flutter app
  lib/core/           database, sync engine, i18n, security, theme
  lib/features/       one folder per feature: capture, review, documents, jobs,
                      customers, appointments, time_tracking, receipts, team,
                      push, overview, subscription, data (export)
  test/               630 tests
supabase/
  migrations/         31 SQL migrations: schema, RLS, triggers, RPCs
  functions/          Edge Functions + shared logic (draft, receipt, push, spoken)
  tests/              SQL tests (RLS, numbering, immutability, subscription)
docs/                 Project guide, test plan, price research, advisor questions
```

---

## Design principles

1. **The craftsman stays in charge.** The AI proposes; a person checks and issues.
2. **Code does the maths.** Integer cents, never floating-point money, never AI arithmetic.
3. **Issued is final.** No deleting or editing issued documents; corrections go through cancellation.
4. **Offline is normal.** Basements and building sites have no signal.
5. **The database enforces the rules.** Permissions, locks and limits live in Postgres, not only in the UI.
6. **Honest about the law.** Tax and legal behaviour are documented as proposals with open questions for a tax advisor and a lawyer (`docs/Zunft_Steuerberater`), not claimed as certified.

---

## Getting started

### Prerequisites
Flutter SDK, Android SDK + JDK 17, Node.js, the Supabase CLI, and API keys for Gemini and Deepgram (server side only). On Windows, Developer Mode must be on for Flutter plugins.

### Run the app locally
```bash
cd zunft_app
flutter pub get
flutter test
supabase start            # local Supabase; copy .env.example to supabase/functions/.env
flutter run --dart-define=SUPABASE_URL=http://10.0.2.2:54321 \
            --dart-define=SUPABASE_ANON_KEY=<anon key>
```
The Android emulator reaches your PC at `10.0.2.2`.

### Deploy the backend
```bash
supabase link --project-ref <ref>
supabase db push                       # applies all migrations
supabase secrets set GEMINI_API_KEY=... DEEPGRAM_API_KEY=... LLM_MODEL=gemini-3.5-flash-lite
supabase functions deploy process-capture
supabase functions deploy notify-appointment --no-verify-jwt
supabase functions deploy purge-recordings --no-verify-jwt
```
Push notifications additionally need a Firebase project (`google-services.json` in `zunft_app/android/app/`, not committed) and the secrets `FCM_SERVICE_ACCOUNT_B64` and `NOTIFY_SECRET`.

### Build the APK
```bash
flutter build apk --release --dart-define=SUPABASE_URL=<url> --dart-define=SUPABASE_ANON_KEY=<anon key>
```
Or let GitHub build it: set the repository variables `SUPABASE_URL` and `SUPABASE_ANON_KEY`, then run **Actions → CI** and download the `zunft-android-apk` artifact.

### Tests
| Suite | Command |
|---|---|
| App (630) | `cd zunft_app && flutter test` |
| SQL: RLS, numbering, immutability (125) | `cd supabase/tests && npm install && npm test` |
| Edge Function logic (48) | `cd supabase/functions && deno test _shared/` |

After changing tables in `app_database.dart`, regenerate Drift and bump `schemaVersion`:
`dart run build_runner build --delete-conflicting-outputs`

---

## Documentation
- `docs/Zunft_Overview.pptx`: the project explained in slides
- `docs/Zunft_Guide`: project guide (what it is, how it works)
- `docs/Zunft_Tests`: test plan for real phones (checks N1-N60)
- `docs/Zunft_Preise`: price research and proposal
- `docs/Zunft_Steuerberater`: open questions for the tax advisor and lawyer
- `ZUNFT_BUILD_PLAN.md`: the original product brief

## Roadmap
Multi-page receipts merged into one · Stripe billing webhook · customer portal · WhatsApp intake · mileage log · iOS release.
