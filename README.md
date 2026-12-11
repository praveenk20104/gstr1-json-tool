# GSTR-1 CSV to JSON

Designed and developed by Praveen Kumar · https://praveenjha.netlify.app/ · praveenk20104@gmail.com

This folder is the whole website. There is no server code and no database: every file a user uploads is read and checked inside that user's own browser.

| File | What it is |
|---|---|
| index.html | The tool: page, checks, suggestions and JSON builder |
| hsn-master.js | HSN/SAC master (22,614 codes with official descriptions) |
| sw.js | Lets the site open offline after the first visit; the page itself is always fetched fresh when online |
| vercel.json | Cache and safety headers for Vercel |
| _headers | The same rules for Cloudflare Pages and Netlify |
| manifest.webmanifest, icon.svg | "Add to Home screen" on phones |

## Deploy on GitHub + Vercel

1. Create a GitHub repository and upload all the files in this folder (not the zip), so `index.html` sits at the top level.
2. On vercel.com: Add New → Project → import the repository. Framework Preset: Other. Leave Build Command and Output Directory empty. Deploy.
3. To update later, upload the changed files to GitHub and commit. Vercel redeploys by itself. Also change `VERSION` in sw.js each time.

Note: Vercel's free Hobby plan is for personal, non-commercial use. If the site is used for a business or by many people, use Vercel Pro or Cloudflare Pages.

## Deploy on Cloudflare Pages (free, best for very high traffic)

dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets → drag this folder → Deploy. The address will be `your-name.pages.dev`. Static requests and bandwidth are unlimited on the free plan.

## Why 50,000 people at once is fine

- The host only sends the same static files to everyone from a worldwide CDN. Nothing runs on a server, so there is no server to overload and no queue.
- First visit downloads about 1.6 MB (about 400 KB compressed). hsn-master.js is cached for 7 days and by the offline worker, so repeat visits load almost instantly.
- All checking runs on each user's own device: 50,000 rows are read, checked and shown in about 1 second on a normal laptop (2–3 seconds on older phones).

## Before you rely on it

GSTN does not publish an official JSON schema. Upload one generated file on the portal (Returns → GSTR-1 → Prepare offline → Upload) and compare the portal's summary with the tool's totals before filing.
