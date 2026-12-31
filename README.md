# Paperkutz Studios website

Static site for Paperkutz Studios (Brockton, MA). Imported from the live site at paperkutzstudios.com on Dec 30, 2026.

## Contents
- `index.html`: the full single-page site (inline CSS and JS)
- `favicon.png`, `studio-gallery-01..08.png`: images
- `audio/every-weekend-pens-pencils.mp3`: background track

## Not included yet
- Booking backend: the page calls `/api/booked-slots` and `/api/save-booking` on the same domain. That code (referenced as `worker/booking-logic.js`) runs on Cloudflare and is not public. It must be copied from the Cloudflare account.
- `media/Final PaperKutz-web.mp4`: the page references this video, but the live site returns 404 for it.
