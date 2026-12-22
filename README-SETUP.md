# ACLJCM Website — static deployment package

## Included
- Responsive multi-page website: Home, About, Leadership, Ministries, Events, Gallery, Sermons, News, Contact, and a local content setup helper.
- ACLJCM logo in `assets/acljcm-logo.webp`.
- Mobile navigation, searchable page lists, accessible gallery lightbox, validated contact form flow, YouTube embed placeholder, SEO/Open Graph metadata.
- No official history, leadership names, phone numbers, schedules, addresses, or church event dates have been invented.

## Deploy to the existing GitHub + Vercel project
1. Open the repository `https://github.com/acljcmmainchurch-arch/acljcm-website`.
2. Upload the contents of this ZIP to the repository root (not the enclosing folder). Ensure `index.html` is at the root.
3. Commit to `main`. Vercel should automatically deploy the update.
4. Visit `https://acljcm.org` after deployment completes.

## Required before public launch
- Replace temporary Unsplash photos with ACLJCM-owned/approved photos.
- Add approved church history, complete statement of faith, leadership names/photos/bios, and ministry contacts.
- Confirm official address, phone, email, service schedules, and social media URLs.
- Replace `EMAIL_PLACEHOLDER` in `contact.html` with the official inbox. This current form validates fields and opens the visitor's email app (mailto); it does not submit to a server. For reliable online submissions, connect Formspree, Resend, or a custom serverless endpoint.
- Replace `VIDEO_ID_PLACEHOLDER` in `sermons.html` with a real YouTube video ID.
- Add the confirmed Google Maps embed URL in `contact.html`.

## Admin/CMS security note
`admin.html` is a local browser-only draft helper using localStorage. It is NOT secure authentication, does not publish to the website, and does not sync between devices. Do not treat it as a production admin dashboard. For real event/news/sermon/gallery management, connect a CMS such as WordPress (headless), Sanity, or Supabase with server-side authentication and role-based access controls. Never put secret API keys in browser JavaScript.

## Design reference
The navigation and ministry-oriented church presentation are informed by the structure of https://pawphilippines.org/ while using independent ACLJCM branding, layout, and wording.
