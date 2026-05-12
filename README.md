# ryan4hd12.com

Campaign website for **Ryan Rhatigan**, Republican candidate for **Colorado House District 12**, 2026 election.

Built with [Astro](https://astro.build) + [Tailwind CSS v4](https://tailwindcss.com). Deploys as a static site to [Cloudflare Pages](https://pages.cloudflare.com).

---

## Local development

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # static output to ./dist
npm run preview  # serve the built site locally
```

## Project structure

```
src/
├── components/      Header, Footer, Wordmark, PriorityCard
├── data/
│   └── priorities.ts    Source of truth for the 5 priorities (edit here)
├── layouts/
│   └── BaseLayout.astro Site shell + SEO meta
├── pages/
│   ├── index.astro          Home
│   ├── about.astro          About Ryan
│   ├── priorities.astro     Full priorities
│   ├── donate.astro         WinRed link (placeholder until URL is set)
│   ├── get-involved.astro   Volunteer form (Google Form embed placeholder)
│   └── contact.astro        Contact info
└── styles/
    └── global.css       Tailwind + brand tokens (navy / flag-red / cream)
```

---

## Things to fill in before launch

Search the codebase for `TODO` — the two placeholders are:

1. **WinRed donate URL** — `src/pages/donate.astro`, the `winRedUrl` constant. Paste the full URL of Ryan's WinRed page once it's live.
2. **Google Form embed URL** — `src/pages/get-involved.astro`, the `googleFormEmbedUrl` constant. In the Form, click `Send` → `<>` (embed) tab → copy the `src` from the iframe.

Other content to swap when ready:
- **Headshot** — replace the "Photo coming soon" placeholder in `src/pages/about.astro` with an `<img>` tag pointing to a file in `public/` (e.g. `public/ryan-headshot.jpg`).
- **Bio** — flesh out the paragraphs in `src/pages/about.astro` once Ryan sends the longer "why I'm running" story.
- **Social links** — add to `src/components/Footer.astro` when accounts exist.

---

## Deploying to Cloudflare Pages

1. Push this repo to GitHub (under the campaign's GitHub account).
2. In the Cloudflare dashboard, go to **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Pick the repo and use these build settings:
   - **Framework preset:** Astro
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
   - **Node version:** `22` (Environment variable `NODE_VERSION=22`)
4. After the first deploy succeeds, go to the project's **Custom domains** tab and add `ryan4hd12.com` and `www.ryan4hd12.com`. Cloudflare will automatically create the DNS records since the domain is already on Cloudflare.

Every push to `main` redeploys automatically.

---

## Email setup (Cloudflare Email Routing)

Goal: mail sent to `ryan@ryan4hd12.com` lands in Ryan's campaign Gmail (`ryan4hd12@gmail.com`), and Ryan can reply *as* `ryan@ryan4hd12.com`.

### 1. Forward inbound mail (Cloudflare side, 5 min)

1. In the Cloudflare dashboard for `ryan4hd12.com`, go to **Email** → **Email Routing**.
2. Click **Get started**. Cloudflare will add the required MX and TXT records to your DNS automatically.
3. Under **Routing rules**, add a custom address:
   - Custom address: `ryan@ryan4hd12.com`
   - Destination: `ryan4hd12@gmail.com`
4. Cloudflare will email `ryan4hd12@gmail.com` to verify ownership. Click the verification link.

Test by sending an email to `ryan@ryan4hd12.com` — it should land in the campaign Gmail.

### 2. Send mail *as* `ryan@ryan4hd12.com` (Gmail side)

Gmail won't relay through Cloudflare, so we use Gmail's own SMTP via an app password.

1. In Ryan's campaign Gmail, enable **2-Step Verification** at [myaccount.google.com/security](https://myaccount.google.com/security).
2. Create an **App Password** for "Mail" — Google will give you a 16-character password.
3. In Gmail, go to **Settings** (gear icon) → **See all settings** → **Accounts and Import** → **Send mail as** → **Add another email address**.
4. Fill in:
   - Name: `Ryan Rhatigan`
   - Email: `ryan@ryan4hd12.com`
   - Uncheck "Treat as an alias"
5. Next page (SMTP server):
   - SMTP server: `smtp.gmail.com`
   - Port: `587`
   - Username: `ryan4hd12@gmail.com`
   - Password: the app password from step 2
   - TLS: yes
6. Google sends a verification code to `ryan@ryan4hd12.com` (which forwards to the campaign Gmail). Paste it in.
7. In **Accounts and Import**, set "When replying to a message" → **Reply from the same address the message was sent to**.

Done. Any email Ryan sends from the campaign Gmail will go out as `ryan@ryan4hd12.com`.

---

## Volunteer form (Google Form)

1. Ryan creates a new Google Form from `ryan4hd12@gmail.com` at [forms.google.com](https://forms.google.com).
2. Title: "Volunteer with the Rhatigan campaign". Suggested fields: Name, Email, ZIP code, Phone (optional), How would you like to help? (checkboxes), Anything else?
3. In the form's **Responses** tab, click the Sheets icon to create a linked Google Sheet — responses will populate it in real time.
4. Click **Send** → `<>` (embed) tab → copy the URL from the `src=` attribute.
5. Paste it into `src/pages/get-involved.astro` as the `googleFormEmbedUrl` value. Commit and push.

---

## Required disclaimer

Every page footer includes:

> Paid for by Ryan Rhatigan HD12.

This satisfies Colorado's Fair Campaign Practices Act disclosure requirement for online communications. Do not remove it.

---

## Brand

| Token | Value | Use |
| :--- | :--- | :--- |
| `navy-900` | `#0a2540` | Primary dark, hero backgrounds |
| `navy-800` / `navy-700` | various | Body text, secondary surfaces |
| `flag-red` | `#b91c1c` | Accents, CTAs, links |
| `flag-red-dark` | `#991b1b` | Hover state |
| `cream` | `#fafaf7` | Page background, dark-text-on-light |

Fonts: **Fraunces** (display/headings), **Inter** (body). Loaded from Google Fonts in `BaseLayout.astro`.
