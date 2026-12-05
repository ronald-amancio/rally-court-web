# Rally Court Web AI Brain

## Reservation actions

- Reservation references are clickable and eligible records expose Edit and Cancel controls.
- Eligibility is returned by the API; the browser must not independently grant modification rights.
- Customer edits move the schedule while preserving duration and paid amounts.
- Cancellation confirmation displays the administrator-configured deduction and the resulting account credit.
- Administrators manage these values under Settings > Reservation policy.

## Authenticated role visibility

- Display the signed-in user's authenticated role or roles beneath their name in the sidebar account card.
- The profile dialog and User Management grid use the same role-badge component so multi-role accounts remain clear everywhere.
- Read role labels from the API profile's `role` and `roles` fields. Never infer a role from navigation visibility or client-side routes.
- Badges are informational UI; the API remains authoritative for access control.
- Preserve compact badges in the sidebar and responsive wrapping in profile and table views.

## Header session actions

- Render Logout in the top-right header immediately after the Light/Dark mode control, not in the sidebar.
- Keep the icon and label on desktop; collapse it to an accessible icon-only touch target on mobile.
- Notification, theme, and logout actions must remain grouped and right-aligned responsively.

## Reservation calendar views

- Month view is the detailed booking calendar and Year view is its collapsible annual overview.
- Year view renders all 12 months as responsive cards with weekday initials and date-only buttons.
- Preserve reservation, holiday, closure, and fully reserved color states in both views.
- Clicking an annual date opens its detailed month; reservation creation remains in Month view and uses existing validation.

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
