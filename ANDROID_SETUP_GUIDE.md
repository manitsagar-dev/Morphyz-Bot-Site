# 📱 𝐌𝐨𝐫𝐩𝐡𝐲𝐳™ — Android Setup Guide (no PC needed)

## 1. Bot on Meowlix
1. Open the Meowlix panel in Chrome → **File Manager**.
2. Upload `app.py`, `requirements.txt` and `.env` (or the full zip → **Unarchive**).
3. In `.env` fill: `DISCORD_TOKEN`, `OWNER_ID`, `DASHBOARD_PORT=25988`, `DISCORD_CLIENT_SECRET`, `DASHBOARD_URL`.
4. Press **Start**. In the console you should see `[DASHBOARD] Web dashboard API listening on 0.0.0.0:25988`.

## 2. Discord Developer Portal
1. discord.com/developers → your app → **OAuth2**.
2. Copy the **Client Secret** → paste into `.env` as `DISCORD_CLIENT_SECRET`.
3. **Redirects → Add** → `https://<your-site>.vercel.app/api/auth/callback` → **Save**.

## 3. Website on Vercel
1. Upload the site files (`index.html`, `dashboard.html`, `editor.html`, `vercel.json`, `assets/`) to your Vercel project.
2. Redeploy. Open `https://<your-site>.vercel.app/dashboard` → **Login with Discord**.

## 4. In Discord
- `/help`: every command, by category
- `/ask`: Morphyz AI
- Or set everything up from the dashboard 🎉
