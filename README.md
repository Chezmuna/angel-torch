# Angel Torch Foundation — Website

A fast, static, SEO-optimised website for Angel Torch Foundation, built to
deploy on Vercel with zero build step. Pure HTML/CSS/JS — no framework,
no npm install required.

## What's included

| Page | Purpose |
|---|---|
| `index.html` | Homepage — mission, focus areas, scholar/testimonial highlights, CTA |
| `about.html` | Full story + all 10 Aims & Objectives |
| `programs.html` | Education Support & Economic Empowerment detail + project timeline |
| `apply.html` | **Online scholarship application form with document upload** |
| `recipients.html` | Published, filterable list of successful scholarship candidates |
| `testimonials.html` | Testimonial wall |
| `contact.html` | Contact details, partnership inquiry form, map, social links |
| `404.html` | Custom not-found page |

Design tokens (colors, type) live in `css/style.css`. The palette — deep
navy, torch red, wing blue, warm paper — was sampled directly from your
logo (`images/logo.png`).

## 1. Deploy to Vercel

**Fastest path (no local setup):**
1. Create a new GitHub repository and push this whole folder to it (or drag-and-drop it into a new repo via GitHub's web UI).
2. Go to [vercel.com/new](https://vercel.com/new), import that repository.
3. Framework preset: choose **"Other"** — no build command, no output directory needed. Click **Deploy**.
4. Once live, add your custom domain (`angeltorchfoundation.org`) under **Project → Settings → Domains**.

**Alternative (Vercel CLI):**
```bash
npm i -g vercel
cd angel-torch
vercel        # preview deploy
vercel --prod # production deploy
```

## 2. Connect the forms (required before launch)

Both the scholarship application form and the contact form submit through
[Web3Forms](https://web3forms.com) — a free service that emails
submissions (including attached documents) straight to your inbox, with
no database or server needed.

1. Go to https://web3forms.com and sign up with `info@angeltorchfoundation.org`.
2. Copy the **Access Key** it gives you.
3. Open `js/config.js` and replace:
   ```js
   const WEB3FORMS_ACCESS_KEY = "REPLACE_WITH_WEB3FORMS_ACCESS_KEY";
   ```
   with your real key.
4. Redeploy (push to GitHub — Vercel redeploys automatically).

Until this is set, both forms show a clear on-screen notice instead of
failing silently, so you'll know immediately if it's still unconfigured.

**Free tier limits:** Web3Forms' free plan covers moderate volume with
file attachments. If application volume grows, consider their paid tier
or migrating to a database-backed setup (Vercel Postgres/Blob + a
serverless API route) — happy to help with that upgrade later.

## 3. Update content (no coding required for most of it)

- **Successful candidates** → edit `js/data/candidates.js`. Add a new
  object to the array with the scholar's name, year, category, location
  and a short summary. It appears automatically on `recipients.html`
  and the homepage filter updates itself.
- **Testimonials** → edit `js/data/testimonials.js` the same way.
- **Objectives / mission copy** → edit directly in `about.html` / `index.html`.
- **Logo / favicon** → replace `images/logo.png` and regenerate favicons if you change it.

After editing, commit and push — Vercel redeploys in under a minute.

## 4. SEO — what's already set up

- Unique `<title>` and meta description per page
- Open Graph + Twitter card tags (shares nicely on Facebook/WhatsApp)
- `sitemap.xml` and `robots.txt` at the root
- `NGO` structured data (JSON-LD) on the homepage for rich search results
- Semantic HTML, descriptive `alt` text, single `<h1>` per page
- Fast load: no JS framework, cached static assets (`vercel.json`)

**After launch:**
1. Submit `https://angeltorchfoundation.org/sitemap.xml` to
   [Google Search Console](https://search.google.com/search-console) and
   [Bing Webmaster Tools](https://www.bing.com/webmasters).
2. Update the placeholder domain `angeltorchfoundation.org` throughout
   the code (canonical tags, sitemap, JSON-LD, OG tags) if your final
   domain differs — search-and-replace is fine.
3. Consider adding your Facebook Page URL to Google Business Profile and
   linking back to the site for stronger local SEO in Lagos/Akwa Ibom.

## 5. Local preview (optional)

No build step needed — any static server works:
```bash
npx serve .
# or
python3 -m http.server 8080
```

## Project structure
```
angel-torch/
├── index.html, about.html, programs.html, apply.html,
│   recipients.html, testimonials.html, contact.html, 404.html
├── css/style.css
├── js/
│   ├── main.js              (nav toggle, footer year)
│   ├── config.js            (Web3Forms access key — edit this)
│   ├── apply-form.js        (scholarship form logic + file upload)
│   ├── contact-form.js      (contact form logic)
│   ├── render-recipients.js (renders candidates.js onto recipients.html)
│   ├── render-testimonials.js
│   └── data/
│       ├── candidates.js    (edit to publish new scholars)
│       └── testimonials.js  (edit to publish new testimonials)
├── images/ (logo + generated favicons)
├── site.webmanifest, favicon.ico
├── robots.txt, sitemap.xml
└── vercel.json
```
