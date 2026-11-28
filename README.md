# WARP WireGuard on Vercel / Railway / Cloudflare Workers

Generate **Cloudflare WARP** configs as **WireGuard** or **AmneziaWG**. Deployable on **Vercel**, **Railway**, and **Cloudflare Workers**. The web panel is bilingual: **English is the primary language and Persian is the secondary language** — use the `EN` / `FA` switch at the top of the page.

ساخت کانفیگ **Cloudflare WARP** بهصورت **WireGuard** و **AmneziaWG**، قابل دیپلوی روی **Vercel**، **Railway** و **Cloudflare Workers**. پنل وب دوزبانه است: **انگلیسی زبان اصلی و فارسی زبان دوم** است (با دکمهٔ `EN` / `FA` بالای صفحه قابل تعویض).

Maintainer / نگهدارنده: [soroush-maximilian](https://github.com/soroush-maximilian) · https://github.com/soroush-maximilian

---

## Features / امکانات

**English**
- Responsive web UI with an `EN` / `FA` language switch (English first).
- One unified `/amnezia` page with two sources: paste your own WireGuard config(s), or generate a fresh WARP account on the server.
- Two output modes: **AmneziaWG** and plain **WireGuard**.
- Endpoint sources: public random list, recommended IPv4/IPv6, and your own saved list (shared `localStorage` key `warp_my_endpoints`).
- Batch generation (up to 200 endpoints) with a single ZIP download.
- AmneziaWG: light/medium/heavy Junk presets, custom or random values, `I1–I5`, `S1–S4`, `H1–H4` and Amnezia 3.0/3.1 parameters.
- Range validation (`Jmin ≤ Jmax`, `S1+56 ≠ S2`, non-overlapping `H` ranges, base64 key length, timing ranges).
- Private keys and config text are never persisted in `localStorage`; only form settings are.
- X25519 keys via native WebCrypto (no external crypto library), `no-store` responses, strict CSP.

**فارسی**
- رابط کاربری واکنشگرا با سوئیچ زبان `EN` / `FA` (انگلیسی پیشفرض).
- صفحهٔ واحد `/amnezia` با دو منبع: چسباندن کانفیگ(های) وایرگارد کاربر، یا ساخت اکانت WARP تازه روی سرور.
- دو حالت خروجی: **AmneziaWG** و **WireGuard** ساده.
- منابع Endpoint: لیست عمومی تصادفی، IPv4/IPv6 پیشنهادی و لیست شخصی (localStorage مشترک).
- ساخت دستهای تا ۲۰۰ Endpoint و دانلود ZIP.
- پارامترهای AmneziaWG شامل Junk، I/S/H و 3.0/3.1 بههمراه اعتبارسنجی دامنهها.
- کلید خصوصی و متن کانفیگ ذخیره نمیشوند؛ فقط تنظیمات فرم نگه داشته میشود.

---

## Project structure / ساختار پروژه

```
app/[[...path]]/route.js   catch-all Next.js route (Edge Runtime) -> worker
app/layout.js              metadata
src/index.js               core logic: keys, WARP registration, API routes
src/ui.js                  WireGuard page HTML
src/amnezia.html           editable source of the bilingual AmneziaWG page
src/amnezia.js             generated from amnezia.html (do not edit by hand)
scripts/build-ui.mjs       regenerates src/amnezia.js
scripts/build-worker.mjs   bundles dist/worker.js for Cloudflare Workers
dist/worker.js             single-file Cloudflare Worker build
vercel.json                Vercel framework + region
railway.json               Railway Nixpacks build + start command
wrangler.toml              Cloudflare Worker config
```

Regenerate generated files after source edits: `npm run build:ui && npm run build:worker`.

---

## Deployment / دیپلوی

### Vercel
Import the GitHub repository into Vercel (Next.js is detected automatically), or use the CLI:

```bash
npm install
npx vercel login
npm run deploy:vercel
```

Region is `iad1` in `vercel.json`; change it if WARP registration returns `403`/`429`.

### Railway
`railway.json` uses Nixpacks with `npm start`; Railway injects `PORT` automatically.

```bash
npm install -g @railway/cli
railway login
railway init             # once, links/creates the project
npm run deploy:railway
```

Or: Railway dashboard → **New Project → Deploy from GitHub repo** → select this repository. No extra settings required.

### Cloudflare Workers
`dist/worker.js` is a single ES-module Worker; `wrangler.toml` points to it.

```bash
npm run build:worker
npx wrangler login
npm run deploy:worker
```

The Worker uses WebCrypto, `fetch`, `AbortSignal.timeout` and `cf.cacheTtl`. If your account requires it, add `compatibility_flags = ["nodejs_compat"]` to `wrangler.toml`.

> Vercel and Railway run `src/index.js` through Next.js; Cloudflare Workers run the prebuilt `dist/worker.js`. Keep them in sync with `npm run build:worker`.

---

## Local development / اجرای محلی

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # production build
```

---

## Usage / طرز استفاده

**English**
1. Open `/` for plain WireGuard, or `/amnezia` for the unified builder.
2. On `/amnezia`, choose **My WireGuard** (paste one or more configs; `Extract fields` reads J/I/S/H and 3.x values) or **WARP-generated WireGuard** (fresh keys, pick an endpoint source).
3. Adjust Junk parameters, enable advanced sections only if your server supports Amnezia 1.5/2.0/3.x, then build.
4. Copy the config or download `.conf` / `.zip`.

| Preset | Jc / Jmin / Jmax |
|--------|------------------|
| Light | 3 / 40 / 70 |
| Medium | 5 / 65 / 220 |
| Heavy | 10 / 80 / 1000 |
| Custom | Valid values, or **Randomize** (Jc 3–10, Jmin 40–80) |

> Jc is a **packet count**; Jmin/Jmax are **byte sizes** and must satisfy `Jmin ≤ Jmax` (not `Jmin ≤ Jc`). Cloudflare WARP is plain WireGuard, so S/H and 3.x parameters are ignored in WARP mode.

> Default MTU is **1380**. You can increase it up to **1420** if your network needs it.

**فارسی**
1. مسیر `/` برای WireGuard ساده و `/amnezia` برای صفحهٔ واحد سازنده است.
2. در `/amnezia` یکی از دو منبع را انتخاب کنید: «وایرگارد من» (چسباندن کانفیگها و استخراج پارامترها) یا «وایرگارد ساختهشده با WARP» (کلید تازه و منبع Endpoint).
3. پارامترهای Junk را تنظیم کرده، در صورت پشتیبانی سرور بخشهای پیشرفته را فعال و کانفیگ را بسازید.
4. خروجی را کپی یا بهصورت `.conf` / `.zip` دانلود کنید.

| حالت | Jc / Jmin / Jmax |
|------|------------------|
| سبک | 3 / 40 / 70 |
| متوسط | 5 / 65 / 220 |
| سنگین | 10 / 80 / 1000 |
| دلخواه | مقادیر معتبر یا **مقادیر تصادفی** (Jc 3–10، Jmin 40–80) |

> Jc تعداد پکت است؛ Jmin/Jmax اندازه به بایتاند و باید `Jmin ≤ Jmax` باشند (نه `Jmin ≤ Jc`). سرور WARP معمولی است، بنابراین S/H و 3.x در حالت WARP نادیده گرفته میشوند.

> MTU پیشفرض **۱۳۸۰** است و در صورت نیاز تا **۱۴۲۰** قابل افزایش است.

### Custom endpoints / Endpointهای شخصی
Paste scanner output (extra text such as ping is ignored, duplicates removed):

```
162.159.192.1:2408
188.114.97.5:864 ping 45ms
[2606:4700:d0::1]:2408
```

Save it, choose **My list**, and build. One config is generated per endpoint (`sevo-wg-1`, `sevo-wg-2`, ...) using a single WARP account to avoid rate limits. Maximum 200 endpoints per request. The list lives only in your browser.

جهت یافتن Endpoint مناسب میتوانید از [اسکنر Endpoint وارپ](https://github.com/soroushse7o/warp-endpoint-scanner) استفاده کنید.

---

## API routes / مسیرهای API

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | WireGuard UI |
| `/amnezia` | GET | Unified bilingual AmneziaWG builder UI |
| `/v2ray` | GET | `wireguard://...` link |
| `/conf` | GET | WireGuard `.conf` file |
| `/raw` | GET | Compact JSON (keys, Reserved, IPv6) |
| `/full` | GET | Full Cloudflare JSON response |
| `/batch` | POST | `{"endpoints":["ip:port",...],"name":"sevo-wg"}` → one config per endpoint |
| `/help` | GET | Help text (English then Persian) |

Optional query params: `?endpoint=IP:PORT` and `?name=NAME` (1–32 chars: `A-Z a-z 0-9 _ -`).

---

## Troubleshooting / عیب‌یابی

| Message | Cause / fix |
|---------|-------------|
| `Key generation failed` | WebCrypto X25519 unavailable in the runtime; remove `export const runtime = 'edge'` from the route to use Node.js. |
| `WARP registration failed: HTTP 403/429` | Upstream rate limit; wait or change the Vercel region. |
| `WARP registration failed: HTTP 404` | WARP API version changed; update `WARP_REG_URL`. |
| `TimeoutError` / `aborted` | Increase `UPSTREAM_TIMEOUT_MS`. |

Logs: Vercel dashboard → **Logs** / `npx vercel logs`; Railway dashboard logs; `wrangler tail` for Workers.
