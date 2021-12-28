# Welcome to ChatRat!
The program should be relatively easy to get off the ground, with just a little bit of setup and configuration needed. You will need a twitch account you want to use as the bot, and a system that runs the program. Right now, that is any recent Windows and most Linux systems, with MacOS coming later. 

## System requirements
You will need a Windows or Linux computer, with at least like 50MB of disk space if you want it to last and ~100MB spare RAM. And more than a potato's worth of computing power. It runs beautifully on a raspberry pi 4, even my 100MB random "chat log" can't cause it to use more than 500MB RAM. That 100MB log is roughly 1.7 million "messages" long, so you will likely have time before you have to worry about system requirements. If you have a computer that struggles with it that isn't 20 years old please let me know, I'd love to see it, as well as see why it can't handle it. 

## Setting up your environment
All you need is a folder with the executable in it, as well as a `settings.json` in there. There is an example settings.json you can download from the repository and change the settings to be appropriate. Proper input for the settings file can be seen in the settings wiki (when it gets set up)
To get the executable all you need to do is download the proper one for the system you are using from one of the releases on the homepage. 

First click on the releases page for the project
![location of releases on the github repo page](https://github.com/IAmPattycakes/ChatRat/blob/master/.wiki/images/github_release_location.png)

Then click to open the assets for the release. 
![Where to click for the asset files](https://github.com/IAmPattycakes/ChatRat/blob/master/.wiki/images/github_release_asset_location.png)

Click the files you need to download them. 
![A list of the assets for a release](https://github.com/IAmPattycakes/ChatRat/blob/master/.wiki/images/github_release_assets.png)
If you are on Windows, download the windows version. If you're on linux you can find out by typing `uname -m` into a console. If it's x86_64, download the x86 package. If it's aarch64 download the arm64 package. If it's something else like armv7l download the arm package. 

## Getting the oauth code
What I've found as the easiest way to get an IRC code is to just go to https://twitchapps.com/tmi/ and connect the account there. Hit the big button, click the twitch authorize button, and you have an oauth code you can copy/paste. **DO NOT SHARE THIS CODE WITH ANYONE YOU DON'T TRUST WITH FULL ACCESS TO THE ACCOUNT.** You can save it somewhere, or just put it in your settings file like in the step below. You can get the code at any point again from that website, so it's not too big of a deal if the tab gets closed or whatever. 

## Filling out the settings file
You can open that settings.json file in your favorite text editor and start replacing the data in there. The most important thing to note is to not forget to replace any of the quotes or commas that you remove, because it needs to comply with the proper JSON format. 
Important things to change are:
- `"oauth":"<Your code goes here, starting with oauth: and the 30 characters afterward>"`
- `"botName":"<your bot's username. The same one you generated your oauth token for.>"`
- `"streamName":"<the name of the stream to join>"`
- `"trustedUsers": ["<admin account>", "<optional other admin>"]` You can add as many people in here as you want, just make sure that they're quoted and there's commas separating them. Preferably the streamer's name is in this I would assume. 
- `"ignoredUsers": ["<bot name>", "<other bots name>"]` It's generally preferred to keep the bot name as ignored, or else it will learn off of it's own messages. You probably want to only feed it "good" data and not be generating random text off of already random text. I also just prefer it to not learn off of what the other bots say, because it's not really what a normal twitch chat user says. 

## Running
On windows, just double click the application. On Linux you might have to set the permissions to let it to execute. 