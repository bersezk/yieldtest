# DeFi Stablecoin Yield Scanner — Vercel-deployable monorepo

This repo is a Next.js app that includes:
- Frontend UI (pages)
- Serverless API routes under `/pages/api/*` for on-demand scanning (Aave, Compound sample)
- A scheduled scanner script (scripts/scan.ts) to persist snapshots to Postgres
- A GitHub Actions workflow to run the scanner on a schedule
- Postgres migration SQL file

Quickstart (local)
1. Copy env example:
   cp .env.example .env
   Fill values (RPC keys, AAVE_SUBGRAPH, DATABASE_URL)

2. Install and run locally:
   npm install
   npm run dev
   - Frontend + serverless API available at http://localhost:3000

3. Run scanner locally:
   npm run scan

Deploy to Vercel (frontend + API)
1. Push this repo to GitHub.
2. Create a new project in Vercel and import the repository.
3. In Vercel Environment Variables, set the following (see .env.example):
   - DATABASE_URL
   - EVM_RPC_MAINNET
   - EVM_RPC_BASE
   - EVM_RPC_ARBITRUM
   - AAVE_V2_SUBGRAPH
   - SOLANA_RPC
   - SUI_RPC
4. Build & Output Settings: default Next.js settings should work. Vercel will deploy the app and serverless functions automatically.

Scheduled scans (persistence)
- This repo includes a GitHub Actions workflow (.github/workflows/schedule-scan.yml) that runs `npm run scan` every 15 minutes (cron).
- Set the same environment variables as GitHub Actions secrets in your repository settings (DATABASE_URL, EVM RPCs, AAVE_V2_SUBGRAPH, etc.).
- The `scripts/scan.ts` script runs the same scanners and writes snapshots to Postgres.

Production notes
- Use reliable RPC providers (Alchemy/Infura/QuickNode) and ensure rate limits are handled (multicall is used for batching in sample).
- Vercel serverless functions are fine for read-on-demand queries; use scheduled jobs (GitHub Actions or dedicated worker) for frequent scans and DB writes.
- Add Redis caching when you scale, and add robust logging & alerting.

If you want, I can:
- push these files into a GitHub repository for you (I already am), and/or
- expand the connectors to include Curve/Yearn and Base & Arbitrum full-market registries, or
- convert the scanner into an event-driven worker (e.g., BullMQ) and deploy it to Render/Cloud Run if you prefer a long-running worker.

Which of those (or other) next steps would you like me to do now?