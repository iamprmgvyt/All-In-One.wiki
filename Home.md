Welcome to the All-In-One wiki!
All-In-One Discord Bot

All-In-One (AIO) Bot is an open-source multifunctional Discord bot developed by iamprmgvyt.
The bot is designed to provide a wide range of utilities, moderation tools, entertainment features, and server management functions within a single package. It aims to replace the need for multiple bots by combining various commands and systems into one project.

Overview

All-In-One Bot offers a collection of slash commands (/) that cover multiple categories such as moderation, economy, games, server utilities, and user interaction.
The bot is built with Node.js and discord.js, making it compatible with modern Discord API features.

Features

Moderation 🛡️ – Manage bans, kicks, warnings, mutes, locks, and more.

Economy System 💰 – Balance, daily rewards, deposit/withdraw, shop, inventory, and work system.

Games & Fun 🎮 – Coinflip, crime, roll, rob, memes, and mini-games.

Utilities ⚙️ – Help, changelog, ping, reminders, announcements, and customizable categories/roles.

Information ℹ️ – User info, role info, server info, bot info, leaderboards, and XP system.

Ticket System 🎟️ – Open, claim, and close tickets with transcript support.

Commands

(… như phần trước mình đã liệt kê đầy đủ các lệnh …)

Development

Language: JavaScript (Node.js)

Framework: discord.js

Database: JSON-based and MongoDB support (via .env).

Structure: Modular command system with folders (admin, general, moderation, shop, stats, utils).

Deployment
1. Clone repository
git clone https://github.com/iamprmgvyt/All-In-One.git
cd All-In-One

2. Install dependencies
npm install

3. Configure .env file

Create a .env file in the root directory with the following variables:

# Bot Informations
TOKEN=your-bot-token
CLIENT_ID=your-client-id
CLIENT_SECRET=your-client-secret

# Bot prefix
PREFIX=/

# Ticket
SUPPORT_ROLE_ID=your-support-role-id

# Database
MONGODB=your-string

# Search API Key
SERP_API_KEY=Your-API-Key

4. Start the bot
npm start

License

The project is licensed under the MIT License.
