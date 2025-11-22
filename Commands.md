The bot uses Discord's interactive command system, which can be accessed via the chat. Ensure that the bot can only be used from protected channels where only a selected group of users has access.

- ``/play <search:string> <next:boolean?> <type:Type?>`` Play a song, album or playlist from your media server
- ``/playlist <page:number?>`` Shows the current playlist in real time in pagination
- ``/random <count:number?>`` Enque a random mix of songs from your media server
- ``/volume <volume:number>`` Set the volume of the bot
- ``/disconnect`` Disconnect the bot from voice channels
- ``/help`` Show a help message with information regarding the bot
- ``/next`` Skip the current song
- ``/pause`` Pause or unpause playback
- ``/previous`` Go back to the previous song
- ``/shuffle`` Shuffle the current playlist randomly
- ``/status`` Show the current bot status including connection information for Jellyfin
- ``/stop`` Stop playback and clear the queue
- ``/summon`` Summon the bot to your voice channel
- ``/bot-status <activity:Activity> <status:Status> <text:string>`` Set the bot's status