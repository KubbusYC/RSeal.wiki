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
### Usage
    //set 3 variables to different strings
    var a = game.toolKit.exclusiveID();
    var b = game.toolKit.exclusiveID();
    var c = game.toolKit.exclusiveID();
***