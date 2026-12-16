# jv-media — media.jackedvegans.com

Jacked Vegans Media Team pages (GitHub Pages). Backend: Worker jv-media-team (~/birdman-team-form).

- `/` — public "Jacked Vegans Media Team" roster (names + Instagram only), loads live from <worker>/roster.json. Regenerate from <worker>/team.
- `/join/` — team shipping-details form. Regenerate from <worker>/ and point fetch('/submit') at <worker>/submit.
