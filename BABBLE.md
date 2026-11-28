# Running this bot on Babble

This copy of MonitoRSS talks to Babble (https://babble.rip) instead of Discord.
Babble speaks the same bot API, so the bot's code is unchanged apart from where it
connects. There is no `discord.ts` file: the bot is several services started
together with Docker, so `npx tsx discord.ts` will always say it can't find it.

## What you need

- Docker Desktop (Windows/Mac) or Docker Engine + Compose (Linux)
- A bot on Babble: Settings, Developer Portal, New App

## 1. Make the bot on Babble

1. Babble, Settings, Developer Portal, **New App**. Copy the **Token** it shows.
2. On the app's **General** tab, copy its **Application ID** (the client id).
3. On the **OAuth2** tab, press **Reset Secret** and copy the secret.
4. Still on **OAuth2**, press **Add Redirect** and add this address (sign-in to the dashboard comes back here):
   `http://localhost:8000/api/v1/discord/callback-v2`
   (use your own domain instead of localhost:8000 if you host it somewhere).
5. On the **Install** tab, open the **Install Link** and add the bot to your server.

## 2. Fill in `.env`

Copy `.env.example` to `.env`, then:

- Every `BOT_TOKEN_HERE` -> the Babble token (it appears 4 times).
- Every `BOT_CLIENT_ID_HERE` -> the Application ID (4 times).
- `BOT_CLIENT_SECRET_HERE` -> the secret.

The Babble addresses at the top are already set. Never share `.env`.

## 3. Start it

From this folder:

```
docker compose -f docker-compose.babble.yml up -d --build
```

The first build takes a while. Use `docker-compose.babble.yml`, not the plain
`docker-compose.yml`: the plain one downloads the original images, which only talk
to Discord.

Then open http://localhost:8000, log in with Babble, and add feeds.

## What was changed for Babble

- `services/bot-presence/src/discord-client.ts`: the bot's connection goes to Babble
  (`BOT_PRESENCE_DISCORD_API_BASE_URL`).
- `services/backend-api/src/config.ts`: the API, picture and sign-in addresses default to
  Babble (`BACKEND_API_DISCORD_API_BASE_URL`, `..._CDN_BASE_URL`, `..._WEB_BASE_URL`).
- `services/backend-api/src/services/discord-users/discord-users.service.ts` and
  `features/discord-users/discord-users.handlers.ts`: avatars, server icons and the
  invite link use those addresses.
- `services/user-feeds-next/src/delivery/discord/synzen-discord-rest.ts`: feed messages are
  sent to Babble (`USER_FEEDS_DISCORD_API_BASE_URL`).
- The dashboard's channel links and emoji pictures point at babble.rip.
- `docker-compose.babble.yml`: builds those services from this folder.
