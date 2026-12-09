# Arun Kumar Kamaraj — portfolio

A static site: `index.html` plus `assets/`. No build step.

## Deploy to Cloudflare Pages

**Option A: upload in the browser (no tools needed)**
1. Sign in at https://dash.cloudflare.com and open **Workers & Pages → Create → Pages → Upload assets**.
2. Name the project (for example `arunkumarkamaraj`); the site will be at `arunkumarkamaraj.pages.dev`.
3. Drag this whole `portfolio` folder in and click **Deploy site**.
4. To update later: open the project → **Create new deployment** → drag the folder again.

**Option B: from the terminal**
```sh
npx wrangler login                     # opens the browser once to sign in
npx wrangler pages deploy ~/portfolio --project-name=arunkumarkamaraj
```
Run the second command again after every change.

## Add your own domain
1. Buy the domain (Cloudflare Registrar sells `.dev` at cost; `.in` needs another registrar such as GoDaddy or Hostinger).
2. In the Pages project open **Custom domains → Set up a custom domain** and enter it.
   - Bought on Cloudflare: the DNS record is added for you.
   - Bought elsewhere: either move the domain's nameservers to Cloudflare (recommended), or add the CNAME record Cloudflare shows you at your registrar.
3. HTTPS is issued automatically within a few minutes.

`_headers` sets caching and basic security headers; Cloudflare Pages reads it automatically.

## Preview locally
    cd ~/portfolio && python3 -m http.server 8000   # open http://localhost:8000

## Editing
- Experience and skills are arrays (`jobs`, `skills`) near the bottom of `index.html`; projects are plain HTML in the `#projects` section.
- Replace `assets/Arun_Kumar_Kamaraj_Resume.pdf` to update the resume.
- The cartoon's poses are in `assets/face/p0–p5.webp` (16 frames each, 640×447).
# myportfolio
