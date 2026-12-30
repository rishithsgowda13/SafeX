# SafeX API Integration Guide

SafeX uses Next.js Server Actions (`src/app/actions.ts`) to query live cybersecurity intelligence APIs without exposing API keys to the browser.

## Environment Variables

Copy `.env.example` to `.env.local` and configure the following keys:

### 1. urlscan.io (`URLSCAN_API_KEY`)
Provides domain and URL scan history, screenshots, and DOM analysis.
1. Visit [urlscan.io](https://urlscan.io/user/signup/) and create a free account.
2. Open **Settings > API Keys** to generate an API key.
3. Set `URLSCAN_API_KEY` in `.env.local`.

### 2. AbuseIPDB (`ABUSEIPDB_API_KEY`)
Checks IP reputation and reported malicious activity for resolved target domains.
1. Register at [AbuseIPDB](https://www.abuseipdb.com/register) and verify your email.
2. Navigate to **API** in your dashboard to generate a key.
3. Set `ABUSEIPDB_API_KEY` in `.env.local`.

### 3. URLhaus (`URLHAUS_API_KEY`)
Queries the abuse.ch URLhaus database for known malware-distributing URLs.
1. Register for an Auth-Key at [abuse.ch](https://auth.abuse.ch/).
2. Set `URLHAUS_API_KEY` in `.env.local`.

### 4. Supabase (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`)
Powers user authentication in `src/lib/supabaseClient.ts` and `src/components/safex/AuthWall.tsx`.
- Default project credentials are already configured for zero-config deployment; set these variables in `.env.local` to point to your own Supabase project.
