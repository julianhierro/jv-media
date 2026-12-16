# jv-media — media.jackedvegans.com

Jacked Vegans media team pages (GitHub Pages).

- `/birdman/` — Birdman team shipping-details form. Posts to the Worker in ~/birdman-team-form
  (https://birdman-team-form.julianhierro.workers.dev/submit). Regenerate after editing the Worker:
  `curl -s <worker>/ | sed "s#fetch('/submit'#fetch('<worker>/submit'#; s#https://raw.githubusercontent.com/julianhierro/jv-media/main/logo.png#/logo.png#" > birdman/index.html`
- `/` — public "Jacked Vegans Media Team" roster (names + Instagram only), loads live from <worker>/roster.json. Regenerate from <worker>/team.
