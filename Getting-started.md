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
    "title": "<b>GAME <br> OF THE <br> DAY</b>",
    "description": [
        {
            "markdown": "A game, that might not even be good, but is paid and costs $4.99",
            "class": "DepictionMarkdownView"
        }
    ],
    "background": "img/Vetřelci-cover.jpg",
    "subtitle": null,
    "minHeight": 400,
    "containsApps": [],
    "location": "img/246x0w.jpg",
    "tint": "rgba(79,124,44, 0.8)",
    "textTint": "white",
    "tint2": "rgba(31, 0, 0, 0.5)",
    "textTint2": "rgb(79, 124, 44)"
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
Also note that if you want your card to be openable, you have to add the ```card-trigger``` class to the content (already done in this example)