# Rally Court Web

Standalone React 19 + TypeScript + Vite frontend for Rally Court.

## Local development

1. Run the Rally Court API at `http://127.0.0.1:4000`.
2. Install dependencies with `npm install`.
3. Start Vite with `npm run dev`.

Vite proxies `/api` to the local API. The browser remains same-origin from the application's point of view.

## Vercel deployment

1. Import this repository into Vercel using the Vite preset.
2. Use `npm run build` as the build command and `dist` as the output directory.
3. Deploy the API to Render with service name `rally-court-api`, or replace the API destination in `vercel.json` with the actual Render URL.
4. Add the final Vercel URL to the API's `WEB_ORIGIN` environment variable.

The `/api/*` rewrite is intentional: it avoids exposing backend secrets and keeps cookie-based sessions same-origin.

