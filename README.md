# SafeX

**SafeX** is a full-stack cybersecurity and digital fraud defense platform built to protect users from phishing, malicious URLs, UPI scams, and social engineering attacks. Designed around **Privacy by Design**, **Zero-Trust Heuristics**, and **Live Threat Intelligence**, SafeX delivers instant risk analysis, forensic evidence generation, and emergency response workflows.

---

## Key Features

- **Authenticated Access (`AuthWall`)**: Supabase-backed sign-in and sign-up gate with animated verification and session management.
- **Interactive Scrollytelling**: Story-driven, bilingual onboarding experience powered by Framer Motion scroll transforms.
- **Real-Time Scam Shield**: Unified multi-vector analyzer supporting:
  - **URL Scanner**: Live domain & IP reputation checks via **urlscan.io**, **AbuseIPDB**, and **URLhaus** through Next.js Server Actions (`src/app/actions.ts`), plus a safe sandbox preview.
  - **SMS / Chat Analyzer**: Heuristic detection of urgency markers, lottery scams, and phishing payloads.
  - **Voice / Call Verifier**: Telephony transcript analysis with an interactive live scam-call simulation overlay.
  - **UPI Guard**: Lookalike VPA/UPI handle detection for fraudulent collect requests.
  - **Dark Web Breach Check**: Simulated email/phone exposure lookup with quick demo scenarios.
- **Forensic Evidence PDF Locker**: Generates downloadable PDF incident reports (`jspdf` & `jspdf-autotable`) with case IDs and AI explanations for flagged threats.
- **Emergency SOS Mode**: Step-by-step cybercrime response guide highlighting India's **1930** Golden Hour helpline, account freezing, and evidence preservation.
- **4-Pillar Protection Suite & Awareness Training**: Interactive scam-detection quiz (`ScamAwarenessModule`) and SDG-aligned impact metrics (`ImpactDashboard`).
- **Bilingual Support**: Instant switching between **English (`EN`)** and **Kannada (`KN`)**.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework** | Next.js 16.2.1 (App Router, Turbopack, Server Actions) |
| **UI & Language** | React 19.2.4, TypeScript 5 |
| **Styling & Motion** | Tailwind CSS 4, Shadcn/UI, Framer Motion, Lucide React |
| **Authentication** | Supabase (`@supabase/supabase-js`) |
| **Threat Intel APIs** | urlscan.io, AbuseIPDB, URLhaus (`abuse.ch`) |
| **Reporting** | jsPDF, jspdf-autotable |

---

## Getting Started

### Prerequisites

- **Node.js** 20+
- **npm** 10+

### Installation

```bash
git clone https://github.com/rishithsgowda13/SafeX.git
cd SafeX
npm install
```

### Environment Configuration

Copy `.env.example` to `.env.local` and add your API keys:

```bash
cp .env.example .env.local
```

```env
NEXT_PUBLIC_APP_NAME=SafeX
NEXT_PUBLIC_APP_VERSION=1.0.0

URLSCAN_API_KEY=your_urlscan_api_key
ABUSEIPDB_API_KEY=your_abuseipdb_api_key
URLHAUS_API_KEY=your_urlhaus_api_key

# Optional: override default Supabase project
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

See [DOCS/API_GUIDE.md](DOCS/API_GUIDE.md) for instructions on obtaining each API key.

### Development & Production

```bash
# Start development server
npm run dev

# Run ESLint
npm run lint

# Create production build
npm run build
npm run start
```

---

## Project Structure

```text
SafeX/
├── DOCS/
│   └── API_GUIDE.md               # Threat intelligence & Supabase setup guide
├── public/                        # Static assets & icons
├── src/
│   ├── app/
│   │   ├── actions.ts             # Server Actions (urlscan.io, AbuseIPDB, URLhaus)
│   │   ├── layout.tsx             # Root layout, fonts, LanguageProvider & Toaster
│   │   └── page.tsx               # Auth gate, Scrollytelling, Dashboard & SOS
│   ├── components/
│   │   ├── safex/                 # Core SafeX feature modules
│   │   └── ui/                    # Reusable UI primitives
│   ├── context/
│   │   └── LanguageContext.tsx    # English / Kannada localization
│   └── lib/
│       ├── supabaseClient.ts      # Supabase client initialization
│       └── utils.ts               # Utility helpers
├── .env.example
├── next.config.ts
└── package.json
```

---

## Team

Developed by **Team Tech Nexus (Nexus 1)** — Vidyavardhaka College of Engineering (VVCE), Mysuru.
