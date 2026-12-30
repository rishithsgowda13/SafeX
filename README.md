<div align="center">

<img src="./public/hero_shield.png" alt="SafeX Cyber Defense Shield" width="96" />

# SafeX

SafeX checks suspicious URLs, phone call transcripts, SMS text, and UPI IDs for common fraud indicators. It runs keyword heuristics in the browser for text, calls, and payment IDs, and queries urlscan.io, AbuseIPDB, and URLhaus through Next.js Server Actions for URLs.

![Next.js](https://img.shields.io/badge/Next.js-16.2.1-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Shadcn/UI](https://img.shields.io/badge/Shadcn%2FUI-Components-18181B?style=for-the-badge&logo=shadcnui&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?style=for-the-badge&logo=framer&logoColor=white)

</div>

## Problem & Solution

**The Problem:** Phishing links, fake KYC alerts, OTP calls, and lookalike UPI handles rely on urgency so users click or pay before verifying the source.

**The Solution:** SafeX checks inputs before the user acts:
- **Browser Heuristics:** SMS text, call transcripts, and UPI IDs are scanned locally in the browser against urgency and social-engineering keyword lists without storing payloads.
- **Server-Side URL Checks:** URLs are checked in Next.js Server Actions against `urlscan.io`, `AbuseIPDB`, and `URLhaus` so API keys stay on the server.

## Key Features

- **Supabase Auth Gate (`AuthWall`):** Email and password sign-in/sign-up with session tracking and sign-out in `Header`.
- **Scrollytelling Intro (`Scrollytelling`):** Scroll-based walkthrough shown before the dashboard.
- **Real-Time Dashboard (`RealTimeDashboard`):**
  - **URL Scanner:** Server-side checks against `urlscan.io`, `AbuseIPDB` (DNS-resolved IPv4), and `URLhaus`, with a local keyword/IP fallback and a Safe Sandbox modal.
  - **SMS, Voice & UPI Checks:** Client-side keyword heuristics for phishing, OTP/PIN requests, and lookalike UPI IDs, with quick demo inputs and a live call simulation overlay.
  - **Simulated Breach Check (`checkBreach`):** Email and phone lookup against a simulated breach dataset.
  - **Rule-Based Explainer & PDF Export:** Pattern explanation (`explainScam`) and downloadable PDF incident reports (`jspdf` and `jspdf-autotable`).
- **Emergency SOS Checklist (`EmergencySOS`):** Step-by-step response checklist featuring India's 1930 cybercrime helpline.
- **Awareness & Impact Modules:** Scam-detection quiz (`ScamAwarenessModule`), 4-pillar summary (`ProtectionSuite`), and SDG metrics (`ImpactDashboard`).
- **Bilingual UI (`EN` / `KN`):** Toggle between English and Kannada via `LanguageContext`.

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

## Project Structure

```text
SafeX/
├── docs/
│   └── API_GUIDE.md                  # Threat intelligence & Supabase setup guide
├── public/                           # Static assets (hero_shield.png)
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
   Add your `URLSCAN_API_KEY`, `ABUSEIPDB_API_KEY`, and `URLHAUS_API_KEY` in `.env.local` (see [docs/API_GUIDE.md](./docs/API_GUIDE.md)). `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are optional if overriding the default Supabase project.

4. **Start the development server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
