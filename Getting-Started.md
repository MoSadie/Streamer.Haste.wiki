Welcome to Streamer.Haste! This mod allows the game [Haste](https://store.steampowered.com/app/1796470/HASTE_Broken_Worlds/) to interact with the stream automation tool [Streamer.bot](https://streamer.bot)!

On this page I'll walk you through getting everything set up from scratch!

Before we begin, here are the

## Pre-requisites
- Own [Haste](https://store.steampowered.com/app/1796470/HASTE_Broken_Worlds/) on Steam

## Step 1: Haste
1. [Install the game](steam://install/1796470)
2. [Subscribe to Streamer.Haste on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3464256363). This downloads the mod automatically.

## Step 2: Streamer.bot
1. Follow the instructions [here](https://docs.streamer.bot/get-started/installation) to install Streamer.bot.
2. (Optional) Follow the instructions [here](https://docs.streamer.bot/get-started/setup) to link your Twitch/YouTube account and broadcasting software to Streamer.bot.
3. In `Servers/Clients` -> `HTTP Server`, check the `Auto Start` button and click `Start Server`. Take note of the Address and Port for later.
4. Download the [Streamer.Haste.streamerbot](https://raw.githubusercontent.com/MoSadie/Streamer.Haste/refs/heads/main/Streamer.Haste.streamerbot) file.
5. In Streamer.bot click `Import` and drag the file into the `Import String` section. Then click the `Import` button. You'll need to renable the command in the `Commands` tab.

If you're running Streamer.bot on the same computer, that should be it! If you're running Streamer.bot on a different computer, you'll need to go to the mod settings in Haste and set the Streamer.Bot IP Address to the local IP address of the computer running Streamer.bot.

You can use the Test Event button in the mod settings to test if everything is working. If you see a message in Twitch chat, then you're all set!

## Step 3: Customization

Each event in the mod has a corresponding action in Streamer.bot. You can customize these actions to do whatever you want! For example, you can use the `Died` event to play a sound effect or trigger an scene change in your broadcasting software.

If you want to know more about how to use Streamer.bot, check out the [documentation](https://docs.streamer.bot/). It includes a list of everything built into the program, as well as a list of community made addons!

I've added a bunch of extra chat messages intentionally so you go in and modify them, make them fit your stream! Or delete them, whatever you want!