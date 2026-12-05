# Security Hardening Completion Report

**Project:** `https://www.anishreddy.online`  
**Branch:** `security-hardening` (not committed)  
**Report date:** 2026-12-05

## 1. Summary

The repository is a Next.js 16 App Router application using `next-intl`, with localized routes under `app/[locale]` and a `proxy.ts` locale handler. I added response security headers, a per-request nonce CSP, disabled the client-readable `NEXT_LOCALE` cookie, removed generic Dribbble links, added `security.txt`, and updated Next.js and its matching ESLint config to 16.5.0. `npm audit` reports zero vulnerabilities and the production build succeeds.

I cannot report a new Sentilio score. The changes have not been deployed, the required browser-console and interaction checks could not be completed, and DNS changes remain for you to apply. The scanner score is therefore **not yet verified**; I will not estimate a number. The live site remains on the old deployment until you deploy this branch.

After deployment, the application-level checks expected to pass are CSP, clickjacking protection, MIME sniffing protection, referrer policy, permissions policy, XSS legacy header, COOP, CORP, HSTS directives, and removal of `X-Powered-By`. This is an expectation from the code, not a live scanner result. DMARC, SPF hard-fail, DKIM, CAA, and DNSSEC still require the Namecheap steps below; `Server: Vercel`, HTTP/3 detection, and COEP may remain outside the attainable score.

## 2. Scan findings and status

