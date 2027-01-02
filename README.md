# ServiceConnect — live site

Public Phase 1 web version of ServiceConnect, Nigeria's service marketing and
discovery marketplace. Single-file static site (`index.html`) deployed on
GitHub Pages: https://muhammadulmalik-hash.github.io/serviceconnect/

Features: search/filter by keyword (every word must match, synonyms included),
category, city and max price, plus a "Real providers only" toggle that hides
the marked example listings (one-tap clear filters, recent-search chips
saved on-device; shareable links carry ?real=1); compare up
to 3 providers side by side; 14 categories; favourites; quote requests with
optional budget + preferred date and tracking codes (WhatsApp handoff for real
providers) and on-device status tracking (Requested → Agreed → Done, or
Cancelled/Reopened) in My activity, with a one-tap JSON backup download of
your on-device data; free provider listing saved on-device (editable in My
activity, listing code unchanged, with one-tap Share on WhatsApp / Copy details) including searchable "areas you cover"
(e.g. Ikeja, Lekki) shown on cards, profiles and compare; job posts saved on-device with Share on WhatsApp / Copy, mark-done and backup included; pricing page (paid plans
launch with Paystack — no payment is taken on this site yet).

Honesty rules: example listings are marked, carry no phone numbers and no
verified badges. Paid placements are labelled Featured/Sponsored.

Full app (accounts, bookings, messaging, admin) lives in the ServiceConnect
artifact; production Next.js/Prisma backend is in `../production/`.
