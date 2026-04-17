# Wollan-Logistic

Structured multi-platform interface prototype for **Wolan Logistics SMC LTD** featuring:

- **Admin Panel** (web command center)
- **Driver App** (mobile workflow)
- **Merchant App** (mobile order + COD)
- Shared **Wolan brand system** across all panels
- Multi-hub ready information architecture (Hub ID isolation + HQ views)

## Run locally

```bash
cd web
python3 -m http.server 8080
```

Open:

- `http://localhost:8080/admin/`
- `http://localhost:8080/driver/`
- `http://localhost:8080/merchant/`

## File map

- `web/assets/styles.css` — shared design system (colors, cards, table, badges)
- `web/assets/wolan-logo.svg` — reusable Wolan logo mark (purple branding)
- `web/admin/index.html` — Admin panel UI
- `web/driver/index.html` — Driver app UI
- `web/merchant/index.html` — Merchant app UI
