# Project notes for Claude Code

## Commits & deployment — IMPORTANT
- This repo **auto-deploys to Netlify** on every push to `main`.
- Netlify's plan **blocks builds from this private repo unless the commit author
  is a GitHub identity linked to the Netlify account.** The linked identity is the
  **SMPharmacy** GitHub account. Therefore:
  - **Author every commit as SMPharmacy** — this repo's git config is set to
    `user.name = SMPharmacy`,
    `user.email = 348308575+SMPharmacy@users.noreply.github.com`. Do not change it.
  - **Never add a `Co-Authored-By:` trailer** (it adds a second, unverified
    contributor and blocks the build).
- A `commit-msg` hook (`.githooks/commit-msg`, enabled via
  `git config core.hooksPath .githooks`) strips any `Co-authored-by` line
  automatically, as a safety net.

## About the site
- Static HTML/CSS/JS, **no build step**. Netlify publishes the repo root.
- Secrets live **only** in Netlify environment variables (see `.env.example`),
  never in the files.
- `netlify/functions/send-nomination.js` emails EPS nominations via Resend
  (`RESEND_API_KEY`, set in Netlify).
- The contact "booking" form uses Netlify Forms; the EPS form uses the function.
- See `HOW-TO-UPDATE.md` for the edit → push → auto-deploy workflow.

## SEO meta checklist — every new page MUST have
Follow for every page (Google Search Central, ogp.me, schema.org). Canonical base
is `https://stmatthewspharmacy.co.uk/`.

1. **`<title>`** — unique, ~50–60 chars, most important words first, pattern
   `[Page topic] in Leicester | St Matthew's Pharmacy`. The homepage and any ad
   landing page must **not** name prescription-only medicines (e.g. Mounjaro,
   Wegovy, finasteride, minoxidil) in the title.
2. **`<meta name="description">`** — unique, ~140–155 chars, accurately summarises
   the page, ends with a clear action ("Book online.", "Pop in today.").
3. **Self-referencing canonical** — `<link rel="canonical"
   href="https://stmatthewspharmacy.co.uk/<file>.html">` (absolute, https, no `#`).
4. **Exactly one `<h1>`** that matches the page topic.
5. **Robots** — `<meta name="robots" content="index,follow">` on content pages;
   `noindex` on utility/thank-you pages (e.g. `thanks.html`, any `/screen`).
6. **Open Graph** — `og:title`, `og:description` (keep in sync with the
   title/description), `og:url` (= canonical), `og:type` (`website`),
   `og:image` (`/images/og-image.jpg`, 1200×630, branded, **no medicine names**),
   `og:image:alt`, `og:site_name`, `og:locale` `en_GB`; plus
   `twitter:card` = `summary_large_image`.
7. **`<html lang="en-GB">`**, a favicon (`/images/logo-icon.svg`) and
   `apple-touch-icon` (`/images/apple-touch-icon.png`, 180×180).
8. **Structured data (JSON-LD, validate it)** — `Pharmacy`/`LocalBusiness` on the
   homepage and contact; `MedicalWebPage` on service pages (publisher → the
   `#pharmacy` node); `FAQPage` wherever visible FAQs exist; `BreadcrumbList` on
   every inner page (match the on-page `.crumb`). Keep medicine names out of the
   homepage, titles, meta descriptions and image alt text.
