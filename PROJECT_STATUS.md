# Project Status

## December 5, 2026 - Reservation lifecycle UI

- Added clickable reservation references, schedule editing, and controlled cancellation actions.
- Added API-driven one-hour cutoff visibility and cancellation-credit confirmation.
- Added administrator Reservation policy settings for cutoff minutes and deduction percentage.

## December 5, 2026 - Collapsible yearly reservation calendar

- Added Month and Year scheduler modes.
- Added a responsive 12-card date-only annual overview.
- Added previous/next year navigation and date-to-month drill-down.
- Preserved existing calendar state indicators and booking validation.

## December 5, 2026 - Responsive header logout

- Moved Logout from the sidebar to the header beside the theme control.
- Added desktop label and mobile icon-only layouts with accessible labeling.
- Adjusted narrow-screen header action sizing and spacing.

## December 5, 2026

- Added authenticated role badges to the current-user sidebar card.
- Updated profile and User Management role displays to support every assigned role through one shared component.
- Added responsive, role-specific styling while leaving authorization enforcement on the API.

## December 3, 2026

- Extracted the React/Vite application from the Rally Court monorepo.
- Added a Vercel SPA fallback and same-origin API proxy to the Render service.
- Preserved the existing responsive admin/customer features and role-aware workflows.
