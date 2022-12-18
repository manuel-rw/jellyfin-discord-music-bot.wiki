> Currently, there is no Docker container automatically being built. This will be done in the future, but for now, you'll have to run from source and without container images.

## Step 1: Clone the repository

```bash
git clone https://github.com/manuel-rw/jellyfin-discord-music-bot.git
cd jellyfin-discord-music-bot/
```

## Step 2: Install dependencies

```bash
yarn
```

## Step 3: Create configuration
The configuration is done using environment variables.
You can create a ``.env`` file in the root of the project:

```env
DISCORD_CLIENT_TOKEN=
JELLYFIN_SERVER_ADDRESS=
JELLYFIN_AUTHENTICATION_USERNAME=
JELLYFIN_AUTHENTICATION_PASSWORD=
```

For obtaining a client token, use the old guide from the upstream repository:
https://github.com/KGT1/jellyfin-discord-music-bot#getting-started

I will eventually add my own guide since a few steps vary slightly.

## Step 4: Start application

```bash
yarn start:prod
```