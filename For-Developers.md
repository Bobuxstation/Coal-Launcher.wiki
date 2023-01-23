# Welcome to the Coal-Launcher wiki!

This page will be giving documentation for developers on how to modify the coal launcher client.

## Creating a custom game provider
Game providers provide games to show on the market page. They are basically just JSON files which can be put on any hosting provider or can be a local file.
```
{
    "items":[{
            "name": "", //the name of your game

            "Version": 1, //the version of your game card, will be added in a future update

            "developer": "", //the name of the game publisher

            "feed": "false", //a feed or wiki for your game, set to false if not needed

            "info": "", //description of your game

            "banner": "", //url to game banner

            "download": "", //url to the html file of the game, only supports single html files at the moment

            "type": "html5" //starting version 1.1.4, coal launcher will require the game type
        }]
}
```
Above is the template for creating a JSON game provider. Make sure to change some options and your custom game provider is ready! You can package custom coal launcher clients with custom JSON provider, but it may need some source code to be modified.

## The game feed
The game feed allows you to put guide, information or even a wiki to your game page. Note that the game feed uses an iframe and may not be supported or even allowed on some website hosting services. 

## The game types
Starting version 1.1.4, coal launcher will support launching executable and flash games. Here are all the supported game types:
- html5
- flash
- executable