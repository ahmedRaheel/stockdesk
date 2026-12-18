# Fervidex product design system

StockDesk uses the Fervidex People visual language. The product names remain separate; they share a consistent parent brand.

## Theme tokens

The source of truth for this frontend is `src/premium.css`. Reuse the `--fervidex-*` custom properties when creating new feature views.

| Token | Value | Purpose |
| --- | --- | --- |
| red | #df3042 | Primary actions and selected states |
| red-hover | #c3283a | Hover and focus accent |
| red-soft | #fff0f1 | Selected navigation and action backgrounds |
| ink | #192133 | Main text |
| muted | #70798b | Secondary text |
| line | #e5e8ef | Borders and dividers |
| canvas | #f6f7fa | Application background |
| surface | #ffffff | Panels and sidebar |
| font | Inter Variable | Latin typography, self-hosted |
| sidebar | 235px | Desktop workspace navigation |
| radius | 13px | Panels and cards |

`Brand.tsx` and `public/fervidex.svg` use the same geometric mark as Fervidex People. Retain Noto Naskh Arabic for Urdu. Preserve distinct success, warning and error colors instead of using brand red for every state.

## Layout conventions

- White, permission-filtered grouped sidebar and a white 69px workspace header.
- Light canvas, 13px card radii, restrained shadows and clear, data-dense tables.
- Red primary buttons and neutral secondary actions; consistent visible keyboard focus.
- Mobile drawer with tenant switching and all authorized routes, including Urdu RTL.
- Merchant-specific store identity and semantic inventory/financial statuses remain intact.

## Verification

Run `npm ci`, `npm run build`, `npm run check:locales`, `npm run test:request-id` and `npm run test:csv`. Review the sign-in, dashboard, inventory, checkout, mobile drawer and Urdu layout against a demo workspace before deploying.
