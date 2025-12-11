After you've [created your own Discord bot](https://github.com/manuel-rw/jellyfin-discord-music-bot/wiki/Discord-Bot-Guide), it's now time to install the bot on your host.

## Step 1: Obtaining the token
To connect the bot to your application, you must have the Bot token.
This can be obtained in the "Bot" page:

![image](https://github.com/manuel-rw/jellyfin-discord-music-bot/assets/30572287/98fe93b9-fc56-4e45-b1f7-5699961484c3)

Confirm your action by clicking the blue button:

![image](https://github.com/manuel-rw/jellyfin-discord-music-bot/assets/30572287/26c4f91a-0a2e-4181-9d13-9f2f3eb153cb)

If your account has 2FA enables, you'll be prompted to enter your OTP:

![image](https://github.com/manuel-rw/jellyfin-discord-music-bot/assets/30572287/9e39b31d-5170-4dca-b68c-5e1cb5f28983)

Next, click this button to copy the token:

![image](https://github.com/manuel-rw/jellyfin-discord-music-bot/assets/30572287/00ba1610-c11e-4161-8c99-3f84c1d2cacb)

> [!CAUTION]
> Treat the token like a password. It will permit applications to use your bot and all permissions associated with it. Public websites, Discords and links are frequently scanned for Discord tokens and posting them online may result in hijacking, causing your sever to be destroyed. This is why we configure permissions to be as restrictive as possible. Never send this token to anyone, no-one needs this token to help you.

## Step 2: Installing the application
Until now, we have not installed the actual application. Depending on your preference and the system used, a different installation method should be chosen.
For most casual uses, **Docker Compose will be fine, since it's easy to use, run and doesn't require much knowledge.

Regardless of your installation method, you'll need to configure some environment variables. Please be careful when setting them and store the values in a safe place.

> [!IMPORTANT]
> Do not suffix your ``JELLYFIN_SERVER_ADDRESS`` with ``/``, ``/web`` or ``/web/index.html``. This will not work. The URL must end on the base hostname, not on a subpath.

### Docker (run)

1. Install the following software (or packages) on your system:
  - Docker
2. Run the following command using a user which is in the wheel group or is authorised to use the docker service:
```bash
docker run \
-p 3000:3000 \
-e DISCORD_CLIENT_TOKEN='' \
-e JELLYFIN_SERVER_ADDRESS='' \
-e JELLYFIN_AUTHENTICATION_USERNAME='' \
-e JELLYFIN_AUTHENTICATION_PASSWORD='' \
ghcr.io/manuel-rw/jellyfin-discord-music-bot:latest
```
Replace the respective environment variables with your previously copied token, the address of your Jellyfin and the username and password of a Jellyfin user.

#### Updating
- Stop the docker container using ``docker container stop <container-name>``
- Delete the container and prune the images: ``docker container rm <container-name>`` and ``docker image prune``.
- Rerun the installation command (``docker run ...``)

### Docker (compose) (RECOMMEND)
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

#### Updating

1. Check for any braking changes
2. Run ``docker compose down``
3. Run ``docker compose pull``
4. Run ``docker compose up -d``

### Kubernetes

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jellyfin-discord-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jellyfin-discord
  template:
    metadata:
      labels:
        app: jellyfin-discord
    spec:
      containers:
        - name: jellyfin
          image: "ghcr.io/manuel-rw/jellyfin-discord-music-bot:latest"
          env:
            - name: DISCORD_CLIENT_TOKEN
              value: ""
            - name: JELLYFIN_SERVER_ADDRESS
              value: ""
            - name: JELLYFIN_AUTHENTICATION_USERNAME
              value: ""
            - name: JELLYFIN_AUTHENTICATION_PASSWORD
              value: ""
            - name: JELLYFIN_APP_NAME
              value: ""
      dnsPolicy: "None"
      dnsConfig:
        nameservers:
          - 8.8.8.8
```

### Run from source

<p>Warning: This is the most advanced installation method. Usually, you don't need this unless you know what you're doing. This method requires the following software installed on your device:</p>

<ul>
<li>Git</li>
<li>NodeJs</li>
<li>pnpm</li>
<li>FFmpeg</li>
</ul>

<b>Step 1: Downloading the source code</b>

```bash
git clone https://github.com/manuel-rw/jellyfin-discord-music-bot.git
cd jellyfin-discord-music-bot/
```

<b>Step 2: Install dependencies</b>

```bash
pnpm i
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
pnpm build
```

in the console. This will generate a new directory called ``dist/``
with a few files in it.
These files are necessary for getting the bot to work.

<b>Step 5: Start application</b>
If all previous steps went well, you can now start the bot.

```bash
pnpm start:prod
```

#### Updating
To update when running from source, perform the following steps:

1. Take a backup of your env file or environment variables
2. Run ``git checkout master``
3. Run ``git pull``
4. Read release notes for any additional changed needed when running from source
5. Run ``pnpm i``
6. Run ``pnpm build``
7. Run ``pnpm start:prod``

## Common issues
### Disallowed intent
If you get an error, like the following, you might need to fix your discord application.
```
[Nest] 28  - 06/09/2023, 7:41:35 PM   DEBUG [JellyinPlaystateService] Reported playback capabilities sucessfully
/app/node_modules/@discordjs/ws/dist/index.js:1066
        throw new Error("Used disallowed intents");
```

Ensure, that you've set the intents correctly:
![](https://media.discordapp.net/attachments/1116815857088213053/1116818245845004288/image.png?width=1165&height=506)

You might need to re-invite your bot after updating those.
If this doesn't work, you need to re-create the application.