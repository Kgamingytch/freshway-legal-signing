# FreshWay Legal — Document Signing (DocuSeal)

Standalone project. It runs the open-source [DocuSeal](https://github.com/docusealco/docuseal) stack unchanged and adds a small static landing page for Vercel.

## What is in this repo

| File | Purpose |
| --- | --- |
| `docker-compose.yml` | Official DocuSeal Compose file, copied as-is from `docusealco/docuseal` master. Do not edit it; update by downloading it again. |
| `.env.example` | Copy to `.env` and set `HOST` (domain name of your instance). |
| `index.html`, `config.js`, `vercel.json` | Small static front page for Vercel. It links to the live DocuSeal instance. |

## Run DocuSeal with Docker Compose

Needs Docker Engine and the Docker Compose plugin on a server (version 2 or newer).

```sh
cp .env.example .env
# edit .env: HOST=localhost for local use, or your real domain name for a server
docker compose up -d
```

The official stack starts three services:

- `app` — DocuSeal (`docuseal/docuseal:latest`) on port 3000, data kept in `./docuseal`
- `postgres` — PostgreSQL 18, data kept in `./pg_data`
- `caddy` — reverse proxy for `$HOST` on ports 80 and 443, data kept in `./caddy`

For local use, open `https://localhost` (Caddy uses a local certificate) or `http://localhost:3000`.

### First-time setup

1. Open the site. DocuSeal shows the setup page for the first user.
2. Enter your name, email, password, and the App URL (for example `https://sign.example.com`).
3. The first user is the account owner. Later users can be invited from Settings → Users.

### Full signing flow

1. **Create a template** — Templates → New template, then upload a PDF.
2. **Add fields** — drag fields (Name, Signature, Date, and others) onto the page and assign a role, then save.
3. **Send for signature** — open the template, choose Send, enter the signer's email. DocuSeal creates a submission and emails the signing link.
4. **Sign** — the signer opens the link, fills the fields, and signs.
5. **Download** — on the completed submission, open Download to get the signed PDF. Or use the API: `GET /api/submissions/{id}/documents`.

### Email and API

- Signature emails need an SMTP server. Add it in Settings → Email. Without SMTP, copy the signing link from the submission and send it yourself.
- The account API key is in Settings → API. Use it in the `X-Auth-Token` header.

### Deploy on a server

Use any host that runs Docker Compose (VPS, Hetzner, DigitalOcean, Fly.io Machines, Render, Railway, and similar). Point your domain's DNS A/AAAA record to the server, set `HOST` in `.env` to that domain, and run `docker compose up -d`. Caddy gets the HTTPS certificate for you. Back up `./docuseal`, `./pg_data`, and `./caddy`.

## No-Docker option: DocuSeal Cloud

If you do not want to run a Docker server, use DocuSeal's official hosted cloud. It runs the same DocuSeal app for you.

1. Create a free account at https://docuseal.com/sign_up (Basic plan: $0, unlimited templates and storage, 10 signature-request emails per month).
2. Finish onboarding. DocuSeal gives your account a web address, for example `https://your-company.docuseal.com`.
3. Set `window.DOCUSEAL_URL` in `config.js` to that address, then commit and push so Vercel updates the landing page.
4. Sign in, create a template from a PDF, add fields, send it for signature, sign, and download the signed PDF. This works on the free plan through the web app.

Notes:
- The free Basic plan does not include the API, webhooks, or embedding. Those need Pro ($20 per user per month) or the free Developer Sandbox for API testing.
- Custom domain, company logo, and unlimited emails need Pro.

## Vercel front page

Vercel does not run Docker Compose stacks. Its serverless Functions have no persistent local disk, stop after a timeout, and scale to zero, so the DocuSeal server (Rails + PostgreSQL + background job worker + stored PDFs) is not a supported fit. Vercel's Container Runtime (beta) can run an OCI image, but DocuSeal still needs durable storage, a database, a long-lived worker, and large upload bodies that Vercel Functions do not provide. Use DocuSeal Cloud or a Docker host for the app.

Instead, this repo is a Vercel project for the static front page. It links to the running DocuSeal instance:

1. Deploy the Compose stack on a Docker host and get its public URL.
2. Edit `config.js` and set `window.DOCUSEAL_URL` to that URL.
3. Commit and push. Vercel redeploys the front page.

The front page is static only. It stores no documents and needs no environment variables.
