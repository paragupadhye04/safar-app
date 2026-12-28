# Safar by Madhurag Travels — White & Teal PWA starter

This is a responsive, installable PWA starter branded with the supplied Safar logo and white/teal interface.

## Included
- Public destination discovery page and customer enquiry form
- Home Screen install guidance for iPhone and install prompt handling where supported on Android
- Offers page and WhatsApp share links
- Demo travel desk with enquiry list, CSV export, reusable itinerary starter templates, supplier contacts and flyer-copy preview
- Local browser storage for demo data
- PWA manifest, icons and service worker

## Important before public launch
This is a front-end prototype, not a production backend. Enquiry/supplier/itinerary data currently lives only in the browser's localStorage. That means the business owner cannot see submissions from customer devices. Do not share this as a live enquiry-collection service until a secure cloud database and access policies are connected. The admin page is not authenticated in this starter. The flyer studio creates editable promotional copy only; AI image generation and image-based flyer export are not connected.

## Deploy to GitHub Pages
1. Extract the ZIP.
2. Upload the *contents* of this folder to the root of your GitHub repository (including `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js`, and `assets/`).
3. Commit changes and enable GitHub Pages for the branch/folder you use.
4. Open the HTTPS Pages URL on a phone. On iPhone, open in Safari and use Share → Add to Home Screen. On Android, open in Chrome and use Install app/Add to Home Screen when offered.

## Next production step
Connect Supabase (or another backend) for public form submissions, private owner login, row-level security, cloud itineraries, suppliers and saved flyers. Add a server-side or authenticated image-generation integration only when the desired provider and budget are selected.
