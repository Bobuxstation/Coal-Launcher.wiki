# Welcome to the Coal-Launcher wiki!

This page will be giving documentation on how to make your own game provider.

## Creating a custom game provider
Game providers provide games to show on the market page, the game provider can be changed on the options page. Game providers are basically JSON files which can be put on any hosting provider or can be a local file.
```
{
    "items":[{
            "name":"Sample Game", //the name of your game

            "Version": 1, //the version of your game card, will be added in a future update

            "developer": "Your game studio", //the name of the game publisher

            "feed":"false", //a feed or wiki for your game, set to false if not needed

            "info":"A sample game for coal launcher", //description of your game

            "banner":"url/to/game/banner.png", //url to game banner

            "download":"url/to/game.html" //url to the html file of the game, only supports single html files at the moment

        }]
}
```
Above is the template for creating a JSON game provider. Make sure to change some options and your custom game provider is ready! You can package custom coal launcher clients with custom JSON provider, but it may need some source code to be modified.

## The game feed
The game feed allows you to put guide, information or even a wiki to your game page. Note that the game feed uses an iframe and may not be supported or even allowed on some website hosting services. 