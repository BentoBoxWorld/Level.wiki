# Level Add-on Request Handlers

BentoBox request handlers are a nice feature that allows getting access to internal add-on data without necessary inject and overwrite add-on.
The Level add-on has got 2 useful request handlers that provide information about player level and top 10 players.

### Usage

The Level addon Request Handler works the same as all BentoBox Request Handlers. 
You can see it in this PullRequest: https://github.com/BentoBoxWorld/BentoBox/pull/400

### Player island level request handler

Magic string: `island-level`
Input data Map:
* `world-name`: `String` - object that represents world name. 
* `player`: `UUID` - object that represents player's UUID. 

If the input is not valid or player does not have island in given world, handler will return `0L`.
Otherwise it will return player island level value. (may be 0L). Handler returns `long` type element. 

### Top 10 player request handler

Magic string: `top-ten-level`
Input data Map:
* `world-name`: `String` - object that represents world name. 

If the provided map is empty, world-name is not given or a world with a given name does not exist or is not a GameMode world, then the current request handler will return an empty Map object.

This handler will return a Map that contains player UUID to their level. (`Map<UUID, Long>`)