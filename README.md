# Durga Bhawan Katra Room Booking Website

Static SEO website (HTML/CSS/JS). No build step.

## Edit before publishing
1. `js/config.js` : phone, WhatsApp number, email, address
2. Replace `YOURDOMAIN.com` everywhere (canonical, sitemap, robots, schema):
   `grep -rl YOURDOMAIN.com . | xargs sed -i 's#https://YOURDOMAIN.com#https://your-real-domain.com#g'`
3. Replace `[PRICE]`, `[ADDRESS]`, `[PHONE]`, `[EMAIL]` and other `[...]` placeholders in the HTML files
4. Add real photos in `images/` and update `gallery.html`, `rooms.html`

## Deploy
Push to GitHub, then Settings > Pages > Source: GitHub Actions.
