After you've [created your own Discord bot](https://github.com/manuel-rw/jellyfin-discord-music-bot/wiki/%F0%9F%9A%80-Initial-Discord-Bot-Creation-Guide), it's now time to assign this to your application. For newcomers, method 1 is generally the easiest to use.

> WARNING: Do not suffix your ``JELLYFIN_SERVER_ADDRESS`` with ``/``, ``/web`` or ``/web/index.html``. This will not work. The URL must end on the base hostname, not on a subpath.

# Method 1: Use Docker run
You must install the following software:
- Docker

```bash
docker run \
-p 3000:3000 \
-e DISCORD_CLIENT_TOKEN='' \
-e JELLYFIN_SERVER_ADDRESS='' \
-e JELLYFIN_AUTHENTICATION_USERNAME='' \
-e JELLYFIN_AUTHENTICATION_PASSWORD='' \
ghcr.io/manuel-rw/jellyfin-discord-music-bot:latest
```

# Method 2: Use Docker Compose
You must install the following software:
- Docker
- Docker Compose

```yml
version: '3.3'
services:
  manuel-rw:
    ports:
      - '3000:3000'
    environment:
      - DISCORD_CLIENT_TOKEN=
      - JELLYFIN_SERVER_ADDRESS=
      - JELLYFIN_AUTHENTICATION_USERNAME=
      - JELLYFIN_AUTHENTICATION_PASSWORD=
    image: 'ghcr.io/manuel-rw/jellyfin-discord-music-bot:latest'
```

# Method 3: Run from source

<p>Warning: This is the most advanced installation method. Usually, you don't need this unless you know what you're doing. This method requires the following software installed on your device:</p>

<ul>
<li>Git</li>
<li>NodeJs</li>
<li>Yarn</li>
<li>FFmpeg</li>
</ul>

<b>Step 1: Downloading the source code</b>

```bash
git clone https://github.com/manuel-rw/jellyfin-discord-music-bot.git
cd jellyfin-discord-music-bot/
```

<b>Step 2: Install dependencies</b>

```bash
yarn
```

<b>Step 3: Create configuration</b>
Create a ``.env`` file in the root of the project:

```env
DISCORD_CLIENT_TOKEN=
JELLYFIN_SERVER_ADDRESS=
JELLYFIN_AUTHENTICATION_USERNAME=
JELLYFIN_AUTHENTICATION_PASSWORD=
```

Here, you can enter your secrets and credentials.

<b>Step 4: Build Application</b>
You're almost done!
Before you can start your new Discord bot,
you must create a production build.

You can do this by entering
```bash
yarn build
```

in the console. This will generate a new directory called ``dist/``
with a few files in it.
These files are necessary for getting the bot to work.

<b>Step 5: Start application</b>
If all previous steps went well, you can now start the bot.

```bash
yarn start:prod
```