# MenuViz

**Menus that show the food.** MenuViz replaces static PDF and laminated menus with a QR code that opens a zero-install web app — diners browse dishes as live 3D over their phone camera, drop them on the table in AR at real-world scale, and share branded photos. Free for diners. Done-for-you for restaurants.

**[menuviz.app](https://menuviz.app)** · [Book a demo](https://cal.com/menuviz/demo)

## How it works

1. A diner scans the QR code on the table — no app install, ever.
2. The menu opens camera-first: swipe between dishes rendered in live 3D, customise with add-ons and variants, see prices update.
3. One tap drops the dish onto their real table in AR at true scale.
4. They capture and share a branded photo — every share is an ad.

## Repositories

Repos are named after the domain they serve.

| Repository | Serves | What it is |
| --- | --- | --- |
| [\_.menuviz.app](https://github.com/menuviz/_.menuviz.app) | `<brand>.menuviz.app` | The diner-facing menu app — every restaurant brand gets its own subdomain with its own branding, landing page, and camera-first 3D/AR menu. Try the demos: [ouii.menuviz.app](https://ouii.menuviz.app) · [brim.menuviz.app](https://brim.menuviz.app). |
| [menuviz.app](https://github.com/menuviz/menuviz.app) | [menuviz.app](https://menuviz.app) | The marketing site — one page, one goal: book a demo. |
| [qr.menuviz.app](https://github.com/menuviz/qr.menuviz.app) | qr.menuviz.app | Beacon — dynamic QR redirects with scan analytics. Print codes first, point them anywhere later, without reprinting. |
| admin.menuviz.app | admin.menuviz.app | The admin panel (private) — brands, branches, menus, and 3D model uploads, straight to the diners' menus. |

## Stack

Next.js (App Router) · TypeScript · react-three-fiber · Cloudflare Workers + R2 · Supabase · bun + nix

---

<sub>Serving restaurants that want their food to look as good online as it does on the plate.</sub>
