# Henos Energy ERP

**Version 7.0 · 2025**  
Henos Energy Company Ltd. — Ghana's LPG Marketing ERP System

## File Structure

```
henos-erp/
├── index.html     — Main HTML shell (link this in your browser)
├── henos.css      — All styles, animations, themes (light + dark)
├── henos.js       — Full application logic
└── README.md      — This file
```

## Features

- **Dashboard** — KPI cards, order donut tracker, module overview
- **Commercial** — Sales orders, customer registry, pricing
- **Accounts** — Invoices (sortable/filterable), payment recording (full & part payment), customer balance summary, expenses, P&L
- **Operations** — Order review & credit check, deliveries, stock, ELH & Kumasi holding area inventory
- **LPG Stations** — 7 outlets with roto-gauge stock readings, regulatory document tracker (expiry alerts)
- **ESG Compliance** — Environmental, Social & Governance tracking
- **Branding & Marketing** — Campaigns, lead pipeline
- **Settings** — Company config, sales rep management, dark/light mode

## Login

| Employee ID | Password | Role |
|---|---|---|
| Hn-00001 | admin | Admin |
| Hn-00002 | henos2025 | Manager |

Sales reps auto-get IDs `Hn-10000`, `Hn-10001`, `Hn-10002`  
Password = rep name (lowercase, no spaces)

## Deployment

### GitHub Pages (recommended)
1. Push this folder to a GitHub repository
2. Go to **Settings → Pages → Source: main branch / root**
3. Your ERP will be live at `https://yourusername.github.io/henos-erp/`

### Netlify Drop
1. Go to [netlify.com/drop](https://netlify.com/drop)
2. Drag the entire `henos-erp/` folder onto the page
3. Get a live URL instantly

### Local
Open `index.html` directly in Chrome — works offline (data in memory only).

## Database

Currently uses **in-memory storage** (data resets on refresh).  
To connect to Supabase for persistent cloud storage:
1. Uncomment the Supabase credentials in `henos.js`
2. Run the SQL setup in your Supabase SQL Editor
3. Host the files online (Netlify / GitHub Pages)

**Supabase URL:** `https://girkqcqadeqkhgoigyyn.supabase.co`

## Currency
GH₵ — Ghanaian Cedi

## Notes
- All customer/product names auto-converted to UPPERCASE to prevent duplicates
- Invoice numbers include the rep name: `INV-JOSEPH-928371`
- New customer registration is compulsory — no skipping
- Dark mode toggle (🌙) bottom-right corner, preference saved in localStorage