| Finding | Status | How |
|---|---|---|
| Missing/weak security headers (reported grade F) | Fixed in branch; live verification pending | Added the headers listed in section 4. Before deployment, live responses had only `Strict-Transport-Security: max-age=63072000` among the requested headers and exposed `X-Powered-By: Next.js`. |
| No Content Security Policy | Fixed in branch; browser verification pending | Added per-request nonce CSP in `proxy.ts`, with resource sources based on the code inventory. No `unsafe-inline` or `unsafe-eval` is allowed for scripts. |
| Inline theme bootstrap | Fixed in branch | Root layout reads the request nonce and applies it to the inline theme script. Next.js reads the CSP nonce from the request policy for its own scripts. |
| `NEXT_LOCALE` cookie lacks Secure and HttpOnly | Fixed in branch; live verification pending | `next-intl` locale cookies are disabled. Localized paths already carry the chosen locale. Before deployment, `/` and `/en` emitted `NEXT_LOCALE=en; Path=/; SameSite=lax` with no `Secure` or `HttpOnly`. |
| Missing `security.txt` | Fixed in branch | Added `public/.well-known/security.txt`, using the email address you confirmed. Live availability is pending deployment. |
| Broken/generic social link | Fixed in branch | Removed the Dribbble homepage link from the Contact and Footer lists; it did not point to a personal profile. |
| Third-party script/style integrity | Needs manual action | No third-party JavaScript is loaded. Google Fonts is imported as a remote CSS `@import`; SRI cannot be attached to an `@import`. It was retained to avoid changing font rendering. Self-host the font files if SRI for all stylesheets is required. |
| Dependency vulnerabilities | Fixed | Initial audit found 17 vulnerabilities (2 critical, 6 high, 9 moderate). `npm audit fix` addressed the transitive findings; Next.js and `eslint-config-next` were updated from 16.3.1 to 16.5.0. Final `npm audit`: 0 vulnerabilities. |
| DMARC absent | Needs manual action | Public DNS lookup returned no `_dmarc` record. Add the record in section 7. |
| SPF uses `~all` | Needs manual action | Current SPF was observed as `v=spf1 include:spf.efwd.registrar-servers.com ~all`. Confirm all senders (including the app's Resend configuration) before changing to `-all`. |
| DKIM for forwarding | Needs manual action / plan-dependent | Current MX records point to Namecheap Email Forwarding. Free forwarding is inbound-only and does not sign mail sent from the domain. See section 7. |
| CAA missing | Needs manual action | Public CAA lookup returned no CAA records. Add the two records in section 7; Vercel documents Let's Encrypt as its automatic certificate issuer. |
| DNSSEC missing | Needs manual action | DNS lookup returned no DNSKEY/DS records. Enable it in Namecheap if this domain is on BasicDNS/PremiumDNS. |
| COEP | Needs manual action if required by the scanner | `Cross-Origin-Embedder-Policy: require-corp` was intentionally omitted because the site fetches fonts and model/API resources cross-origin; test every resource for compatible CORP/CORS headers before enabling it. |
| `Server: Vercel` | Cannot fix | Vercel controls this platform response header. Do not spoof or proxy around it. |
| HTTP/3 detection | Cannot fix | This is controlled by Vercel's edge/network behavior, not the application response headers. |
| Browser console, all routes, form and visual checks | Needs manual action | The Chrome UI was not approved in this session, and the local server could not be reached by the shell. See sections 5 and 10. |
| Post-deployment live recheck / Sentilio score | Needs manual action | No deployment was requested or performed. Recheck after deployment. |

## 3. Files changed

- `app/[locale]/layout.tsx` — reads the nonce supplied by `proxy.ts` and adds it to the inline theme bootstrap script.
- `next.config.js` — turns off the `X-Powered-By` response header and adds the non-CSP security headers.
- `proxy.ts` — generates a nonce and enforcing CSP per request; applies it to localized pages, API endpoints, and public file paths.
- `src/i18n/routing.ts` — disables next-intl's `NEXT_LOCALE` cookie.
- `src/components/Contact.tsx` and `src/components/Footer.tsx` — removes the generic Dribbble homepage entry.
- `public/.well-known/security.txt` — new security contact file.
- `package.json` and `package-lock.json` — updates `next` and `eslint-config-next` to `^16.5.0`, and locks the compatible, audited dependency tree. `npm audit fix` refreshed affected transitive packages.

### Exact source additions and edits

`next.config.js`:

```js
const securityHeaders = [
  { key: "X-Frame-Options", value: "DENY" },
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
  {
    key: "Permissions-Policy",
    value: "accelerometer=(), autoplay=(), camera=(), display-capture=(), encrypted-media=(), fullscreen=(self), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), midi=(), payment=(), usb=(), xr-spatial-tracking=()",
  },
  { key: "X-XSS-Protection", value: "0" },
  { key: "Cross-Origin-Opener-Policy", value: "same-origin" },
  { key: "Cross-Origin-Resource-Policy", value: "same-origin" },
  {
    key: "Strict-Transport-Security",
    value: "max-age=63072000; includeSubDomains; preload",
  },
];

const nextConfig = {
  poweredByHeader: false,
  async headers() {
    return [{ source: "/:path*", headers: securityHeaders }];
  },
};
```

`proxy.ts` policy and response handling:

```ts
const handleI18nRouting = createMiddleware(routing);

export default function proxy(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const csp = [
    "default-src 'self'",
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'`,
    "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
    "img-src 'self' data: blob:",
    "font-src 'self' data: https://fonts.gstatic.com",
    "connect-src 'self' https://portfolio-pkdj.onrender.com https://anishreddy13-skin-cancer-api.hf.space https://anishreddy13-plant-disease-api.hf.space https://anishreddy13-ai-financial-analyst.hf.space https://*.supabase.co wss://*.supabase.co",
    "media-src 'self' blob:",
    "object-src 'none'",
    "base-uri 'self'",
    "form-action 'self'",
    "frame-ancestors 'none'",
    "upgrade-insecure-requests",
  ].join("; ");

  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("Content-Security-Policy", csp);
  requestHeaders.set("x-nonce", nonce);
  const requestWithCsp = new NextRequest(request, { headers: requestHeaders });
  const response =
    request.nextUrl.pathname.startsWith("/api/") ||
    request.nextUrl.pathname.includes(".")
      ? NextResponse.next({ request: { headers: requestHeaders } })
      : handleI18nRouting(requestWithCsp);
  response.headers.set("Content-Security-Policy", csp);
  return response;
}

