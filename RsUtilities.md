`RsUtilities()` is a collection of methods offering mostly comfort functionalities and little functions that wouldn't be appropriate otherplaces
> A `RsUtilities()` object must be set up  in ``game.start()``
    game.start = function()
    {
        ...
        this.toolKit = new RsUtilities();
        ...
    }
***
## ``RsUtilities.exclusiveID()``
Returns a new string every time it is called
### Example
    //set 3 variables to different strings
    var a = game.toolKit.exclusiveID();
    var b = game.toolKit.exclusiveID();
    var c = game.toolKit.exclusiveID();
***
## ``RsUtilities.px()``
Converts dimensions in px-strings (from css) into int
### Example
    var distance = game.toolKit.px("200px");
    //distance => 200
    
***
## ``RsUtilities.y()``
Converts a Y-coordinate [distance from bottom] into the css-conform format [distance from top]
### Example
    
    game.player.posY = game.toolkit.y(200) + "px";
    game.player.update();
    
***
## ``RsUtilities.getById()``
Searches for a ```gameObject`` by its id.
### Example
    
    game.toolkit.getById("player").posY = game.toolkit.y(200);
    game.toolkit.getById("player").update;
    
***