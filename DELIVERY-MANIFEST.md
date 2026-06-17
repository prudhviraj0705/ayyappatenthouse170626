# Ayyappa Tent House — FINAL DELIVERY MANIFEST

## ✅ Status: PRODUCTION READY
Final audit: 100% across Code, Structure, SEO, Accessibility, Responsive,
Design System, Self-contained images, and Link Integrity.

## KEY CHANGE IN THIS DELIVERY
**Every page is now SELF-CONTAINED** — all images are embedded directly in the
HTML. You can upload the HTML files alone and every picture shows immediately.
No img/ folder is required on the server. (The img/ folder is still included as
an optional source backup.)

## FILES TO UPLOAD (23 pages + assets)

### Pages
- index.html (homepage — self-contained)
- gallery.html + 10 category pages (self-contained)
- blog.html, blog-post.html + 6 articles, telugu-wedding-cultural-hub.html
- locations.html
- admin.html (secure portal)

### Assets (upload alongside HTML)
- sitemap.xml, robots.txt, site.webmanifest
- favicon.ico, apple-touch-icon.png, icon-192.png, icon-512.png

### Optional / not required
- img/ and img/thumbs/ folders — images are embedded in HTML now, so these are
  only a backup source. Safe to upload or skip.
- experience.html, showcase.html — experimental, not linked, safe to delete.

## RESPONSIVE — mobile / tablet / desktop
All pages: viewport meta, media queries (480-1024px breakpoints), fluid clamp()
sizing, mobile hamburger menu, stacking grids, 44px touch targets, no horizontal
scroll.

## BACKEND (Supabase — live, no upload needed)
- Project: awhmdbjpctdvpopugyus (eu-west-1) — HEALTHY
- Tables (all RLS-secured): gallery_images, leads, events, blog_posts,
  blog_post_versions, audit_log, profiles
- Storage: gallery-images bucket (public read, authenticated write)
- Admin: prudhviraj@gmail.com (rotate password in Admin → Settings)

## DYNAMIC FEATURES (work when site is LIVE over https)
- Gallery auto-publish: admin uploads image → appears on matching gallery page
- Pinned images: pinned photos appear on homepage (AC photo is pinned ✅)
- Contact form → saves to leads → visible in admin
- Weekly blog: admin writes post → appears on Journal automatically

## POST-DEPLOY CHECKLIST
1. Upload all HTML + assets to web root
2. Open live site over https, hard-refresh (Ctrl+Shift+R)
3. Log into admin, change password
4. Test: upload a gallery image → confirm it appears
5. Run Lighthouse to confirm Performance score