export const config = {
  matcher: ["/((?!_next|_vercel).*)"],
};
```

Exact layout, routing, and package edits:

```diff
// app/[locale]/layout.tsx
+import { headers } from "next/headers";
...
+  const nonce = (await headers()).get("x-nonce") ?? undefined;
...
-        <script dangerouslySetInnerHTML={{ __html: `
+        <script nonce={nonce} dangerouslySetInnerHTML={{ __html: `

// src/i18n/routing.ts
-  defaultLocale: 'en'
+  defaultLocale: 'en',
+  localeCookie: false,

// package.json
-"next": "16.3.1"
+"next": "^16.5.0"
-"eslint-config-next": "16.3.1"
+"eslint-config-next": "^16.5.0"
```

The Contact and Footer arrays each lost this entry:

```ts
{ label: "Dribbble", href: "https://dribbble.com", icon: "DR" }
```

`public/.well-known/security.txt`:

```text
Contact: mailto:anishreddy1373@gmail.com
Expires: 2027-12-05T00:00:00.000Z
Preferred-Languages: en, de
```

The full lockfile delta is in the branch's `package-lock.json`; npm regenerated it during the audited upgrade. The two direct package versions above are the intentional direct dependency changes.

## 4. Final CSP and response headers

The CSP below is sent as an enforcing `Content-Security-Policy` header. `{nonce}` is a fresh base64 nonce for each request:

```text
default-src 'self'; script-src 'self' 'nonce-{nonce}' 'strict-dynamic'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; img-src 'self' data: blob:; font-src 'self' data: https://fonts.gstatic.com; connect-src 'self' https://portfolio-pkdj.onrender.com https://anishreddy13-skin-cancer-api.hf.space https://anishreddy13-plant-disease-api.hf.space https://anishreddy13-ai-financial-analyst.hf.space https://*.supabase.co wss://*.supabase.co; media-src 'self' blob:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
```

`style-src 'unsafe-inline'` is needed for the site's inline React style properties; it does not weaken `script-src`. The external sources correspond to the Google Fonts CSS/font files, client-side model API requests, Supabase analytics, local images, upload previews, and audio/video previews found in source. No third-party script or iframe was found. COEP is omitted as explained above. CSP Report-Only was **not** run first, and browser violations have **not** been checked; that required verification remains outstanding.

| Header | Final value |
|---|---|
| Content-Security-Policy | Per-request policy above |
| X-Frame-Options | `DENY` |
| X-Content-Type-Options | `nosniff` |
| Referrer-Policy | `strict-origin-when-cross-origin` |
| Permissions-Policy | `accelerometer=(), autoplay=(), camera=(), display-capture=(), encrypted-media=(), fullscreen=(self), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), midi=(), payment=(), usb=(), xr-spatial-tracking=()` |
| X-XSS-Protection | `0` |
| Cross-Origin-Opener-Policy | `same-origin` |
| Cross-Origin-Resource-Policy | `same-origin` |
| Strict-Transport-Security | `max-age=63072000; includeSubDomains; preload` |
| X-Powered-By | Removed with `poweredByHeader: false` |
| Cross-Origin-Embedder-Policy | Not set; compatibility risk with cross-origin resources |

## 5. Before/after response capture

The pre-change production responses were captured with `curl.exe -sI` on 2026-12-05. These are the exact outputs:

The requested **local** before snapshot was not captured: local verification began after the source edits. I used the production responses above as the available pre-change baseline instead.

```text
$ curl.exe -sI https://www.anishreddy.online/
HTTP/1.1 307 Temporary Redirect
Cache-Control: public, max-age=0, must-revalidate
Content-Type: text/plain
Date: Sat, 05 Dec 2026 11:30:02 GMT
Location: /en
Server: Vercel
Set-Cookie: NEXT_LOCALE=en; Path=/; SameSite=lax
Strict-Transport-Security: max-age=63072000
X-Vercel-Id: bom1::pp9vh-1796470201708-f23efb5a9988

$ curl.exe -sI https://www.anishreddy.online/en
HTTP/1.1 200 OK
Age: 0
Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate
Content-Type: text/html; charset=utf-8
Date: Sat, 05 Dec 2026 11:30:02 GMT
Link: <https://www.anishreddy.online/en>; rel="alternate"; hreflang="en", <https://www.anishreddy.online/de>; rel="alternate"; hreflang="de", <https://www.anishreddy.online/>; rel="alternate"; hreflang="x-default"
Server: Vercel
Set-Cookie: NEXT_LOCALE=en; Path=/; SameSite=lax
Strict-Transport-Security: max-age=63072000
Vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch
X-Matched-Path: /[locale]
X-Powered-By: Next.js
X-Vercel-Cache: MISS
X-Vercel-Id: bom1::iad1::5thm9-1796470202787-3bf3945f43f2
```

An after-change local production server started successfully, but this environment could not connect to its localhost port. Thus the requested local post-change `curl -sI` output is unavailable; the command returned no headers and exit code 1. A verbose retry reported:

```text
* Trying 127.0.0.1:3000...
* connect to 127.0.0.1 port 3000 from 0.0.0.0 failed: Timed out
* Failed to connect to 127.0.0.1:3000
curl: (28) Failed to connect to 127.0.0.1:3000
```

There is no post-deployment response snapshot because this branch has not been deployed. Do not treat the configured headers as live until confirmed with `curl -sI` after deployment.

## 6. Cookie audit

| Cookie | Before | After in branch | Control/notes |
|---|---|---|---|
| `NEXT_LOCALE` | Observed on `/` and `/en`: `Path=/; SameSite=lax`; no `Secure`, no `HttpOnly` | `next-intl` locale cookie disabled; no app locale cookie should be emitted | Cookie was client-readable because next-intl uses it for locale preference. URL prefixes `/en` and `/de` preserve locale selection. Confirm after deploy. |
| Analytics/consent cookies | None found in app source or the captured response | None expected from app | The site privacy page says there are no tracking or advertising cookies. Analytics uses the Supabase client when enabled. |
| Vercel/third-party cookies | No other cookie observed in the two captured responses | Outside app control if introduced by platform/deployment features | Check only if Vercel protection or an embedded service is enabled. No third-party embed was found. |

## 7. DNS and email records for Namecheap

I made read-only public DNS lookups. Current findings: SPF is `v=spf1 include:spf.efwd.registrar-servers.com ~all`; MX records are Namecheap `eforward1` through `eforward5.registrar-servers.com`; `_dmarc` does not exist; no CAA answer or DNSKEY/DS records were returned. No DNS was changed.

| Type | Host | Value | TTL | Action |
|---|---|---|---|---|
| TXT (DMARC) | `_dmarc` | `v=DMARC1; p=none; rua=mailto:anishreddy1373@gmail.com; adkim=s; aspf=s` | Automatic / 1 hour | Add this first; reports go to the public contact address you confirmed. |
| TXT (SPF, current) | `@` | `v=spf1 include:spf.efwd.registrar-servers.com ~all` | Existing | This is the observed current value. |
| TXT (SPF, recommended if Namecheap forwarding is the only sender for the root domain) | `@` | `v=spf1 include:spf.efwd.registrar-servers.com -all` | Automatic / 1 hour | Edit the existing SPF record only after confirming no other service sends with an `@anishreddy.online` envelope/return-path. Never publish two SPF records. |
| TXT (SPF, if Resend sends using the root domain) | `@` | `v=spf1 include:spf.efwd.registrar-servers.com include:amazonses.com -all` | Automatic / 1 hour | Conditional only. Prefer Resend's exact dashboard-provided host/record; its default return-path often uses a `send` subdomain, which needs its own record. Do not add this blindly. |
| CAA | `@` | `0 issue "letsencrypt.org"` | Automatic / 1 hour | Allows Vercel's documented automatic certificate issuer. |
| CAA | `@` | `0 iodef "mailto:anishreddy1373@gmail.com"` | Automatic / 1 hour | Sends CAA incident reports to the confirmed public contact. |
| TXT (TLS-RPT, optional) | `_smtp._tls` | `v=TLSRPTv1; rua=mailto:anishreddy1373@gmail.com` | Automatic / 1 hour | Optional reports for mail transport TLS failures. |

### Namecheap steps

1. Sign in to Namecheap, open **Domain List → Manage → Advanced DNS → Host Records**.
2. Add the DMARC TXT row. In Namecheap's Host field enter `_dmarc` (not the full domain); paste the value exactly.
3. Review each outbound sender before changing SPF. The site calls the Resend email API, but the sender domain and Resend verification records are configured outside the source and were not inspected. Check the Resend domain page. Keep one SPF record and merge every legitimate sender into that single value. Move from `~all` to `-all` only after reports and test mail confirm all legitimate messages pass SPF or aligned DKIM.
4. Add the two CAA rows. Vercel's docs say its automatic TLS certificates use Let's Encrypt; the records restrict future issuers, so retain any additional issuer only if another service on the domain needs it.
5. Allow DNS to propagate, then verify the records with public DNS and send test email before tightening DMARC.

### DMARC rollout

Start with `p=none` for at least 2–4 weeks while reviewing aggregate reports and inventorying all legitimate senders. When all sources pass aligned SPF or DKIM, change to `p=quarantine; pct=25`, then increase `pct` to 100 after checking reports. Finally move to `p=reject` (again optionally ramping `pct`). With `adkim=s; aspf=s`, the authenticated domain must exactly match the visible From domain; subdomain senders need deliberate alignment.

### DKIM and forwarding

The observed `eforward*.registrar-servers.com` MX records indicate Namecheap forwarding. Namecheap's free forwarding service only forwards incoming mail and cannot send mail as `@anishreddy.online`; it has no outbound message stream for Namecheap DKIM to sign. If you have a paid Namecheap Private Email mailbox, DKIM is supported: open **Private Email → Manage → DKIM → Generate/Show**, then publish the generated TXT record (usually host `privateemail._domainkey`; older subscriptions before 2026-06-02 may use `default._domainkey`). The public key is unique to the account, so it cannot be supplied here. For Resend, use the exact DKIM record shown in Resend's domain setup; that is separate from Namecheap forwarding.

### DNSSEC

The public lookup returned no DS/DNSKEY evidence, so DNSSEC does not appear enabled. Namecheap supports DNSSEC on BasicDNS and PremiumDNS: **Domain List → Manage → Advanced DNS → DNSSEC → toggle on**. Namecheap manages the signing values automatically on those nameservers; allow about 60 minutes. If the domain uses custom nameservers, obtain DS fields from the DNS host and enter those exact values at the registrar. Namecheap's documented steps: [DNSSEC for BasicDNS/PremiumDNS](https://www.namecheap.com/support/knowledgebase/article.aspx/9723/2232/managing-dnssec-for-domains-pointed-to-premium-or-basicdns/) and [custom DNS](https://www.namecheap.com/support/knowledgebase/article.aspx/9722/2232/managing-dnssec-for-domains-pointed-to-custom-dns/).

### Optional mail standards

- **MTA-STS:** Low priority for a personal forwarding-only domain. It requires a policy file served over HTTPS at `mta-sts.anishreddy.online/.well-known/mta-sts.txt` and a `_mta-sts` TXT record; do not enforce a policy until the active MX hosts and TLS support are confirmed.
- **TLS-RPT:** Optional and useful for monitoring mail transport failures. The TXT row above is enough to receive reports, but it is not a substitute for a working MTA-STS policy.
- **BIMI:** Not worth prioritizing for a personal domain. It requires enforced DMARC (`quarantine` or `reject`), aligned SPF/DKIM, a BIMI-compliant logo, and often a mark certificate.

## 8. Build, lint, and audit results

- `npm run build` — **passed** on Next.js 16.5.0; TypeScript and production route generation completed.
- `npm run lint` — **passed** (exit code 0), with **34 warnings and 0 errors** already present in unrelated code, including `<img>`, impure render-time randomness, and state updates in effects.
- `npm audit` before fixes — **17 vulnerabilities** (2 critical, 6 high, 9 moderate).
- `npm audit` after fixes — **passed: 0 vulnerabilities** across 937 packages.
- The browser console and all-page interactive checks were not run. No tests were added or run.

## 9. Risks and side effects

- CSP is enforcing in the branch, but it was not first observed in Report-Only and could not be checked in a browser. An omitted runtime host can block a form/API request, font, or image. The configured `NEXT_PUBLIC_*_API_URL` values must match the listed CSP origins if they are overridden in Vercel.
- COEP is intentionally absent to reduce the risk of breaking cross-origin font and model/API resources.
- Disabling `NEXT_LOCALE` removes cookie-based locale memory. Explicit `/en` and `/de` paths continue to determine the locale; an unprefixed `/` may again negotiate from the request's language preference.
- HSTS is configured with a two-year lifetime, `includeSubDomains`, and `preload`. A subdomain without working HTTPS can become inaccessible in HSTS clients. Preloading is difficult and slow to undo; confirm every current and future subdomain first.
- Changing SPF to `-all` before accounting for Resend or another sender can make legitimate mail fail SPF. Do this only after checking DMARC reports and sender configuration.
- CAA restricting to Let's Encrypt can prevent certificate issuance by any other CA; Vercel documents Let's Encrypt for automatic certificates.
- Updating Next.js may expose runtime differences; the production build and linter passed, but the rendered site and interactions were not browser-verified.

## 10. Manual checklist, in order

1. Review this branch and keep the change on `security-hardening`; no commit or deployment was made.
2. In Namecheap, add the initial DMARC record and CAA records. Review Resend's domain setup before editing SPF or adding DKIM; preserve Namecheap forwarding MX records.
3. Deploy the branch to Vercel. Confirm `/` still redirects to `/en`, `/en` and `/de` load, all security headers are present, `NEXT_LOCALE` is no longer set, and `/.well-known/security.txt` returns 200.
4. In a browser, inspect the console/network for CSP violations on `/en`, `/de`, `/en/ml`, `/en/stats`, `/en/live-dashboard`, `/en/trading-copilot`, `/en/projects/ai-financial-analyst`, and its `/explainer` route. Exercise navigation, contact form, images, fonts, analytics, and model/API calls.
5. Re-run Sentilio and the HTTP Observatory/securityheaders checks. Compare the actual score and confirm no violation before describing the score as improved.
6. Review DMARC reports for 2–4 weeks; then tighten SPF and gradually move DMARC to quarantine/reject as described above.
7. Only after every subdomain is HTTPS-ready, consider submitting at [hstspreload.org](https://hstspreload.org/). Confirm the base-domain redirect and HSTS header, all subdomains, and the full `max-age=63072000; includeSubDomains; preload` response first. The preload list affects browsers before their first visit, can take months to propagate, and removal is slow. The preload service itself says the added benefit over HSTS is limited and does not recommend preloading for most sites.

## 11. Cannot fix / items that can limit the score

- **`Server: Vercel`:** platform-controlled and observed on the live site; this code cannot remove it. Do not spoof or proxy around it.
- **HTTP/3 detection:** controlled by the Vercel edge/client network; not a Next.js response-header setting.
- **DNS/email checks:** require changes at Namecheap and verification of the actual Resend sender. They are outside this repository and remain manual.
- **DKIM for forwarding-only mail:** forwarding does not sign outbound domain mail. A sending mailbox/provider must generate DKIM keys and sign messages.
- **Post-deployment score and headers:** not verifiable until you deploy; no Sentilio report was supplied beyond the stated grade, and the Chrome/browser-console permission was unavailable here.
- **Remote Google Fonts SRI:** no third-party script exists; the stylesheet is a CSS `@import` and cannot carry an integrity attribute in that form. Self-hosting those fonts is the remaining route to remove that external stylesheet dependency.
- **COEP:** omitted for cross-origin compatibility; if the scanner awards points for COEP, it may keep the result below its maximum unless every remote resource is made COEP-compatible and the feature is retested.

## Sources

- [Namecheap DNSSEC: BasicDNS/PremiumDNS](https://www.namecheap.com/support/knowledgebase/article.aspx/9723/2232/managing-dnssec-for-domains-pointed-to-premium-or-basicdns/)
- [Namecheap email forwarding](https://www.namecheap.com/support/knowledgebase/article.aspx/308/2214/how-to-set-up-free-email-forwarding/)
- [Namecheap Private Email DKIM](https://www.namecheap.com/support/knowledgebase/article.aspx/10383/2176/how-to-set-up-a-dkim-record-for-private-email/)
- [Vercel SSL certificates](https://vercel.com/docs/domains/working-with-ssl)
- [HSTS preload requirements and guidance](https://hstspreload.org/)
