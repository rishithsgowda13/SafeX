<div align="center">

<img src="./public/hero_shield.png" alt="SafeX Cyber Defense Shield" width="96" />

# 🛡️ SafeX

**One-second warning against digital fraud**

SafeX is a full-stack cybersecurity web application built to protect users from phishing URLs, fraudulent SMS/calls, and lookalike UPI scams. It combines client-side Privacy-by-Design heuristics with live server-side threat intelligence and instant forensic reporting.

![Next.js](https://img.shields.io/badge/Next.js-16.2.1-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Shadcn/UI](https://img.shields.io/badge/Shadcn%2FUI-Components-18181B?style=for-the-badge&logo=shadcnui&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?style=for-the-badge&logo=framer&logoColor=white)

</div>

---

## Problem & Solution

**The Problem:** Digital fraud in India—spanning phishing links, fake KYC alerts, OTP harvesting calls, and lookalike UPI handles—exploits artificial urgency before victims have time to verify the source.

**The Solution:** SafeX provides a **One-Second Warning** layer before a user clicks or pays:
- **Privacy-by-Design Heuristics:** SMS, voice transcripts, and UPI IDs are evaluated locally in the browser against social-engineering and urgency markers without persisting user payloads.
- **Live Threat Intelligence:** Suspicious URLs are checked server-side via Next.js Server Actions (`urlscan.io`, `AbuseIPDB`, and `URLhaus`) so API keys never reach the client.

---

## Key Features

- **Supabase Auth Gate (`AuthWall`):** Email/password sign-in and sign-up flow with session management and sign-out in `Header`.
- **Interactive Scrollytelling:** Motion-driven onboarding experience (`Scrollytelling`) explaining the threat landscape before entering the dashboard.
- **Multi-Vector Real-Time Dashboard (`RealTimeDashboard`):**
  - **URL Scanner:** Server-side checks against **urlscan.io**, **AbuseIPDB** (DNS-resolved IPv4), and **URLhaus**, with a local heuristic fallback and Safe Sandbox preview.
  - **SMS, Voice & UPI Analyzers:** Client-side keyword and pattern detection for phishing, OTP/PIN scams, and lookalike UPI IDs, complete with quick demo scenarios and a live scam-call simulation overlay.
  - **Simulated Breach Checker:** Email/phone lookup against a simulated breach dataset (`checkBreach`).
  - **Forensic Explanation & PDF Export:** Rule-based scam breakdown (`explainScam`) and downloadable PDF incident reports (`jspdf` + `jspdf-autotable`).
- **Emergency SOS Mode (`EmergencySOS`):** Guided cyber-fraud response checklist highlighting India's **1930** Golden Hour helpline.
- **Awareness & Impact Modules:** Interactive scam-detection quiz (`ScamAwarenessModule`), 4-pillar overview (`ProtectionSuite`), and SDG impact metrics (`ImpactDashboard`).
- **Bilingual UI (`EN` / `KN`):** Instant switching between English and Kannada via `LanguageContext`.

---

## System Architecture

```mermaid
flowchart LR
    A[User Input] --> B{Input Vector}
    B -->|URL| C[Next.js Server Action]
    C --> D[urlscan.io + AbuseIPDB + URLhaus]
    D --> E[Risk Score and Flags]
    B -->|SMS / Call / UPI| F[Client Heuristic Engine]
    F --> E
    E --> G[One-Second Warning UI]
    G --> H[Rule-Based Explainer]
    G --> I[PDF Evidence Export]
    G --> J[Emergency SOS 1930]
```

---

## Project Structure

```text
SafeX/
├── DOCS/
│   └── API_GUIDE.md                  # Threat intelligence & Supabase setup guide
├── public/                           # Static assets (favicon, shield, persona)
├── src/
│   ├── app/
│   │   ├── actions.ts                # Server Actions: scanUrl, explainScam, checkBreach
│   │   ├── layout.tsx                # Root layout, fonts, LanguageProvider, Toaster
│   │   └── page.tsx                  # AuthWall, Scrollytelling, Dashboard, SOS
│   ├── components/
│   │   ├── safex/                    # Core SafeX UI & defense modules
│   │   └── ui/                       # Shadcn/UI primitives
│   ├── context/
│   │   └── LanguageContext.tsx       # English & Kannada translations
│   └── lib/
│       └── supabaseClient.ts         # Supabase client configuration
├── .env.example                      # Environment variable template
├── next.config.ts
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** 20+ and **npm**

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/rishithsgowda13/SafeX.git
   cd SafeX
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Add your `URLSCAN_API_KEY`, `ABUSEIPDB_API_KEY`, and `URLHAUS_API_KEY` in `.env.local` (see [DOCS/API_GUIDE.md](./DOCS/API_GUIDE.md)). `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are optional if overriding the default Supabase project.

4. **Start the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Screenshots / Demo

<!-- TODO: Add screenshots or 5-second demo GIF in ./assets/ -->
