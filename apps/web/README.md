# web

Minimal Next.js landing for Shipyard. Use the deployment form on `/#deploy`, paste a public GitHub URL, watch status, and open the live subdomain when deployment finishes. There is no application login or GitHub OAuth flow.

Production: **`https://shipyard-host.yashgupta.dev`** (nginx → `:3000`).

---

## What it does

1. `POST ${NEXT_PUBLIC_UPLOAD_API_URL}/upload` with `{ repoUrl }`
2. Receives `{ id }` (e.g. `6g3xo`)
3. Polls `GET …/status?id={id}` every 2 seconds
4. When status is `deployed`, shows:

```
https://{id}.{NEXT_PUBLIC_SITE_DOMAIN}
```

With defaults that is `https://6g3xo.shipyard-host.yashgupta.dev`.

The page itself does not serve the deployed site — that is the request-handler on `{id}.shipyard-host.yashgupta.dev`.

---

## Env (build-time)

These are baked into the Next.js client bundle:

| Variable | Example | Purpose |
|----------|---------|---------|
| `NEXT_PUBLIC_UPLOAD_API_URL` | `https://api.shipyard-host.yashgupta.dev` | Upload / status API |
| `NEXT_PUBLIC_SITE_DOMAIN` | `shipyard-host.yashgupta.dev` | Live link domain |

Local Docker Compose often uses:

```bash
NEXT_PUBLIC_UPLOAD_API_URL=http://localhost:4000
NEXT_PUBLIC_SITE_DOMAIN=shipyard-host.yashgupta.dev
```

See root [`.env.example`](../../.env.example). Compose passes these as Docker build args.

---

## Tech stack

- Next.js (App Router)
- React, TypeScript, Tailwind
- Axios for upload + status polling
- `next-themes` for dark / light mode

Main UI: `app/page.tsx` and `components/Deploy.tsx`. Legacy dashboard URLs redirect to `/#deploy`.

---

## Run

```bash
npx turbo run dev --filter=web
# or
docker compose up web
```

Open http://localhost:3000. Upload-service (and deploy-service + Redis + R2) must be reachable for a real deploy.
