# Solace Mindcare website

- Booking link: edit `bookingUrl` in `site-config.js` (every Book/Schedule button uses it). Per-provider links: `providers` in the same file.
- Rates, insurance, payment methods, social links, referral form link: edit the top of `build.py`, then run it (or edit the HTML pages).
- Add a provider: add an entry to `PV` in `build.py` (name, photo in img/, bio, specialties, booking link) and rebuild. A profile page and listing card are created automatically.
- Upload everything in this folder to `public_html`.
