# Ayyappa Tent House — Deployment Guide

## What to upload to your web host
Upload **all of these together** to your site root (e.g. public_html):

### Pages (22 HTML files)
index.html, gallery.html, gallery-*.html (10), blog.html,
blog-*.html (6), telugu-wedding-cultural-hub.html, locations.html, admin.html

### Shared assets (MUST be uploaded — pages depend on them)
- **luxe.css** — the design system (all styling for sub-pages)
- **luxe.js** — shared nav, footer, menu & interactions
- **img/** folder — all 8 photos (wedding, stage, engagement, led, floral, tent, birthday, team)

### Icons & PWA (upload to site root)
- favicon.ico, apple-touch-icon.png, icon-192.png, icon-512.png, site.webmanifest

### SEO
- sitemap.xml, robots.txt

> The homepage (index.html) has its images and styles built in, so it works alone.
> Every OTHER page needs luxe.css, luxe.js AND the img/ folder present.

## Admin panel (admin.html)
- Secured with **Supabase Auth** (real login, not a client-side password).
- Log in with a Supabase user. Two already exist; set/reset the password in
  Supabase Dashboard → Authentication → Users.
- Manage **Enquiries** (leads from the contact form) and **Gallery** images.
- admin.html is excluded from search engines via robots.txt + a noindex tag.

## Contact form → leads
- The homepage "Request a free quote" form saves to the Supabase `leads` table.
- New enquiries appear in the admin panel under **Enquiries**.

## Gallery images
- Stored in the `gallery_images` table (category, storage_url, label, sort_order).
- Currently the rows point to `img/<file>.jpg` (relative paths) — so keep the
  `img/` folder uploaded.
- To add photos later: use the admin **Gallery → Add image**. For best practice,
  upload the file to Supabase Storage (bucket `gallery-images`) and paste its
  public URL, or host the image and paste its URL.

## Tech notes
- No build step — plain HTML/CSS/JS. Works on any static host.
- Supabase project: awhmdbjpctdvpopugyus (eu-west-1).
- All DB tables use Row Level Security: public can read gallery + submit leads;
  only authenticated admins can manage data.

## Final release additions
- Favicons + PWA manifest wired into every page head
- Twitter/OG cards on every public page
- FAQ + FAQPage schema on locations.html (AI-search ready)
- Admin: SEO module · audit trail in Settings
- Database: audit_log (tamper-evident) + blog_post_versions (rollback history)
- Post-deploy: run Lighthouse in Chrome DevTools to confirm scores on the live host.


## ⚡ PERFORMANCE UPDATE (this release)
Images were extracted from inline base64 to real files for a 96% smaller homepage
(1925KB → 79KB). **You MUST upload these folders with your HTML:**
- `img/` — homepage hero, about & gallery tile photos (8 files)
- `img/thumbs/` — gallery hub & category thumbnails (7 files)

All images now use loading="lazy" for faster initial paint.
If the img/ folder is missing on the server, photos will not display.
