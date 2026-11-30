# 🌐 BrandCraft AI — Website Repository (`brandcraft-site`)

Static GitHub Pages marketing & onboarding site for **BrandCraft AI (`@BrandCraftAIBot`)**, serving the dedicated subdomain **`https://brandcraft.zentraai.in/`**.

---

## 📌 Repository Metadata
| Property | Value |
| :--- | :--- |
| **GitHub Repo** | `https://github.com/Maximus2301/brandcraft-site` (Public) |
| **Local Workspace** | `/home/maximus/projects/brandcraft-site` |
| **Dedicated Domain** | `https://brandcraft.zentraai.in/` |
| **Mirror / Root Link** | `https://zentraai.in/brandcraft/` (in `Maximus2301/Zentra-site`) |
| **Telegram Bot** | `https://t.me/BrandCraftAIBot` |
| **Backend Endpoint** | `https://personal-brand-agent-xl4fkzyaha-el.a.run.app` (Google Cloud Run, `asia-south1`) |
| **Hosting** | GitHub Pages (`main` branch, root `/`, `.nojekyll`) |

---

## 📁 File Structure
```text
brandcraft-site/
├── index.html    # Responsive single-file landing page (INR / USD / Telegram Stars toggle, SEO + AEO JSON-LD)
├── CNAME         # Custom domain declaration: brandcraft.zentraai.in
├── .nojekyll     # Disables Jekyll processing for fast static serving
├── robots.txt    # Crawl permission + sitemap reference
├── sitemap.xml   # Canonical XML sitemap for https://brandcraft.zentraai.in/
└── README.md     # Repository & Notion documentation
```

---

## 🚀 Key Product & Conversion Features in `index.html`
- **Zero-Dependency Static Architecture**: Pure HTML, CSS, and vanilla JavaScript matching the `zentraai.in` obsidian/gold/teal design system (`Cinzel` + `DM Sans`), responsive down to 375px mobile viewports.
- **Interactive Currency & Billing Toggle**: Switches displayed prices seamlessly across **India (INR ₹)**, **Global (USD $)**, and **Telegram Stars (`⭐ XTR`)**:
  - **Trial**: ₹0 / $0 / 0 Stars (`?start=trial`) — 7 days, 1 brand, 3 posts/day.
  - **Creator**: ₹499 / $12 / 850 Stars (`?start=plan_creator`) — 1 brand, 5 posts/day.
  - **Pro**: ₹1,299 / $24 / 1,699 Stars (`?start=plan_pro`) — 3 brands, 15 posts/day.
  - **Agency**: ₹3,999 / $59 / 3,999 Stars (`?start=plan_agency`) — 10 brands, 40 posts/day.
- **1-Tap Telegram Deep-Linking**: Every CTA opens `@BrandCraftAIBot` with contextual `?start=` parameters (`trial`, `plan_creator`, `plan_pro`, `plan_agency`) for instant trial activation or Telegram Stars checkout.
- **SEO & AEO Structured Data**:
  - `SoftwareApplication` JSON-LD schema with `@BrandCraftAIBot` `sameAs` and multi-tier `Offer` pricing.
  - `FAQPage` JSON-LD schema covering Telegram generation workflow, optional API key publishing, multi-brand workspaces, and payment options.

---

## 🌐 DNS & GitHub Pages Configuration
- **Namecheap Advanced DNS (`zentraai.in`)**:
  - Type: `CNAME Record`
  - Host: `brandcraft`
  - Value: `maximus2301.github.io.`
  - Verified resolving on Google Public DNS (`@8.8.8.8`) to GitHub Pages IPs (`185.199.108–111.153`) and serving `HTTP/1.1 200 OK`.
- **GitHub Pages Settings**:
  - Source: `main` branch, `/` root.
  - Custom Domain: `brandcraft.zentraai.in`.
  - Next Step (once negative DNS cache clears): Click **Check again** in Repo Settings $\rightarrow$ Pages and enable **Enforce HTTPS**.

---

## 🔄 Updating Content
Keep `/home/maximus/projects/llm-lab/brandcraft/index.html` and `/home/maximus/projects/brandcraft-site/index.html` in sync when updating copy or pricing, then push `main` in both repositories.
