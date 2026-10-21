<p align="center">
  <img src="assets/logo.svg" alt="auto-airing-animes logo" width="540">
</p>

# auto-airing-animes

Automated broadcast scheduler, RSS feed monitor, and media pipeline integrating AniList schedules, download queues, and Telegram channel distribution.

## Architecture

* **Schedule Poller**: Continuous daemon monitoring AniList release calendars and configured RSS feeds for new releases.
* **Download Worker**: Queue-based fetch engine leveraging `aria2c` for high-throughput multi-connection retrieval.
* **Muxing Pipeline**: Automated FFMPEG pipeline applying metadata tags, subtitle tracks, and audio normalizations.
* **Telegram Dispatcher**: Broadcast client automatically pushing encoded releases and episode cards to configured channels.

## Prerequisites

* Linux host or Docker runtime
* Python 3.10+
* FFMPEG
* aria2c
* MongoDB instance

## Configuration

Populate `config.env` with your API credentials:

| Variable | Description |
| :--- | :--- |
| `API_ID` | Telegram API ID from my.telegram.org |
| `API_HASH` | Telegram API Hash from my.telegram.org |
| `BOT_TOKEN` | Telegram bot token from @BotFather |
| `DATABASE_URL` | MongoDB connection string |
| `AUTH_USERS` | Space-separated Telegram user IDs of administrators |
| `CHANNELS` | Target Telegram channel IDs for broadcast |

## Deployment

### Docker

```bash
docker build -t auto-airing-animes .
docker run -d --env-file config.env auto-airing-animes
```

### Manual Setup

```bash
pip install -r requirements.txt
python3 -m bot
```

## License

GPL-3.0-or-later. See LICENSE for details.
