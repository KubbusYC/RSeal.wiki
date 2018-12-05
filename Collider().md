Position based interaction of gameObjects can be facilitated by attaching a `Collider` to a `gameObject`
Colliders need the following properties to be completely set up:
* `top` _int (in px)_
* `bottom` _int (in px)_
* `left` _int (in px)_
* `right` _int (in px)_
* `plane` _top / bottom / broad (Top and bottom affect themselves but not eachother. Broad affects all planes.)_
***
## Create a new `Collider`
Colliders are attached to `gameObject.collider`.
### Usage
    //Create new gameObject
    game.objectName = new gameObject();
    //initialize the gameObject
    game.objetName.init(id, src, posY, posX, height, width);
    //Attach a collider to the gameObject
    game.objectName.collider = new Collider(top, bottom, left, right, plane);
### Example
    game.player = new gameObject();           
    game.player.init("player", "https://www.anyrandom.com/picture.png", 100, 100, 100, 100);
    game.player.collider = new Collider(10, 10, 10, 10, "top");
***