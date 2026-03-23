# Kulish Construction — Website

A modern, responsive single-page website for Kulish Construction, specializing in custom pool tiling and residential/commercial construction.

## 🚀 Deploy to Cloudflare Pages via GitHub

### Prerequisites
- A [GitHub](https://github.com) account
- A [Cloudflare](https://dash.cloudflare.com/sign-up) account (free tier works)

---

### Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Name it `kulish-construction` (or whatever you prefer)
3. Set it to **Public** or **Private**
4. **Do NOT** initialize with a README (we already have one)
5. Click **Create repository**

### Step 2: Push This Code to GitHub

Open a terminal in this project folder and run:

```bash
git init
git add .
git commit -m "Initial commit — Kulish Construction website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/kulish-construction.git
git push -u origin main
```

> Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 3: Connect to Cloudflare Pages

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Go to **Workers & Pages** in the left sidebar
3. Click **Create** → **Pages** → **Connect to Git**
4. Authorize Cloudflare to access your GitHub account
5. Select the `kulish-construction` repository
6. Configure the build settings:
   - **Project name:** `kulish-construction`
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/`
7. Click **Save and Deploy**

Your site will be live at `https://kulish-construction.pages.dev` within a minute or two!

### Step 4 (Optional): Connect a Custom Domain

1. In your Cloudflare Pages project, go to **Custom domains**
2. Click **Set up a custom domain**
3. Enter `kulishconstruction.com` (or your domain)
4. Follow the DNS instructions Cloudflare provides
5. SSL is automatic — no extra config needed

---

## 📁 Project Structure

```
kulish-construction/
├── index.html          # The full website (single file, self-contained)
├── _headers            # Security & caching headers for Cloudflare
├── _redirects          # URL redirect rules
├── robots.txt          # Search engine crawling rules
├── sitemap.xml         # Sitemap for SEO
├── 404.html            # Custom 404 page
└── README.md           # This file
```

## ✏️ Making Changes

1. Edit `index.html` locally
2. Commit and push to GitHub:
   ```bash
   git add .
   git commit -m "Update site content"
   git push
   ```
3. Cloudflare Pages auto-deploys on every push — your changes will be live in ~30 seconds.

## 📝 Customization Checklist

- [ ] Replace placeholder phone number with real number
- [ ] Replace placeholder email with real email
- [ ] Update service area / location info
- [ ] Add real project photos to the gallery section
- [ ] Add a real headshot to the About section
- [ ] Replace sample testimonials with real client reviews
- [ ] Hook up contact form to a backend (see below)
- [ ] Update stats (projects completed, years experience, etc.)

### Contact Form Options

The contact form currently doesn't submit anywhere. Here are easy options:

- **[Formspree](https://formspree.io)** — Add `action="https://formspree.io/f/YOUR_ID" method="POST"` to the form tag
- **[Cloudflare Workers](https://developers.cloudflare.com/workers/)** — Build a serverless handler
- **[Web3Forms](https://web3forms.com)** — Free, no-signup option

---

Built with care for a great friend and a great builder 🏗️
