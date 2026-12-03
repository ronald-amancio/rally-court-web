# Rally Court Web AI Brain

## Ownership

This repository contains only the React/Vite client. The Express/Prisma service lives in `ronald-amancio/rally-court-api`.

## Integration contract

- Use relative `/api/v1` requests.
- Vite proxies local calls to `http://127.0.0.1:4000`.
- Vercel proxies production `/api/*` calls to Render through `vercel.json`.
- Pricing, permissions, payments, inventory, reservations, credits, and loyalty points are always server-authoritative.
- No server secret may use a `VITE_` variable.

## Deployment

- Target: Vercel free tier.
- Build: `npm run build`.
- Output: `dist`.

