This article will guide you through setting everything up
## Some info about how it works first
It _should_ be able to live inside a div (note: the width is recommended to be 100vw for optimal experience and the height should not be limited or at least make it scrollable and add `-webkit-overflow-scrolling: touch;` property to the div/wrapper)
## Basic setup
### Cards
All cards have to be wrapped in one big container:

```
<div class="cards-wrapper-all"></div>
```

Then every card needs a container: 

```
<div class="card-wrapper"></div>
```

Then we finally get into the cards: 

```
<div class="card" card="alien"></div>
```

Note that there is the attribute ```card```, you should make a JSON file in cards/ with the same name as the attribute.
So for ```card="alien"``` you would make a file called ```alien.json``` in ```cards/```

Example of the JSON: 

```
{
    "title": "Bringing Coders Together",
    "description": [
        {
            "markdown": "**The best thing** about playing games in iMessages? Bantering between turns. Wheter it's bowling or battleships, here's how to add some friendly competition to your chat threads.",
            "class": "DepictionMarkdownView"
        }
    ],
    "background": "url(resources/backgrounds/cards/unsplash.jpg)",
    "subtitle": "APP CULTURE",
    "containsApps": [
        "yt"
    ],
    "bottomText": "Tap to meet the two teens behind Patrik's vibrant coding community.",
    "minHeight": 400,
    "tint": "rgba(79,124,44, 0.8)",
    "textTint": "white",
    "tint2": "rgba(31, 0, 0, 0.5)",
    "textTint2": "rgb(79, 124, 44)",
    "screenshots": [
        "img/electra-back.png", "img/electra-back.png", "img/electra-back.png", "img/electra-back.png"
    ]
}
```
_Small note: the tints don't do anything **yet**, I have to implement it_

This will get you this result (note that this screenshot was taken next to other cards):

![](https://i.imgur.com/IdHPFikl.png)

Now we should start adding some content to it! First, we have to wrap everything except bottom bar to be in a wrapper called `content` 

```
<div class="content card-trigger">
   <h1 class="grey-text-lighter lower title" card="alien"></h1>
</div>
```
You can now start adding content to it, in this example I added an h1 that will be on the lower part of the card.
Also note that if you want your card to be openable, you have to add the ```card-trigger``` class to the content (already done in this example). Now the card opens when you click on the content (it is binded in cards-open.js).
But as you might see, you can't close it. So we will add a close button:

```
<div class="close hidden"><i class="fas fa-times"></i></div>
```
_Tip: put it above the content in the HTML, but it shouldn't matter much_

Now it looks kinda weird because the bottom-bar is missing, so let's add it: 

```
<div class="bottom-bar" app="alien">
   <div class="app-icon-wrapper app-icon-bottom-bar app-trigger"></div>
   <div class="app-details">
      <h5 class="app-name app-trigger"></h5>
      <p class="subtitle app-trigger"></p>
   </div>
   <div class="btn-download btn-download-card"></div>
</div>
```
Now you can see some interesting things, for example a new attribute called ```app```. Same as with cards, you have to create a JSON file in ```depictions/```, it works the exact same way.

Example of the JSON:

```
{
    "appName": "Alien: Blackout",
    "description": [
        {
            "markdown": "A game, that might not even be good, but is paid and costs $4.99",
            "class": "DepictionMarkdownView"
        }
    ],
    "icon": "img/246x0w.jpg",
    "subtitle": "Space Survival Horror",
    "price": "$4.99",
    "location": "img/246x0w.jpg",
    "tint": "rgba(79,124,44, 0.8)",
    "textTint": "white",
    "tint2": "rgba(31, 0, 0, 0.5)",
    "textTint2": "rgb(79, 124, 44)",
    "rating": 4,
    "numberOfRatings": 1,
    "screenshots": [
        "https://cdn57.androidauthority.net/wp-content/uploads/2019/01/alien-blackout-5.jpg", "https://sm.ign.com/ign_cz/screenshot/default/2018-11-1-mendel-announcement-screenshots-1242x2208-final-po_tkks.jpg", "https://www.playoholic.com/wp-content/uploads/2019/01/Alien-Blackout.jpg"
    ],
    "hasHeaderPhoto": true,
    "headerPhoto": "screenshots/alien/headerPhoto.jpg"
}
```
As you can see, there is now a bottom bar with an app, subtitle, icon and buy button.
When you click on the buy button, nothing will happen, because we don't have pay-now setup yet. We will get to it later. Let's continue. When you open the card you might see that something is missing, and you would be right. We are missing the description, so let's add it:

```
<div class="description-page" app="alien">
   <div class="container">
      <p class="description card-description" app="alien"></p>
   </div>
</div>
```

_Note: The depiction will get inserted into the .description by calling appendDepiction()_
