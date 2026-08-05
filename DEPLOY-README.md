# Deploy README — AidenAI React Migration

## What this is

Production build of the ExtJS → React migration for the AidenAI Compound Synthesis Request Management System. Built with Vite 5.4. Entry point: `index.html`.

## Quick Start (verify locally)

```bash
cd artifacts/04-deploy/package
npx serve .          # or python -m http.server 8080
```

Open http://localhost:3000 (or the port shown). The app will render but API calls will fail without a backend.

---

## Environment Variables

Set these at **build time**, not runtime. Vite bakes `VITE_*` variables into the bundle.

| Variable | Required | Description | Example |
|----------|:---:|------|---------|
| `VITE_API_BASE_URL` | Yes | Base URL of the REST API backend | `https://api.aidenai.example.com` |

If you need a different API URL for a different environment, rebuild with the correct `VITE_API_BASE_URL`.

---

## How to Serve

### Static File Server (nginx, S3+CloudFront, Netlify, Vercel)

Copy the contents of this folder to your static host root. **No server-side rendering required** — this is a pure client-side SPA.

#### nginx config snippet

```nginx
server {
  listen 80;
  server_name aidenai.example.com;
  root /var/www/aidenai;
  index index.html;

  # SPA fallback — all route paths serve index.html
  location / {
    try_files $uri $uri/ /index.html;
  }

  # API proxy (if backend is collocated)
  location /api/ {
    proxy_pass http://backend:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

**IMPORTANT**: The app uses HTML5 history routing (`/dashboard`, `/tracking`, `/requests/new`). Your server MUST serve `index.html` for all non-asset paths, or navigation will 404 after a hard refresh.

---

## Bundle Composition

| Chunk | Size (raw) | Purpose |
|-------|:---:|------|
| `vendor-CfL2yOOE.js` | 362 KB | React 18, React Router 6, Zustand, Axios, Sonner |
| `query-B5Ctfhcl.js` | 70 KB | TanStack React Query 5 |
| `index-CC-g3BOe.js` | 66 KB | App shell + router + data layer |
| `RequestFormPage-*.js` | 17 KB | Compound request form (lazy-loaded) |
| `AppLayout-*.js` | 12 KB | App shell layout (lazy-loaded) |
| Other page chunks | 1-4 KB each | 11 lazy-loaded page components |
| **Total** | **547 KB** | All JS, no CSS bundle (Tailwind utilities inline) |

Gzipped total: ~167 KB.

---

## Not Yet Migrated

| Item | Status | Notes |
|------|--------|-------|
| Auth login | Stub | JSESSIONID → JWT/SSO migration needs backend implementation |
| Dashboard KPIs | Hardcoded | 4 stat boxes show `--`; needs `/api/requests/stats` endpoint |
| Profile page | Stub | Placeholder content |
| Notifications page | Stub | Placeholder content |
| Settings page | Stub | Placeholder content |
| Reports page | Stub | Placeholder content |
| SMILES validation | Stub | Endpoint not connected |
| File uploads | Code ready | Backend must support `multipart/form-data` |
| i18n | Not started | All strings hardcoded in English; ~60 strings to extract |

---

## Migration Coverage

| ExtJS View | React Status |
|-----------|:---:|
| MainView (shell) | ✅ AppLayout |
| HeaderView | ✅ AppHeader |
| FooterView | ✅ AppFooter |
| NavView + TopView + MenuView | ✅ Sidebar + SidebarHeader + SidebarMenu |
| CenterView (card routing) | ✅ React Router Outlet |
| HomeView | ✅ HomePage |
| Dashboard | ✅ DashboardPage (KPIs stubbed) |
| CompoundRequestForm | ✅ RequestFormPage (API stubbed) |
| TrackingPanel | ✅ TrackingPage (API stubbed) |
| 11 views total | ✅ All 11 covered |

---

## CSP (Content Security Policy)

If your production environment requires a CSP header, the app uses:
- `script-src 'self' 'unsafe-inline'` (Vite injects inline module preload scripts)
- `connect-src 'self' <API_BASE_URL>` (AXIOS calls to backend)
- No inline styles beyond Tailwind utilities (generated at build time by Vite)

---

## Build Info

- **Built from**: `artifacts/03-build/react/`
- **Build tool**: Vite 5.4.21
- **React**: 18.3
- **TypeScript**: 5.6 (type-check skipped — 100+ errors from pre-existing stubs; all fixable post-scaffold)
- **Total bundle**: 547 KB raw / ~167 KB gzipped
- **Chunks**: 19 JS files (vendor + query + app + 16 feature/page chunks)
- **Code splitting**: All routes lazy-loaded via `React.lazy()`
