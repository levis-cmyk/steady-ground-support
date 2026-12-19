# Go-live checklist

Everything that does **not** need your final domain is already done. These steps need it. Do them in this order, in one sitting.

Replace `YOURDOMAIN` below with your real address, for example `www.steadygroundsupport.co.ke`. Use `https://` and the exact address you chose as the primary one.

## 1. Connect the domain (GitHub Pages)

1. Buy the domain(s). Turn on WHOIS privacy.
2. Add a file named `CNAME` at the top of this repo containing only the domain, with no `https://`.
3. At your registrar, add the DNS records GitHub lists under **Settings → Pages → Custom domain**.
4. Wait for the DNS check to pass, then tick **Enforce HTTPS**.
5. If you own both `.com` and `.co.ke`, set the second one to redirect to the first at your registrar. GitHub Pages serves one custom domain per site.

## 2. Add the three domain-dependent tags

Paste into `<head>` in `index.html`, replacing the `LAUNCH:` comment:

```html
<link rel="canonical" href="https://YOURDOMAIN/">
<meta property="og:url" content="https://YOURDOMAIN/">
<meta property="og:image" content="https://YOURDOMAIN/og-image.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta name="twitter:card" content="summary_large_image">
```

`og-image.png` does not exist yet. Make a 1200 x 630 px image (the blue palette, the name "Steady Ground Support" and the line "You don't have to carry this alone.") and add it at the top of the repo. Use full `https://` addresses. WhatsApp keeps link previews for a long time, so finish the image **before** anyone shares the link.

## 3. Let search engines in

Do all of these together:

1. Delete the `<meta name="robots" content="noindex">` line (and the `PRE-LAUNCH` comment above it) in `index.html`.
2. Replace `robots.txt` with:
   ```
   User-agent: *
   Allow: /

   Sitemap: https://YOURDOMAIN/sitemap.xml
   ```
3. Add `sitemap.xml` at the top of the repo:
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
     <url><loc>https://YOURDOMAIN/</loc></url>
   </urlset>
   ```
4. Add the site to Google Search Console and submit the sitemap. Only do this now, so the temporary `github.io` address never builds up search history.

## 4. Check before you announce

- Call or check every helpline on the page, including the hours shown: NACADA 1192, Befrienders Kenya 0722 178 177, Child Helpline 116.
- Send yourself the link on WhatsApp and check the preview shows the image, title and description.
- Open the site on a real phone on mobile data. Try it at 320, 375, 768 and 1280 px wide in Chrome DevTools too.
- Visit a made-up address (`/nothing-here`) and confirm the 404 page appears with working buttons.
- Press the WhatsApp buttons and send a test message to confirm the pre-filled text arrives.
