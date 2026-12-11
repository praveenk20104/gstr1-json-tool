# GSTR-1 CSV to JSON — deploy guide

Designed and developed by Praveen Kumar · https://praveenjha.netlify.app/ · praveenk20104@gmail.com

This folder is the whole website. It has no server code and no database: every file is processed inside the user's own browser.

| File | What it is |
|---|---|
| index.html | The tool (page, checks and JSON builder) |
| hsn-master.js | Your HSN/SAC master (22,614 codes and descriptions) |
| sw.js | Makes the site work offline after the first visit |
| manifest.webmanifest, icon.svg | Lets people "Add to Home screen" on phones |

## Free hosting on Cloudflare Pages (recommended)

1. Make a free account at dash.cloudflare.com.
2. Go to **Workers & Pages → Create → Pages → Upload assets** (direct upload).
3. Name the project, for example `gstr1-json`. Your address will be `https://gstr1-json.pages.dev`.
4. Drag this whole folder (not the zip) into the upload box, then click **Deploy**.
5. Open the address on your phone and laptop to check it.

To update later: open the project → **Create new deployment** → upload the folder again. Also change `VERSION` in sw.js (for example `gstr1-v2-2`) so returning users get the new files.

### Your own domain (optional, paid)
`*.pages.dev` is free forever. A custom name like `gstjson.in` costs about ₹500–1,000 a year from any registrar. In the Pages project open **Custom domains → Set up a domain** and follow the steps. Truly free domains (.tk, .ml and similar) are no longer offered and are unreliable for business use.

### Other free options
- **GitHub Pages:** put the files in a public repo → Settings → Pages → Deploy from branch. Address: `yourname.github.io/repo`.
- **Netlify:** app.netlify.com → Add new site → Deploy manually → drag the folder. The free plan has a monthly bandwidth limit.

## Will it handle 50,000 people at once?

Yes. The host only sends the same static files (about 1.6 MB, roughly 400 KB compressed) to each visitor; all checking and conversion runs on each person's own device. On Cloudflare Pages, static requests and bandwidth are unlimited on the free plan, served from its global network. There is no server to overload and no data is stored anywhere.

## Speed

Tested with 50,000 rows: file read, every cell checked, and the table shown in under 1 second on a laptop. Fixing a cell re-checks the whole file in well under 1 second. Older phones take roughly 2–3 times longer.

## Before you rely on it

GSTN does not publish an official JSON schema. Upload one generated file on the portal (**Returns → GSTR-1 → Prepare offline → Upload**) and match the portal's summary with the tool's totals before filing.
