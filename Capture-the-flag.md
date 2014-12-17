Ever wanted to play pvp in Cube World another way than just simple pvp? Ever wanted to have a little more strategy?
In this case, you're right here!

![Red flag](https://dl.dropboxusercontent.com/u/79973663/cuwo%20Scripts/capture_the_flag/Red%20Flag.png "The red flag")

## Video
<a href="http://www.youtube.com/watch?feature=player_embedded&v=O0ov16gTxbc" target="_blank"><img src="http://img.youtube.com/vi/O0ov16gTxbc/0.jpg" 
alt="Watch our video now" width="480" height="360" border="10" /></a>

## Installation
1. Download and install [cuwo](http://cuwo.org/#about) (Windows binaries will work fine)
2. Download and install [CuBolt](https://github.com/UserXXX/CuBolt)
3. Download [the stable CTF version](https://dl.dropboxusercontent.com/u/79973663/cuwo%20Scripts/capture_the_flag/capture_the_flag.zip) and (optionally) the advanced pvp script (recommended)
4. Extract the file and copy the "capture_the_flag" folder and the "advanced_pvp.py" file to cuwo's scripts directory
5. Add "capture_the_flag" and "advanced_pvp" to scripts in cuwo's base.py file, make sure to add it after "cubolt"
6. Run cuwo and set up a map (see next paragraph)

## Setting up a map
1. Join the cuwo server
2. Find a cool location for your map
3. Log in as administrator using "/login <password>" (by default the password is "PASSWORDREPLACEME", you can edit it in cuwo's base.py)
4. Use "/setflagpoler" (red flagpole) and "/setflagpoleb" (blue flagpole) to set the flagpole's position to your current position. These commands can be executed at any time if no game is running, but it may take a few seconds, until the "old" flag pole disappears.

## Starting a match
To start a match use the "/startgame" command (it can be executed by any user), it's optional parameters are:<br>
/startgame {pick mode} {number of flags to capture}<br>
Pick mode:
- Either "autobalance" (default) or "choose"
- autobalance will automatically create two balanced teams based on the level each player has
- choose allows each player to choose his team or spectate for this match using "/join [red|blue|spectator]"

## Game mechanics
A match will automatically start if all players are near their teams flagpole. Enemy flags will be picked up by walking over them, own flags that are not carried by an enemy get resetted the same way. On death, a carried flag is dropped.
By default there is a speed cap for players, causing the flag to drop if the player who is carrying it uses skills such as teleport or moves too fast (this can be disabled by using the "/speedcap off" command (in the stable version only, if you are running from Git-source see the "Config file" paragraph)).
All members of the winning team receive a randomly generated award which is specific to the player's class and level.

## Cancelling a match
To cancel a running match you can use the "/abortgame" command. It is admin only.

## Config file (only if you are running from Git-source)
The config file manages most settings for the game. It loads at start and can be reloaded on the fly by using "/reloadconfig" (admin only) if no match is currently running. The file will be created when the server starts the first time after the script has been installed.
### Entries
- looting_enabled (True/False): Whether loot for the winning team is enabled.
- xp_on_kill (True/False): Whether a player gains XP for killing an enemy player.
- xp_on_win (True/False): Whether XP is gained for winning a match.
- speed_cap (True/False): Whether the speed cap is enabled.
- hostile_between_matches (True/False): Whether players are in hostile mode between matches.
- hostility_between_matches (0/1/2): The way players are displayed between matches (only used if hostile_between_matches is set to True).
    - 0: Players are displayed normal (as friendly players) and also appear on the map
    - 1: Players are displayed as hostile entities
    - 2: Players are displayed as friendly entities