# Support Page

A simple static contact form for support requests across my iOS apps.

- Single HTML file, no build step.
- Hosted on **Vercel** and **GitHub Pages** — both serve this same file, so both URLs work.
- Form submissions delivered via Formspree.

## URLs

| Host | URL |
|---|---|
| GitHub Pages | `https://amund-ring.github.io/support/` |
| Vercel | `https://support-page-hazel.vercel.app` |

New apps use the GitHub Pages URL. The four older apps still point at Vercel in
App Store Connect; move each one over the next time it ships an update, rather
than editing the metadata of live listings for no reason.

Deep-link to a preselected app with `?app=`, e.g.
`https://amund-ring.github.io/support/?app=intouch`.

Accepted values: `calibre`, `intouch`, `florence`, `meditations`, `letters`, `acim`.

## Privacy policies

One plain HTML page per app, next to `index.html`, styled like the support form:

| App | Page |
|---|---|
| Calibre – Chess Clock | `privacy-calibre.html` |
| In Touch | `privacy-intouch.html` |
| Florence Scovel Shinn | `privacy-florence.html` |

## Apps covered

- [Calibre – Chess Clock](https://amund-ring.github.io/support/?app=calibre)
- In Touch
- Florence Scovel Shinn
- Meditations by Marcus Aurelius
- Letters from a Stoic
- ACIM Workbook

Adding one means two edits in `index.html`: an `<option>` in the select, and a
matching entry in the `appMap` used for the `?app=` parameter.

## Setup notes

### Formspree

The form posts to a Formspree endpoint (`action` on the `<form>`). Free tier is
50 submissions/month, which is plenty. The endpoint ID is visible in the page
source by design — it's a public form target, not a secret.

### GitHub Pages

Settings → Pages → Deploy from a branch, `main`, `/ (root)`. **The repo must be
public**; Pages doesn't serve private repos on a free account.

### Vercel

Deploys from this repo on push, framework preset **Other** (static, no build).

Note: Vercel rejects commits whose author email isn't associated with the
account — if a deploy fails for no visible reason, check the commit's email
before looking anywhere else.

### Optional: custom domain

Both hosts support custom domains. `support.amundring.com` pointed at either
would beat both of the URLs above.
