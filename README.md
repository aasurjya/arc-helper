# arc-helper

**VR Archviz Pricing Studio — Sales Calculator**

A single-page static web app for generating sales quotes for VR architectural
visualization projects. Sales reps pick a project type, source assets, and
options to produce a price quote.

## Structure

- `design_cal.html` — the calculator app (canonical page)
- `_redirects` — routes `/` → `/design_cal.html` on Cloudflare Pages

## Local use

Open `design_cal.html` directly in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## Deployment

Hosted on **Cloudflare Pages**. Deploy the project root:

```sh
wrangler pages deploy . --project-name arc-helper
```
