# Support Page

A simple static contact form for support requests across my iOS apps.

- Single HTML file, no build step.
- Hosted on Vercel.
- Form submissions delivered via Formspree.

## Setup

### 1. Create a Formspree form

1. Sign up at [formspree.io](https://formspree.io) with `ring.amund@gmail.com`.
2. Create a new form. Name it "App Support".
3. Copy the form endpoint URL (looks like `https://formspree.io/f/xxxxxxxx`).
4. In `index.html`, replace `YOUR_FORM_ID` in the form's `action` attribute with that URL.
5. Free tier: 50 submissions/month, more than enough for indie support volume.

### 2. Push to GitHub

```
git add .
git commit -m "Initial support page"
git push
```

### 3. Deploy on Vercel

1. Sign in to [vercel.com](https://vercel.com) with the same GitHub account.
2. Click "Add New… → Project".
3. Pick the `Support-Page` repository.
4. Framework preset: **Other** (it's a static site, no build needed).
5. Click Deploy.

Vercel gives you a URL like `support-page.vercel.app`. Use this URL as the **Support URL** in App Store Connect for all four apps.

### 4. Optional: custom domain

If you want a nicer URL like `support.amundring.com`, point a subdomain at Vercel via the project settings.

## Apps covered

- Florence Scovel Shinn
- Meditations by Marcus Aurelius
- Letters from a Stoic
- ACIM Workbook
