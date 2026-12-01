# Weblines Cloud

**Weblines Cloud (ابر وب‌لاینز)** is an Iranian PaaS, similar to Railway or Render. Connect a GitHub repo or a Docker image and get a live HTTPS address on servers in Tehran, with hourly pay-as-you-go billing in rials.

[weblines.ir](https://weblines.ir) · [Docs](https://docs.weblines.ir) · [Pricing](https://weblines.ir/pricing) · [Sign up](https://console.weblines.ir/signup)

## What you get

- **Apps and workers** from GitHub (public or private), a ZIP file, a Dockerfile, Docker Compose or a public Docker image. Node.js builds without a Dockerfile.
- **Deploy from an AI agent:** ChatGPT, Claude, Cursor, Claude Code and Gemini CLI connect over MCP and can create apps and databases, set env vars and deploy. [Guide](https://docs.weblines.ir/settings/mcp)
- **Builds that keep working when international internet is slow or cut:** npm, pip and Docker images come from an in-country mirror.
- **Managed databases:** PostgreSQL (pgvector, PostGIS), MySQL, MariaDB, MongoDB and Redis, with daily backups.
- **Cron jobs, custom domains with automatic HTTPS, and free DNS** on nameservers inside Iran.
- **Telegram bots** in one click on a server in Germany.
- **100 GB of traffic free** per organization per month.

## Repositories

| Repo | What it is |
|------|------|
| [cli](https://github.com/weblines-cloud/cli) | Command line: deploy, logs, env and lifecycle (`npm install -g weblines`) |
| [deploy-action](https://github.com/weblines-cloud/deploy-action) | GitHub Action: deploy a service and wait for the build |
| [nextjs](https://github.com/weblines-cloud/nextjs) | Next.js (App Router) starter |
| [node-api](https://github.com/weblines-cloud/node-api) | Node.js + Fastify API starter |
| [fastapi](https://github.com/weblines-cloud/fastapi) | Python FastAPI starter |
| [laravel](https://github.com/weblines-cloud/laravel) | Laravel (PHP 8.4) starter |
| [static-site](https://github.com/weblines-cloud/static-site) | Static HTML site starter |
| [telegram-bot](https://github.com/weblines-cloud/telegram-bot) | Telegram bot starter |

---

### به فارسی

وب‌لاینز یک پلتفرم ابری ایرانی شبیه Railway است: ریپوی GitHub یا ایمیج Docker را وصل می‌کنید و روی سرورهای تهران یک آدرس HTTPS زنده می‌گیرید. دیتابیس مدیریت‌شده، دیپلوی با ChatGPT و Claude، build در کندی اینترنت با میرور داخلی، و پرداخت ساعتی ریالی.

راهنماها: [دیپلوی Next.js در ایران](https://weblines.ir/blog/deploy-nextjs-iran) · [جایگزین Vercel در ایران](https://weblines.ir/blog/vercel-alternative-iran) · [جایگزین Railway، Render و Heroku](https://weblines.ir/blog/railway-render-heroku-alternative-iran)
