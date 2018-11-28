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
    game.objectName = new gameObject();
    game.objetName.init(id, image source, position Y, position X, height, width);
### Example
    game.player = new gameObject();           
    game.player.init("player", "https://www.anyrandom.com/picture.png", 100, 100, 100, 100);
    // game.player.posX => 100
***
## Move an existing `gameObject` by amount
Initialized gameObjects can be moved around the screen with `gameObject.move()`.
### Usage
    game.objectName= new gameObject();
    game.objectName.init(id, image source, position Y, position X, height, width);
    game.objectName.move(delta Y, deltaX);
### Example
    game.player.move(5,5);
## Move an existing `gameObject` to coordinates
Initialized gameObjects can be moved to a position using `gameObject.set()`
### Usage
    game.objectName= new gameObject();
    game.objectName.init(id, image source, position Y, position X, height, width);
    game.objectName.set(position Y, position X);
### Example
    game.player.set(500,50);
***
## Change any property of a`gameObject`
Changes made to the properties of a `gameObject` need to be updated to the screen using `gameObject.update()`