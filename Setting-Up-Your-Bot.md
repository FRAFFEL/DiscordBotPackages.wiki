Once you have obtained your copy of MultiBot/SimpleBot through an authorised source fellow the below steps to create your bot and get it online, installing all the bits and bobs needed.


## Part 1 - Creating The Application

First off you will need to head into Discords [developer portal](https://discordapp.com/developers/applications/) and create an application

![](https://faxes.zone/imagebanks/axwce.png)

Click on Bot > Add Bot. Then copy the token, you will use this in the `botconfig.json` file. for now, go back to the General Information tab and copy the **Client ID**. Go to the below link and insert the client ID in the URL.

https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID_HERE&scope=bot&permissions=8

Replace the *CLIENT_ID_HERE* with your bots Client ID. This will invite the bot into the selected Discord.


## Part 2 - Node Installation

The following is for Windows users. Linux users should be able to figure this out.

Head over to the [Node.js website](https://nodejs.org/en/) and download the package. From there follow the installation prompts when running the exe. During this installation make sure the npm checkbox **is** marked!

This will install Node.js and NPM on to your machine.

## Part 3 - Bot Installation

Unpackage your bot into a folder where you wish to run the bot from. A folder on the desktop will work in most cases. Open the new folder with the bots contents and edit the `botconfig.json` file to your liking. For a list of what it all means see the [MultiBot Configuration Documentation](https://github.com/FRAFFEL/DiscordBotPackages/wiki/MultiBot-Configuration-Documentation). Make sure to place the token into the token location. we copied this in part 1 above. Once that is edited, save it.

Now inside the folder with the bots contents press `Shift` and right-click, you will see an option called *Open Powershell window here*. Click that and run the below command.

```
npm i
```
*If NPM does not work, make sure Node.js is installed globally (C: drive) and not in some folder in a different location.*

This will install everything the bot needs to run off the bat. Easy right?

Now you can start your bot! Use this command to start the bot.

```
node index.js
```
*You will always use this command to start the bot. Use `Ctrl + C` to stop the bot*.

If you have further issues ask in the FAXES Discord.