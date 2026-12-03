# Contact the car owner

<p align="center"><img src="docs/cover.jpg" alt="QR contact card for a car owner" width="100%"></p>

<p align="center">
  <a href="https://kyrylohn.github.io/car-link-bio/"><img src="https://img.shields.io/badge/live-GitHub%20Pages-222?logo=github" alt="Live page"></a>
  <img src="https://img.shields.io/badge/Cloudflare-Workers%20%2B%20KV-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers + KV">
  <img src="https://img.shields.io/badge/Telegram-bot-26A5E4?logo=telegram&logoColor=white" alt="Telegram">
  <img src="https://img.shields.io/badge/UI-UA%20%7C%20EN-ffd500" alt="UI: Ukrainian and English">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="License: MIT"></a>
</p>

A page for a QR sticker on the car: someone next to the car can call the owner,
open Telegram, or send a short report (what happened, a comment, a photo and,
optionally, their location). Live: https://kyrylohn.github.io/car-link-bio/

## Screenshots

| Light | Dark |
|:---:|:---:|
| <img src="docs/screen-light.png" alt="Light theme" width="260"> | <img src="docs/screen-dark.png" alt="Dark theme" width="260"> |

## How it works

- `index.html`, `css/style.css`, `js/script.js`: static page, Ukrainian and English,
  light and dark themes. No build step.
- `worker/`: Cloudflare Worker `car-notify` that forwards reports and visit
  notifications to a Telegram group. The bot token lives only in the Worker as a secret.

The Worker exposes:

- `POST /report`: multipart form with `issue`, `text`, `name`, `lang`, optional `photo`
  and `lat`/`lon`/`acc`; sends a message or photo, plus a map pin if a location was shared
- `POST /visit`: sends a "page opened" message (location by IP, network, device), returns a signed `ref`
- `POST /update`: edits that message with time on page and actions (call, Telegram, report)
- `GET /status?t=ticket`: the owner's reply to a report, shown live on the page
- `POST /tg`: Telegram webhook for the reply buttons under each report ("coming in 5 min" etc.), stored in KV

## Privacy

- A visit notification includes the approximate location by IP, the network and the device, taken from the request (Cloudflare metadata and the user agent).
- No cookies and no third-party analytics. `localStorage` keeps only the chosen language, a visit counter and the ticket of a pending report.
- Precise location is sent only if the visitor ticks "share location" and the browser grants permission.
- Reports and photos go straight to Telegram. The Worker stores only the owner's reply in KV, for 24 hours, so the page can show it.

## Deploy the Worker

```bash
cd worker
npx wrangler deploy
npx wrangler secret put BOT_TOKEN        # Telegram bot token, never commit it
npx wrangler secret put WEBHOOK_SECRET   # random string, also passed to setWebhook as secret_token
```

Set `CHAT_ID` in `wrangler.toml` to the Telegram group ID.

## QR code

Point the QR code at `https://kyrylohn.github.io/car-link-bio/?qr=windshield`.
The `qr` value shows up in the visit notification, so different stickers can be told apart.

## License

MIT, see [LICENSE](LICENSE).
