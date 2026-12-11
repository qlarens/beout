# Be. Out!

[![CI](https://github.com/qlarens/beout/actions/workflows/ci.yml/badge.svg)](https://github.com/qlarens/beout/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Python](https://img.shields.io/badge/python-3.10+-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.x-2CA5E0?logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Telegram Mini App](https://img.shields.io/badge/Telegram-Mini%20App-26A5E4?logo=telegram&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange)

A workout tracker in Telegram for cycling, running and walking. The bot records a workout through Live Location sharing (even with the screen locked), and the Mini App shows the route and statistics and creates cards for chats and Instagram.

<p>
  <img src="docs/screenshots/home.png" width="200" alt="Home">
  <img src="docs/screenshots/card.png" width="200" alt="Workout card">
  <img src="docs/screenshots/story.png" width="200" alt="Stories card with a photo">
  <img src="docs/screenshots/admin.png" width="200" alt="Admin tab">
</p>

## Features

- **Recording:** 📎 → Location → Share My Live Location. Finish with the button, with `/stop`, or automatically after 2 hours without new points.
- **Statistics:** distance, time, speed, splits, calories, elevation gain, records, streaks, weekly and monthly summaries. GPS data is cleaned of outliers and smoothed with accuracy taken into account; tracks are snapped to roads (cycling) and footpaths (running, walking), and the path between sparse points is reconstructed along them.
- **Cards:** a 4:5 post or 1080×1920 Stories; with a map, the route only, or no map; your own photo as the background; choose which numbers to show.
- **Together:** joint workouts on one map, friend invitations, SOS contacts.
- **Groups:** weekly, monthly and streak leaderboards (`/top`), a workout feed for those who opt in, challenges (`/challenge`), group runs (`/run`), duels (`/duel`), club battles (`/clubwar`), awards and a weekly summary image, reminders (`/reminders`). Inline mode: type `@bot` in any chat to share a card, your week, records or an invitation.
- **Admin:** a tab with growth statistics, the funnel, retention and invitations for the IDs listed in `ADMIN_CHAT_ID`.
- **Data:** nothing is stored before the user gives consent; `/export` and `/delete` are available. Languages: Russian, Ukrainian, English.

## Getting started

```bash
pip install -r requirements.txt
cloudflared tunnel --url http://localhost:8080   # the Mini App requires HTTPS
BOT_TOKEN="123456:ABC..." WEBAPP_URL="https://xxxx.trycloudflare.com" python bot.py
python -m unittest tests                         # tests
```

In @BotFather: **Bot Settings → Configure Mini App → Main Mini App** = `WEBAPP_URL`; for inline mode use `/setinline` (with a placeholder such as "workout, week, records").

| Variable | Purpose |
|---|---|
| `BOT_TOKEN`, `WEBAPP_URL` | required |
| `DB_PATH`, `BACKUP_DIR` | the database (`beout.db`) and daily backups kept for 7 days |
| `ADMIN_CHAT_ID` | comma-separated administrator IDs: notifications, `/invites`, the Admin tab |
| `DEV_USER_ID` | local debugging without Telegram; never set it on the server |

## Production

A VDS with systemd: `beout` (the bot on `127.0.0.1:8090`) and `beout-tunnel` (Cloudflare → `https://beout.lilaxy.com`). Every push to `master` is deployed automatically once the tests pass ([ci.yml](.github/workflows/ci.yml) → [deploy/beout-deploy](deploy/beout-deploy)); if the bot fails to start, the release is rolled back. New server: `sudo bash deploy/setup-vds.sh "<deploy key>"`. Secrets live in `/etc/beout/`, logs in `journalctl -u beout`.

## Notes

- **Terms:** [webapp/privacy.html](webapp/privacy.html) (+ `.uk`, `.en`). If you change them, update all three, the "what's new" texts, and bump `POLICY_VERSION` in `bot.py`: the bot will ask everyone to accept them again.
- **Versions:** [CHANGELOG.md](CHANGELOG.md); the current version is `APP_VERSION` in `settings.py`.
- **Roadmap:** [docs/ROADMAP.md](docs/ROADMAP.md).
