Create an arena using **/hotpotate create <name>**

Now you can edit everything using **/hotpotato set <arena> <option> <value>**. Possible options are listed here:
* option - explanation (example)
* minPlayer - the minimum players to start an arena
* maxPlayer - the maximum players a arena can have
* countdown - the countdown at the start of an arena in seconds (10)
* potatoTime - the maximum time a player is alive while being the potato in seconds(30.0)
* reducePerTag - the potatotime while be reduced by this value for every tag in seconds (1.0)
* saveTime - the time players cant hit back in seconds(3.0)
* maxTags - the maximum tags the potatotime will be reduced by reducePerTag value (25)
* barColor - color of the bossbar
* barStyle - style of the bossbar
* region - the worldguard region the players are in (wip)
* world - the world for the worldguard region (wip)
* active - sets the arena active (true/false)
* lobbyPoint - the location where players will be teleported after the game (here)
* gamePoint - the location where players will be teleported on game start (here)
* sign - creates a joinsign. you need to look on a sign (add/remove)

Notes:
* the arena is autosaving after each change
* all default values can be set in the config. they will only apply for new arenas
* when you want no saveTime, set it to 0
* the patotoTime must be greater than maxTags * reducePerTag
* values like barColor, barStyle, worlds are tabcompletable
* the value for the location must be here (for now atleast)

