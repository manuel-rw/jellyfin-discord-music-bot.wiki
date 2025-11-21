First, you need to create a bot in the developer portal of Discord.
Please read through this guide carefully, since minor deviations will cause errors with [Discord Intents](https://discord.com/developers/docs/events/gateway#gateway-intents) and other issues.

### Step 1: Creating an Application
Go to https://discord.com/developers/applications and click on the "New Application" button.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/ab3770fe-1abf-4250-bb47-241b10340914" />

Next, a popup will open.
1. Enter "Jellyfin Discord Bot" as the name.
2. Accept the Discord terms of service and developer policy
3. Submit the form using the ``Create`` button
4. Confirm and solve the Captcha if you're prompted for it

<img width="527" height="351" alt="image" src="https://github.com/user-attachments/assets/cadc7481-8e0e-40da-a441-6f39bea81083" />

### Step 2: Configuring the Bot
Next, we'll configure the bot to have a profile picture and a more useful username.
To get started, click on the left side on ``Bot``:

<img width="240" height="318" alt="image" src="https://github.com/user-attachments/assets/94f492f9-13b1-452e-b7e6-03c40c149b24" />

Then, you can change the profile picture to something of your own or the "official" profile picture by clicking on it and uploading a picture (may also be a GIF). You can download the official picture by <a href="https://raw.githubusercontent.com/manuel-rw/jellyfin-discord-music-bot/refs/heads/dev/images/icons/jellyfin-icon-squared.png" target="_blank">clicking on this link</a>, right clicking on the page and click "Save as".

<img width="462" height="231" alt="image" src="https://github.com/user-attachments/assets/cc051c75-63f0-44da-9393-ade11e729ed0" />

Next, scroll down to "Username" and enter a more useful username.
This can be anything, but must not be in use by another user.
After you're done, don't forget to Save changes by clicking the button at the bottom.

<img width="1002" height="262" alt="image" src="https://github.com/user-attachments/assets/20e111ed-436e-4cbe-a10e-6faa927526b2" />


> [!TIP]
> Some usernames, such as ``Discord``, may be blocked. Choose your username wisely!

### Step 3: Securing your bot
Next, let's configure some security settings for your bot.

- Disable the ``Public Bot`` switch. By default, everyone can invite your bot to any server if they have the link. This is generally not something you want, since the bot can only be in one voice channel at a time.
- Enable the ``Message Content Intent``. This enables the bot to read messages and their contents which is needed for it to work.

Again; don't forget to click ``Save Changes`` at the bottom.

<img width="990" height="819" alt="image" src="https://github.com/user-attachments/assets/c6bfa101-e901-4cfe-8985-f41803472850" />

### Step 4: Inviting your bot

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

### Step 2: Running the bot itself
Until now, you just have configured the bot application for Discord.
Now, you need to host it somewhere.

## [Click here for going to the next chapter of this guide and finishing your installation](https://github.com/manuel-rw/jellyfin-discord-music-bot/wiki/%F0%9F%9A%80-Installation)