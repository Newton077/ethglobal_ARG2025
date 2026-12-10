# EVVM Payments — ETHGlobal Argentina 2025

Frontend for the EVVM Fisher/Relayer payment system, built at ETHGlobal Argentina 2025.
A minimalist black-and-white Next.js app to create payments, display QR codes, follow
pending payments, and monitor API health.

## Features

- Create a payment and generate a QR code for the payer
- Track payment status with auto-refresh
- List pending payments
- System health panel
- Error boundary around the payment flow

## Stack

- Next.js 16 (App Router) + React 19
- TypeScript
- Tailwind CSS 4
- `qrcode` for QR generation

## Structure

- `e-404/` — the Next.js application
- `.kiro/specs/evvm-frontend/` — requirements, design and task breakdown

## Run

```bash
cd e-404
npm install
npm run dev
```

The app expects the EVVM API at `http://localhost:3001` (configured in
`e-404/app/lib/api.ts`).

## Status

Hackathon prototype. The payment flow, QR generation and health checks are implemented;
the backend is a separate service.
