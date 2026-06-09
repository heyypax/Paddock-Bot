# Race Control

Race Control is a Formula 1 Discord bot built with Python and discord.py. It includes slash commands for standings, schedule, next race details, predictions, news, and reminder automation.

## Features

- Slash commands: /ping, /help, /nextrace, /schedule, /standings, /constructors, /weekend, /predict, /leaderboard
- Admin commands: /setnewschannel, /setreminderchannel, /setpredictionchannel, /forceresults, /reload
- SQLite storage for predictions, scores, settings, and news history
- Automatic news posting from the Formula 1 RSS feed
- Reminder posting for race weekend sessions

## Setup

1. Create a Python environment.
2. Install dependencies:
   pip install -r requirements.txt
3. Copy .env.example to .env and add your Discord bot token.
4. Run the bot:
   python main.py

## Environment Variables

Create a .env file with:

DISCORD_TOKEN=your_bot_token_hereGUILD_ID=your_discord_server_id_here

Set GUILD_ID only if you want slash commands to appear immediately in one server during testing.
## Hosting

You can host the bot on any Python-capable platform such as:

- Replit
- Railway
- Render
- VPS / Linux server

Use the same environment variable setup on your host and keep the bot process running with a process manager such as systemd or PM2.

## Notes

- The bot uses SQLite under the data folder.
- News and reminder channels can be configured with the admin slash commands.
- The bot will automatically load the standings, schedule, predictions, news, and reminders cogs.
# Paddock-Bot
# Paddock-Bot
