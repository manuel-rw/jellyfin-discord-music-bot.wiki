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

### Step 4: About permissions
Now it's time to talk about permissions.
This is important, because [Discord Bots are frequently used to destroy servers](https://www.bleepingcomputer.com/news/security/hackers-poison-source-code-from-largest-discord-bot-platform/) and therefore permissions should be chosen carefully.

With this out of the way, let's get your fancy new bot added to your Discord!

### Step 5: Configure Invitation Links
First, navigate to the "Installation" page in the navigation on the left:
<img width="244" height="466" alt="image" src="https://github.com/user-attachments/assets/0a10768d-2ca2-4231-9c19-55ad69fc65ee" />

Next, disable the ``User Install`` option at the top of the page, since the bot does not support this context.

<img width="1028" height="474" alt="image" src="https://github.com/user-attachments/assets/d55e15b5-9dc4-4342-b8bc-e6ddf97a3d1e" />

### Step 6: Configure Install Settings
Before we can invite the bot, it is crucial that you configure the install settings correctly.
Otherwise, the bot cannot join channels, talk or interact with user messages.

To do this, scroll down on the page to "Default Install Settings", click on the dropdown and select "Bot":

<img width="1081" height="349" alt="image" src="https://github.com/user-attachments/assets/82b41083-9ee8-417f-9b3c-f2bf4e02ee1d" />

After adding bot, a new dropdown should appear below. Click it again and add the following permissions to it:

- View channels
- Send messages
- Manage messages
- Read message history
- Add reactions
- Use Slash commands
- Connect
- Speak

After this, submit the change:

<img width="1017" height="250" alt="image" src="https://github.com/user-attachments/assets/f8a084fc-8789-4f36-89d8-2b1d8c96cbea" />

### Step 7: Inviting the bot
Finally, it is time to add the bot.
Scroll up on the page and click this small copy button.

<img width="1102" height="308" alt="image" src="https://github.com/user-attachments/assets/684d8e53-3ad0-48b5-8e49-87599a5d3856" />

Next, open your browser and paste the URL. It should open Discord (either in browser or open up your Desktop App).
Select the Discord server you want to add the bot to and click ``Continue``:

<img width="499" height="692" alt="image" src="https://github.com/user-attachments/assets/ee924cf7-469f-49ba-b6c3-f38060c158bb" />

On the next page, confirm a second time that all permissions are correct and confirm with "Authorise":

<img width="499" height="692" alt="image" src="https://github.com/user-attachments/assets/81480c48-1bd4-46d9-86dc-4165fb9e5784" />

You might need to confirm your MFA (multifactor) if you enabled 2FA.
You're good to go to the next step, when you see this popup:

![image](https://user-images.githubusercontent.com/30572287/208972983-e0e46ee8-cf19-4f80-9ad4-5b2dce40a61f.png)

-------

## [Click here for going to the next chapter of this guide and finishing your installation](https://github.com/manuel-rw/jellyfin-discord-music-bot/wiki/%F0%9F%9A%80-Installation)