# ArC Gestalt — Website

Marketing site for **ArC Gestalt**, a secure, strictly isolated enterprise AI platform for governed answers, embedded interfaces and predictable INR pricing.

Built with **Astro**, **Tailwind CSS**, **TypeScript** and **Biome**, deployed on **Cloudflare Pages**.

---

## Brand system

- **Palette:** canonical Arc Night and Arc Daylight tokens live in `src/styles/global.css`, derived from the ArC Gestalt palette (`#0d1117` canvas, `#161e2e` surface, `#e85d2b` → `#ffa04a` accent gradient, `#170a04` ink on accent).
- **Logos and icons:** derived brand assets live in `public/brand/`, with `public/favicon.svg` matching the brand mark and `public/og-image.png` generated from the brand lockup.
- **Metadata:** `public/site.webmanifest` exposes the app icons and theme colour for installable/PWA contexts.

Follow the brand rules: horizontal lockup in top bars, mark only at small sizes, no CSS placeholder logos, and explicit height with `width: auto`.

---

## Local development

```bash
pnpm install
pnpm run dev
```

The site runs at `http://localhost:4321`.

### Quality checks

```bash
pnpm run format
pnpm run lint
pnpm run typecheck
pnpm run build
```

---

## Deployment

Two Cloudflare Pages projects connect to the same repository:

- **Production (`organic-app`)** deploys from `main`.
- **Staging (`organic-app-staging`)** deploys from `staging`.

`wrangler.jsonc` omits a hardcoded project name so each environment resolves its own Cloudflare Pages project. Production and staging branches are protected and require the CI `validate` job (formatting, lint, typecheck and build) to pass.
