Any object displayed and controlled onscreen is a `gameObject`.
GameObjects need the following properties to be completely set up:
* `id` _which needs to be exclusive to this game object | cannot be changed later_
* `src` _which is the source of the sprite_
* `posX` _int (in px)_
* `posY` _int (in px)_
* `height` _int (in px)_
* `width` _int (in px)_
***
## Create a new `gameObject`
GameObjects are created without properties and then initialized with `gameObject.init()`.
### Usage
    //Create new gameObject
    game.objectName = new gameObject();
    //initialize the gameObject
    game.objetName.init(id, src, posY, posX, height, width);
### Example
    game.player = new gameObject();           
    game.player.init("player", "https://www.anyrandom.com/picture.png", 100, 100, 100, 100);
    // game.player.posX => 100
***
## Move an existing `gameObject` by amount
Initialized gameObjects can be moved around the screen with `gameObject.move()`.
### Usage
    //Create and initialize a gameObject
    game.objectName = new gameObject();
    game.objectName.init(id, src, posY, posX, height, width);
    //Move gameObject
    game.objectName.move(dY, dX);
### Example
    game.player.move(5,5);
## Move an existing `gameObject` to coordinates
Initialized gameObjects can be moved to a position using `gameObject.set()`
### Usage
    //Create and initialize a gameObject
    game.objectName = new gameObject();
    game.objectName.init(id, src, posY, posX, height, width);
    //Set new position of gameObject
    game.objectName.set(posY, posX);
### Example
    game.player.set(500,50);
***
## Change any property of a `gameObject`
Changes made to the properties of a `gameObject` need to be updated to the screen using `gameObject.update()`
> DO NOT ATTEMPT TO CHANGE THE ID OF ANY `gameObject` AFTER SETTING IT FOR THE FIRST TIME!

### Usage
    //Create and initialize a gameObject
    game.objectName = new gameObject();
    game.objectName.init(id, src, posY, posX, height, width);
    //change a property
    game.objectName.src = "https://www.somesite.com/picture.jpg";
    //Update the changes to the screen
    game.objectName.update();
### Example
    game.player.height = 150;
    game.player.update();
***
## Delete a `gameObject`
A game object can be deleted using `gameObject.kill()`
> `gameObject.kill()` MUST BE CALLED FROM A DIFFERENT `gameObject` THAN THE ONE BEING deleted!

_It is recomended to consider setting up an uninitialized `gameObject` to handle `.kill()`_

### Usage
    //Create two gameObjects ond initialize a sprite for one
    game.objectName = new gameObject();
    game.objectTwo = new gameObject();
    game.objectName.init(id, src, posY, posX, height, width);
    //kill a gameObject
    game.objectTwo.kill("[objectName]");
### Example
    game.shredder = new gameObject();
    game.shredder.kill("player")
***

Source Code: rseal.js
