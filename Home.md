# tf2-autocord

Welcome to the tf2-autocord wiki!

A Discord bot that effectively negates the need for Steam Chat. Put any issues in `#help` or if you find any errors in my code put them in `#lol-wtf-happened` or any errors if you crash along with the most recent log from the logs folder for debugging purposes

## Discord Side
Firstly create yourself a discord bot [here](https://discordapp.com/developers/applications).

 - Click New Application.

 - Type your bot's name & click create.

 - Click on the sidebar where it says bot.

 - Click Add Bot.

 - Then click the button to copy your token, store this for later.

 - Invite your bot using the OAuth2 tab, scroll down to scopes & in there click bot & copy & paste the generated URL into your search bar & send it to @Gobot1234#2435 & have it added to the tf2-autocord server.


## [Download Python](https://www.python.org/downloads)
Secondly download python's latest version & [git](https://git-scm.com/downloads) if you don't already have it.
Clone all the files by typing `git clone https://github.com/Gobot1234/tf2-autocord.git` into CMD somewhere on your HDD or a VPS. On windows it will be in `C:\Users\User`.

## Setup
Next type `cd tf2-autocord & py3 -m pip install -U -r requirements.txt` (for windows it'll be something along the lines of `python3 -m pip install -U -r requirements.txt` after cding to the folder)

Then enter preferences into a file called `_preferences.py`, which you need to rename to `preferences.py`
Then rename the file called `_sensitives.py` to `sensitives.py` with details of your personal Steam account & your Discord bot's token into.

## Running

Running can be done with pm2 or CMD, to run the file in pm2 cd to the main tf2-autocord directory and type `pm2 start autocord/__main__.py` otherwise type `py3 or python3 (if you're on windows) autocord`


If you can't figure out how to get any of these, first check on the internet & then if you still can't find them DM me or use the `#help` channel on the [discord server](https://discord.gg/sx4Ytdj).

Join the discord server to get important info, updates & access to the custom emojis for your bot.
Run the appropriate file in the `Discord` folder by left clicking it.

In your discord server check your bot is online & type `!ping` to check everything is working.

If you have any issues DM me :)