# CLAUDE.md — PainEHR Master Instructions & Execution Specs

> **Master Reference for Anthropic Claude / Claude Code to run, understand, build, test, and develop PainEHR.**

---

## 1. Project Mission & Overview

**PainEHR** is an ultra-fast, high-density, minimalist Clinical Electronic Health Record (EHR) and Registry built specifically for a solo interventional pain medicine physician / anesthesiologist (Dr. Varun's Pain Clinic) operating in busy Indian outpatient (OPD) and day-care procedure settings (AIIMS, PGI, civil/private hospitals).

### Core Capabilities:
1. **AI Capture Flow (Voice & Multi-Document)**:
   - Dictation with live speech recognition & on-the-go editing.
   - Multi-photo capture & **native PDF upload** (e.g., MRI/CT reports, lab results, discharge summaries, OPD cards).
   - Fast client-side canvas compression (~40x reduction, <100ms) to ensure lightning-fast extraction and prevent serverless payload timeouts.
   - Dual-engine AI: **Google Gemini 2.0 Flash** primary (fastest multimodal) with **Anthropic Claude 3.5 Sonnet** fallback.
   - Retrospective demographic extraction: extracts CR No., Name, Age, Sex, Phone from OPD card/slip and auto-updates the patient profile.
2. **Minimalist Clinical UI & Unified Dock**:
   - **Unified Clinical Dock (`UnifiedClinicalDock`)**: 36px tabbed launcher replacing heavy nested accordions (`[💊 1-Click Rx] [🌐 Therapies] [📋 Protocols] [💬 Phrases]`).
   - **Compact 2x2 Outcomes Matrix (`OutcomesMatrix`)**: 0–10 score selectors for Function, Mood, Sleep, and Quality of Life (QoL) with automatic severity badges.
   - **Clinical Decision Support (CDSS)**: Real-time evidence rules, red flags, imaging concordance, and ICD-11 coding.
3. **Prescriptions & Free 1-Click WhatsApp Communication**:
   - **Fault-Tolerant Dual-Save**: Automatically inserts into `patient_prescriptions` or falls back to encounters table if migrations differ.
   - **Free 1-Click WhatsApp Desk**: Direct `wa.me` URL dispatch with dual-language (Hindi + English) templates for appointment reminders (`/reminders`), pre-op/post-op care, clinic announcements (`/announcements`), and full prescription slips. Zero Meta API fees, no third-party phone bans.
4. **Digital Non-Invasive Therapies**:
   - Five interactive patient toolkits: Pain Reprocessing Therapy (PRT), Graded PT (Hinge/Kaia pacing), ACT for Pain, Spine-Sparing Yoga, and CBT-I (Somryst sleep protocol).

---

## 2. Tech Stack & Environment

- **Framework**: Next.js 16.3.3 (App Router)
- **UI Library**: React 19.2.8, Tailwind CSS v4, Lucide/Heroicon SVG icons
- **Database & Auth**: Supabase (PostgreSQL 15+, Supabase SSR Auth, Supabase Storage)
- **AI Extraction Engines**:
  - Primary: Google Gemini 2.0 Flash (`gemini-2.0-flash`, `gemini-1.5-flash`)
  - Secondary / Fallback: Anthropic Claude 3.5 Sonnet (`claude-3-5-sonnet-20241022`)
- **Bundler & Build Tool**: Webpack (`next build --webpack` is mandatory to avoid Turbopack memory trace limits on Vercel)
- **Language**: TypeScript 5 (Strict Mode)

---

## 3. Environment Variables (`.env.local`)

Copy `.env.local.example` to `.env.local`:

```bash
cp .env.local.example .env.local
```

### Required Variables:
```ini
# Application URL
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# Supabase Credentials (from Supabase Project Settings -> API)
NEXT_PUBLIC_SUPABASE_URL=https://<your-project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOi...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOi...

# AI Extraction API Keys (At least one required; Gemini recommended for primary speed)
GEMINI_API_KEY=AIzaSy...
GOOGLE_API_KEY=AIzaSy...
ANTHROPIC_API_KEY=sk-ant-api03-...

# Cron & Background Verification
CRON_SECRET=pain_ehr_cron_secret_key_12345
```

---

## 4. Runbook & Commands

### Running Locally
```bash
# 1. Install dependencies
npm install

# 2. Start local development server (runs on port 3000 by default)
npm run dev

# 3. If running alongside another process or testing on port 3001
npx next dev -p 3001 --webpack
```

### Typechecking & Production Build
```bash
# Typecheck TypeScript (Must return 0 errors)
npx tsc --noEmit

# Linting
npm run lint

# Production Build (Always specify --webpack as defined in package.json)
npm run build

# Start Production Server
npm run start
```

---

## 5. Database Setup (Supabase PostgreSQL)

1. Open your Supabase Dashboard -> **SQL Editor**.
2. Run the complete unified schema file:
   - File location: `supabase/full_schema.sql`
3. This creates:
   - Controlled Enums: `sex_type`, `encounter_type`, `capture_source`, `pain_location`, `confidence_level`, `pain_mechanism`, etc.
   - Core Tables: `patients`, `encounters`, `patient_prescriptions`, `prescriptions`, `appointments`, `attachments`, `patient_media`, `cdss_corrections`.
   - Security: Row Level Security (RLS) policies scoped to authenticated physician (`user_id = auth.uid()`).
4. Ensure Supabase Storage Buckets exist (Public or Authenticated):
   - `encounter-attachments` (for uploaded photos and PDF reports)
   - `patient-media` (for clinical images and media)

---

## 6. Directory Structure & Key Files

```
painehr/
├── .agents/
│   └── rules/
│       ├── data-model-decisions.md      # Ground rules on normalized schemas & categorical fields
│       ├── governance.md                # Data privacy, consent, and DPDP Act guidelines
│       └── predecessor-lessons.md       # Lessons from V1 failure modes
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── extract/route.ts         # Multi-modal AI extraction (Gemini Flash + Claude 3.5 for PDF/images)
│   │   │   ├── cdss/prompts/route.ts    # Real-time clinical exam & history prompts
│   │   │   └── cron/                    # Automated reminder/check-in triggers
│   │   ├── patients/
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx             # Patient Chart (Epic Storyboard, timeline, therapy launcher)
│   │   │   │   ├── encounters/new/      # Encounter AI Capture flow & review
│   │   │   │   │   ├── CaptureFlow.tsx  # Multi-photo & PDF capture, voice dictation, review
│   │   │   │   │   ├── EncounterScoreComponents.tsx # UnifiedClinicalDock & OutcomesMatrix
│   │   │   │   │   └── actions.ts       # Server action saving encounter + attachments
│   │   │   │   └── prescriptions/
│   │   │   │       ├── QuickRxModal.tsx # Fast Rx pad with 1-click pain regimens & WhatsApp share
│   │   │   │       └── actions.ts       # Dual-save prescription server action
│   │   │   └── actions.ts               # Patient profile and demographic updates
│   │   ├── reminders/                   # 1-Click WhatsApp daily reminder desk
│   │   ├── announcements/               # Clinic WhatsApp broadcasts desk
│   │   └── modalities/                  # Non-invasive digital therapy suites (PRT, PT, ACT, Yoga, CBT-I)
│   ├── lib/
│   │   ├── clinical-decision-rules.ts   # CDSS engine, ICD-11 codes, protocols, regimens
│   │   ├── image-compress.ts            # Client-side canvas compression (<100ms) & PDF bypass
│   │   ├── types.ts                     # TypeScript data model & domain definitions
│   │   └── supabase/                    # Supabase SSR client helpers (server.ts, client.ts, proxy.ts)
└── supabase/
    ├── full_schema.sql                  # Complete, consolidated PostgreSQL database DDL
    └── migrations/                      # Sequential incremental migration files
```

---

## 7. AI Extraction Architecture (`/api/extract`)

### Supported Input Payloads:
- `mode: 'photo'`: An array of `images: [{ base64, mediaType, name }]` supporting **both JPEG/PNG images and application/pdf documents**.
- `mode: 'voice'`: Raw transcribed dictation text.

### Multimodal Pipeline:
1. **Google Gemini Flash (`gemini-2.0-flash`)**:
   - Transmits PDF documents natively using `inlineData: { mimeType: "application/pdf", data: base64 }`.
   - Transmits images using `inlineData: { mimeType: "image/jpeg", data: base64 }`.
   - Analyzes all pages simultaneously, performing cross-document synthesis (e.g. OPD ticket demographics + prescription sheet medications + MRI PDF findings).
2. **Anthropic Claude 3.5 Sonnet Fallback**:
   - Documents (`application/pdf`) formatted as `{ type: "document", source: { type: "base64", media_type: "application/pdf", data } }`.
   - Images formatted as `{ type: "image", source: { type: "base64", media_type, data } }`.

### Extracted JSON Schema:
```json
{
  "demographics": {
    "cr_no": "20240123456",
    "name": "Sunita Devi",
    "age": 48,
    "sex": "F",
    "phone": "9876543210"
  },
  "encounter_type": "new",
  "chief_complaint": "Low back pain radiating to left leg x 4 months",
  "diagnosis": "L4-L5 Lumbar Disc Herniation with Radiculopathy",
  "pain_location": "lumbar",
  "pain_score_nrs": 7,
  "function_score_0_10": 6,
  "mood_score_0_10": 4,
  "sleep_score_0_10": 7,
  "qol_score_0_10": 6,
  "procedure": null,
  "plan": "Tab Pregabalin 75mg HS x 14 days\nPhysiotherapy core stability exercises",
  "notes": "Avoid forward bending and heavy lifting. Moist heat packs.",
  "confidence": {
    "demographics": "high",
    "diagnosis": "high",
    "pain_location": "high",
    "pain_score_nrs": "high",
    "plan": "high"
  }
}
```

---

## 8. Clinical Rules & Implementation Standards

1. **Clinician Verification Gate**:
   - AI outputs are drafts. The clinician must review and approve fields on the review screen before saving.
   - Any modifications between AI draft and clinician submission are logged to `cdss_corrections` for auditing and future learning.
2. **Carry-Forward Rule**:
   - On follow-up and procedure visits, `chief_complaint`, `diagnosis`, and `pain_location` are automatically carried forward from the patient's prior record so the physician never re-types baseline findings.
3. **Dual-Language WhatsApp Formatting**:
   - Clinical advice and precautions generated for WhatsApp sharing include both clear English instructions and parallel Hindi translations (e.g. "Strict avoidance of forward bending / आगे झुकना और भारी वजन उठाना सख्त मना है").
4. **Data Privacy (DPDP Act 2023)**:
   - Sensitive health information must adhere to patient consent standards.
   - Use synthetic or de-identified patient data for all testing and mock environments.

---

## 9. Common Troubleshooting

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| `next build` memory error / worker hang | Turbopack trace collection on Next 16 | Always use `npm run build` which invokes `next build --webpack`. |
| 413 Payload Too Large on `/api/extract` | Uploading uncompressed 15MB photos | Ensure `compressImage()` in `src/lib/image-compress.ts` processes all images before sending base64. |
| Prescription Save Failed | Database table difference (`patient_prescriptions` vs `prescriptions`) | Handled automatically by dual-save fallback in `src/app/patients/[id]/prescriptions/actions.ts`. |
| PDF not rendering preview | Attempting to render PDF in `<img>` tag | Check `isPdf` flag; `CaptureFlow.tsx` renders custom `📄 PDF Report` document card. |
