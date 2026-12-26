# free-map-geocoding-checklist-dec-26
Free map &amp; geocoding API tiers checklist: cap maths, keys, attribution/caching, accuracy, limits, fallback, privacy, quota-end. https://t.me/day_method


1. Cap maths: map loads vs tiles vs geocode/autocomplete, tests/retries/bots/all apps on key.
2. Restrict keys by domain/app/IP; separate public/server keys; billing alerts.
3. Attribution and caching/storage permission and duration.
4. Address accuracy, postcode, language/region bias, not-found fallback.
5. Batch/waypoint/matrix, rate/sec, timeouts.
6. Offline/failure fallback: cached/static/plain address.
7. Location privacy, retention, consent, coarse vs precise.
8. Quota-end pause/bill/throttle/blank map; export saved places; keep own address copy.
