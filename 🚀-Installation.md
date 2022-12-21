> Currently, there is no Docker container automatically being built. This will be done in the future, but for now, you'll have to run from source and without container images.

## Step 1: Creating your Discord Bot
This Discord bot requires you, to register your own Discord application.
No worries, this is not complicated and can be done under 5 minutes.

### Step 1.1: Creating an Application
Go to https://discord.com/developers/applications and click on the "New Application" button.

![image](https://user-images.githubusercontent.com/30572287/208323394-f83dc999-479e-4a50-8572-39ae46291eab.png)

Then, you'll be prompted for an application name.
This is not the name, that will be shown in Discord.
Instead, it is only for you to remember what this application does.

![image](https://user-images.githubusercontent.com/30572287/208323506-2dcb31e1-1f6c-4b23-8a50-752ba8a1c89a.png)

Make sure to check the checkbox below to agree to the required ToS and policy.

### Step 1.2: Add a bot to your application
An application is not necessarily a bot. For this reason, we need to add a bot to this application.
Click on the "Bot" tab:

![image](https://user-images.githubusercontent.com/30572287/208323584-5ab1d2c7-74c1-4e42-8a30-7fc09f7d2f3e.png)

Then, click on the "Add Bot" button on the right side:

![image](https://user-images.githubusercontent.com/30572287/208323603-bb74f5b1-4e0d-436c-a25f-e9a631a0db26.png)

Confirm your action by pressing the "Yes, do it!" button:

![image](https://user-images.githubusercontent.com/30572287/208323621-ec3c4238-5977-48ad-ab05-a4548f596d1d.png)

### Step 1.3: Securing your bot

By default, everyone can invite this bot to any server.
This is bad, because they could exploit vulnerabilities to harm you.

For this reason, please uncheck the "Public bot" switch:

![image](https://user-images.githubusercontent.com/30572287/208323701-c85fe349-f163-4023-9683-143aa64cfbc1.png)

Next, check the "message content intent" switch:

![image](https://user-images.githubusercontent.com/30572287/208374921-ab2afdee-8c8e-43bd-b624-daf3009864c1.png)


Make sure to save your changes using the banner blow:

![image](https://user-images.githubusercontent.com/30572287/208972892-8d635387-64e7-4197-b228-c2a57fda8b97.png)


### Step 1.4: Inviting your bot

Now, it's time to invite your shiny new bot to your server.
Simply click on ``Oauth`` and a new menu selection will show up.
Click on ``URL Generator``:

![image](https://user-images.githubusercontent.com/30572287/208323804-c19bd825-2480-43e8-ae07-4c42996a8288.png)

Then, check the ``bot`` scope at the very top of the page:

![image](https://user-images.githubusercontent.com/30572287/208323819-28ce599a-1c30-40f3-ae84-d708b4dbb9d2.png)

Then, check the following permissions and click on the blue "Copy" button on the very bottom to copy the invitation link.

![image](https://user-images.githubusercontent.com/30572287/208323957-914cd801-41bf-4440-95ca-4dde5627d3ca.png)

Open this link in your browser and a shiny bot invitation window will appear.
Select your server and hit "Continue":

![image](https://user-images.githubusercontent.com/30572287/208324044-db04197b-93bc-417b-a75e-27614d71ebcb.png)

Make sure, that all check boxes are enabled in the following step. Click "Authorize".

![image](https://user-images.githubusercontent.com/30572287/208324071-0ec85ff7-425b-48db-b1be-848569c7da2c.png)

You're good to go to the next step, when you see this popup:

![image](https://user-images.githubusercontent.com/30572287/208972983-e0e46ee8-cf19-4f80-9ad4-5b2dce40a61f.png)

## Step 2: Running the bot itself
Until now, you just have configured the bot application for Discord.
Now, you need to host it somewhere.

<table>
<tr>
<th>
Method 1: Use Docker
</th>
<th>
Method 2: Use Docker Compose
</th>
<th>
Method 3: Run from source
</th>
</tr>
<tr>
<td>

```bash
docker run \
-p 3000:3000 \
-e DISCORD_CLIENT_TOKEN=''
-e JELLYFIN_SERVER_ADDRESS=''
-e JELLYFIN_AUTHENTICATION_USERNAME=''
-e JELLYFIN_AUTHENTICATION_PASSWORD=''
ghcr.io/manuel-rw/jellyfin-discord-music-bot:latest
```

</td>
<td>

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

</td>
<td>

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

</td>
</tr>
</table>


# Completion 💪

Congratulations 🎉! If everything went well, you have your own Discord bot now.
Give it a few minutes to start up and register the commands on your server.

If you want to make your bot look even better, you can take this optional step:
1. Go to https://discord.com/developers/applications/ again
2. Go to your application
3. Upload a shiny profile picture in the tab "Application" **and** "Bot". \
I made this modified version, which fits very well: \
![](https://github.com/manuel-rw/jellyfin-discord-music-bot/raw/master/images/discord-bot-profile-picture.png)

You can use your own as well. 💪

Use the ``/help`` if you have any questions.