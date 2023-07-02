# Creating a custom game repository
Game repositories provide games to show on the market page. They are basically just JSON files which can be put on any hosting provider or can be a local file. Below is a template for creating a JSON game repository. Make sure to change some options and your custom game repository is ready! You can package custom coal launcher clients with custom JSON repositories, but it may need some source code to be modified.
```jsonc
{
    "items":[{
            "name": "", //the name of your game
            "Version": 1, //the version of your game, will be used in a future update
            "developer": "", //the name of the game publisher
            "feed": "false", //a feed or wiki for your game, set to false if not used
            "info": "", //description of your game
            "banner": "", //url to game banner
            "download": "", //url to the html file of the game, only supports single html files at the moment
            "type": "html5" //starting version 1.1.4, coal launcher will require the game type
        }]
}
```

## The game feed
The game feed allows you to put guide, information or even a wiki to your game page. Note that the game feed uses an iframe and may not be supported or even allowed on some website hosting services. 

## The game types
Starting version 1.1.4, coal launcher will support launching executable and flash games. Here are all the supported game types:
- html5
- flash
- executable
- link

# Extensions and themes in your repository
Extensions allows the launcher to have more features and themes allow the launcher to be customized. to add an extension or a theme to your game repository you can add the following:
## For Extensions:
```jsonc
        {
            "name":"HorangHill", // The name of the extension
            "developer": "Horang Studios", // The developer
            "info":"Easily play HorangHill on coal launcher!", // Description
            "banner":"https://horanghill.web.app/css/horanghillstartingplace.png", // Banner Art
            "link":"https://horanghill.web.app", // The website the extension will show when it is opened
            "icon":"fa-solid fa-square-h", // Fontawesome icon for the extensions tab icon
            "type" : "extension" // The type
        },
```
## For themes:
```jsonc
        {
            "name":"Ocean Breeze", // Theme name
            "developer": "ABSTUDIO", // Developer
            "info":"This theme uses cool, blue-green tones to create a calming, oceanic feel.", // Description
            "banner":"assets/abpattern.png", // Banner Art
            "link":"https://bobuxstation.github.io/Coal-Web/themes/Ocean Breeze.css", // Link To CSS
            "type" : "theme" // The type
        },
```

# Creating your own theme
Themes allow the launcher to have their own unique looks. To make a theme for the launcher, you can follow this CSS template:
```css
/* The theme template for Coal-Launcher */

:root {
    /* Basic UI */
    --mainBackground: #1d1d1d;
    --mainTextColor: #ffffff;
    --navigationBackground: #2d2d2dee;
    --gameCardBackground: #1d1d1ddd;
    --defaultUIBorder: #4d4d4d;
    --gameCardTextShadow: #00000000;
    --mainBackgroundImage: url('../assets/abpattern.png');
    --mainFontFamily: Inter;

    /* Other UI Elements */
    --coalUIButton: #4d4d4d90;
    --coalUIButtonBorder: #5d5d5d90;

    --coalUIButtonHover: #5d5d5d90;

    --coalUIButtonActive: #3d3d3d;
    --coalUIButtonBorderActive: #5d5d5d;

    --sidebarNavigationButtonHover: #4d4d4d;
}
```
An easy way to make a theme for the launcher is to use the built-in DevTools of the launcher and experiment!