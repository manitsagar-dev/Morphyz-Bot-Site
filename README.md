<p align="center">
  <img src="assets/logo.png" width="140" alt="Morphyz logo">
</p>

<h1 align="center">𝐌𝐨𝐫𝐩𝐡𝐲𝐳™ — One Bot. Every Community.</h1>

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1558750474885406740&permissions=8&scope=bot%20applications.commands"><img src="https://img.shields.io/badge/Add%20to-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Add to Discord"></a>
  <a href="https://discord.gg/4sHbfTXdkD"><img src="https://img.shields.io/badge/Support-Server-ff6a00?style=for-the-badge" alt="Support"></a>
</p>

Morphyz™ is an all-in-one Discord bot with a **web dashboard**: log in with Discord, pick a server where you are Owner/Admin, and set up every module from your browser.

## ⚡ Modules
| | |
|---|---|
| ☢️ **Anti-Nuke** | Stops mass channel/role deletes, kicks and bans |
| 🛡️ **AutoMod** | Anti-invite, anti-spam, mass-mention, bad words, Anti-Alt, ghost-ping |
| 🔨 **Moderation** | Ban, kick, timeout, warn, jail, purge, lock, cases |
| 📜 **Logs** | Mod, server, voice and join/leave logs |
| 🎫 **Tickets** | Dropdown panel with up to 10 categories |
| 🎉 **Giveaways** | Reaction giveaways, rerolls |
| 🔊 **Join-to-Create** | Personal VCs with public/private and invite |
| ⭐ **Leveling** | XP, level-up channel, role rewards |
| 👋 **Welcome / Goodbye / Boost / Auto-role** | Custom embeds with variables |
| 📺 **Stream alerts** | YouTube, Twitch, Kick |
| 🔢 🌟 💡 🎂 | Counting, Starboard, Suggestions, Birthdays |
| 🤖 **Morphyz AI** | `/ask` or mention the bot |
| 🔥 **Premium** | Per-server bot icon, banner, name and bio |

Type `/help` in Discord or open the **Commands** section on the website for the full list.

## 📁 Files
```
index.html        Website (home + full command guide)
dashboard.html    Web dashboard (Discord login → servers → modules)
editor.html       Site Studio (drag & drop page builder)
vercel.json       Vercel config — /api/* is proxied to the bot
assets/           Logo files
app.py            The bot (also bot.py / main.py copies)
```

## 🖥️ How the dashboard works
1. The website is hosted on **Vercel**.
2. The bot runs a small API on `DASHBOARD_PORT` (Meowlix: `25988`).
3. `vercel.json` forwards `https://<your-site>/api/*` → `http://bots.meowlix.us:25988/api/*`.
4. Discord login redirect: `https://<your-site>/api/auth/callback`. Add it in **Developer Portal → OAuth2 → Redirects**.

Bot `.env` keys for the dashboard:
```
DASHBOARD_PORT=25988
DISCORD_CLIENT_SECRET=<Developer Portal → OAuth2 → Client Secret>
DASHBOARD_URL=https://<your-site>.vercel.app
```

## 📄 License
MIT © 2026 Morphyz™ Team
