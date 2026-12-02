# Handyman James — website

Plain HTML and CSS. No build tools, no frameworks, no external dependencies. Every page is a real file you can open and read.

## What's in this folder

**Pages**
- `index.html` — home page, with LocalBusiness schema
- `services.html` — services hub
- `property-management.html` — Property Care ($59/month per property) and Home Watch (add-on for owners who are away, quoted per home), with sign-up form
- `handyman-work.html` — general handyman work
- `locations.html` — service areas, with the area map
- `about.html`, `faq.html`, `contact.html`

**Town pages (5 towns x 3 services = 15)**

For Newton, Lexington, Arlington, Belmont and Waltham:

- `handyman-work-<town>.html`
- `property-management-<town>.html` — Property Care in that town; carries its own sign-up form, with the Home Watch tick-box

Each is a normal static file with its own copy, meta tags and `Service` schema.
They are linked from the town names on `locations.html`, and cross-link to each
other. They were generated from a script so the header, nav and footer stay
identical across all of them — if you change the nav, change it everywhere or
regenerate. The script is not needed to serve the site.

The property-management town pages each post with a `town` field and a
`_subject` naming the town, so enquiries tell you which page produced them.

**Assets**
- `style.css` — all styling, shared by every page
- `images/logo.png`, `images/snow-clearing.jpg`, `images/cleared-driveway.jpg`, `images/icon-512.png`
- `images/favicon.ico`, `images/apple-touch-icon.png`

**Analytics**
- `analytics.js` — Google Analytics (GA4), loaded by every page

The measurement ID is set in one place, at the top of `analytics.js`. The standard
Google snippet repeats the ID twice per page; across 11 pages that's 22 copies to keep
in step, and a page that gets missed is a hole in the data you only find by going
looking for it. Each page loads the shared file instead.

Until a real `G-` ID is filled in, the file deliberately does nothing — so the site can
deploy before the Analytics account is ready. It also skips localhost, so testing
doesn't show up as real traffic.

**Config**
- `render.yaml` — Render deployment config, and 301 redirects from the old Wix URLs (`/contact-1`, `/our-services`) to the pages that replaced them, and the client links from the app (`/contract/<code>`, `/estimate/<code>`, `/reply/<code>`), which are passed on to the app
- `sitemap.xml` — page index for search engines
- `robots.txt` — crawler permissions, points to the sitemap

---

## Forms

Three pages have working forms, all posting to the backend's public enquiry endpoint
(`https://handyman-s4l1.onrender.com/api/public/enquiry`):

- `contact.html`
- `property-management.html`

Each carries three hidden fields:

- `_subject` — labels the message by which page it came from (contact enquiry,
  or property management sign-up)
- `_redirect` — sends the visitor to `thank-you.html` after a successful submit
- `_gotcha` — a hidden honeypot field; bots fill it in, real people don't

These previously went to Formspree (form ID `meaqakbz`). That free tier capped at 50
submissions a month, which was a real risk during the September snow register rush —
once full, submissions stopped rather than queued. The backend has no such cap.

**Test each one after deploying.** Submissions only work from the live domain, not from
a file opened locally.

---

## Deploying to Render

1. Create a GitHub account and a public repository
2. Upload everything in this folder, keeping the `images/` folder structure
3. Create a Render account, connect GitHub
4. **New → Blueprint**, point it at your repo — Render reads `render.yaml` automatically
5. Render gives you a temporary address like `handyman-james-site.onrender.com`. Test everything there first — click every link, submit each form, check it on your phone.

### Then, and only then: the domain

`www.handyman-james.com` currently points at Wix. Moving it means changing DNS records — and if `info@handyman-james.com` runs through Wix's email, those records may carry your email too. Change the wrong one and the inbox goes down with the site. Worth doing carefully, together, rather than from a support article.

---

## Snow clearance

Snow clearance is no longer advertised on the site (1 December 2026). The snow pages (`snow-removal.html`, `snow-removal-<town>.html`, `snow-register.html`), the red register banner, the Snow Register menu link, and the snow sections, cards, FAQ answers and testimonial were taken out. `render.yaml` sends the old snow addresses on: a town's to its handyman page, the rest to `services.html`. The privacy notice and the texting terms still mention the snow register, because clients registered through it and their details and consent are still held. `images/snow-clearing.jpg` and `images/cleared-driveway.jpg` are no longer shown on any page.
