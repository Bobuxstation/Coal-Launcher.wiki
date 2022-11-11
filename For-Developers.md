# Welcome to the Coal-Launcher wiki!

This page will be giving documentation on how to make your own game provider.

## Creating a custom game provider
Game providers provide games to show on the market page, the game provider can be changed on the options page. Game providers are basically JSON files which can be put on any hosting provider or can be a local file.
```
{
    "items":[{
            "name":"Sample Game",
            "Version": 1,
            "developer": "Your game studio",
            "feed":"URL to game feed HTML file (Optional, set to false if not using game feed)",
            "info":"A sample game for coal launcher",
            "banner":"URL to banner image (Must be raw link)",
            "download":"URL to download the game (Currently only supports single file HTML files)"
        }]
}
```
Above is the template for creating a JSON game provider. Make sure to change some options and your custom game provider is ready! You can package custom coal launcher clients with custom JSON provider, but it may need some source code to be modified.
