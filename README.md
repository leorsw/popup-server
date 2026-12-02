# popup-server

Push-notification server for Muse (personal assistant).

- Fly app `popup-server`: Express server backed by Supabase (`subscriptions` table).
- `POST /api/ai-notify` — send a push notification (API-key protected).
- `GET /api/keepalive` — open health check, runs a tiny Supabase read.
- Management endpoints (`/api/devices`, `/api/unsubscribe`, `/api/update-device-name`) accept the API key or the subscribe code.
- `POST /api/subscribe` requires the subscribe code (Fly secret `SUBSCRIBE_CODE`).
- Web page (GitHub Pages): https://leorsw.github.io/popup-server/ — subscribe a device and manage devices. The page stores the subscribe code in localStorage after the first subscribe.
