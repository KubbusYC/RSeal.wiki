Any object displayed and controlled onscreen is a gameObject. 
GameObjects need the following properties to be completely set up:
* id _which needs to be exclusive to this game object_
* src _which is the source of the sprite_
* posX _int (in px)_ 
* posY _int (in px)_
* height _int (in px)_
* width _int (in px)_

Game objects are created without properties and then initialised witch gameObject.new().

GameObjects can be modified with gameObject.move() & gameObject.set()
