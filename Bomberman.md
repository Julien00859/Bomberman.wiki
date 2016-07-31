# Specific Exchanged Messages

## `startup_status`

The `startup_status` is used by the server to give information related to a game startup, it gives the position and the direction of all players and the map in a text format

* The `startup_status` has the following structure:
  * `startup_status`: (_object_)
    * `map`: (_array[2d:string]_) array 2 dimension of character for each ceil
    * `players`: (_object_) the mapping that contains all the players's info
      * `<player_id>`: (_object_) a mapping that contains this player's position and direction
        * `position`: (_array[number]_) the player position `[x, y]`
        * `direction`: (_string_) the player direction.
* Each ceil in the map is accessible by `map[x][y]` with an origin top right (instead of bottom right) that mean y=0 is the topest line o the map and y=n (where n is the total number of lines) is the lowest line.
* Each ceil is a character, please refer to your game configuration to get the availables values. By default they are:
  * "#": Unbreakable wall
  * "&": Breakable wall
  * " ": Void (nothing)
  * "*": Bomb
  * "+": Mine
  * "B": Powerup, get a new bomb
  * "M": Powerup, replace bombs with mines
  * "P": Powerup, get additionnal bomb power
  * "S": Powerup, increase movement speed
  * "H": Powerup, get a hammer that punch bombs
* Each direction is a string, please refer to your game configuration to get the availables values. By default they are:
  * "N": North
  * "E": East
  * "S": South
  * "W": West

Exemple:

    {
      "cmd": "startup_status",
      "map": [
        ["#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#"],
        ["#", " ", " ", "&", "&", "&", "&", "&", "&", "&", "&", "&", " ", " ", "#"],
        ["#", " ", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", " ", "#"],
        ["#", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "#"],
        ["#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#"],
        ["#", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "#"],
        ["#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#"],
        ["#", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "#"],
        ["#", "&", "#", "&", "#", "&", "#", " ", "#", "&", "#", "&", "#", "&", "#"],
        ["#", "&", "&", "&", "&", "&", " ", " ", " ", "&", "&", "&", "&", "&", "#"],
        ["#", "&", "#", "&", "#", "&", "#", " ", "#", "&", "#", "&", "#", "&", "#"],
        ["#", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "#"],
        ["#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#"],
        ["#", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "#"],
        ["#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#"],
        ["#", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "&", "#"],
        ["#", " ", "#", "&", "#", "&", "#", "&", "#", "&", "#", "&", "#", " ", "#"],
        ["#", " ", " ", "&", "&", "&", "&", "&", "&", "&", "&", "&", " ", " ", "#"],
        ["#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#"]
      ],
      "players": {
        "1": {
          "position": [1.5, 1.5],
          "direction": "S"
        },
        "2": {
          "position": [17.5, 1.5],
          "direction": "S"
        }
      }
    }

## `status`

The `status` command is used by the server to give information related to a game tick. It contains only values that have been updated since the last tick and may be not sent if nothing happened.

* The `status` commande have the following structure:
  * `status`: (_object_) the mapping containing all informations
    * `didsmthhappen`: (_boolean_) weither some thing happened since last tick.
    * `tickno`: (_number_) the tick number
    * `entities`: (_object_) a mapping containing all information about the entities
      * `<entity unique id>`: (_object_)
        * `name`: (_string_) the entity's name
        * `isalive`: (_boolean_) weither the entity is alive or not
        * `position`: (_array[number]_) the position `[x, y]`
        * `ismoving`: (_boolean_) weither the entity is moving or not
    * `explosions`: (_object_) a mapping containing all the explosions
      * `<entity_unique_id>`: (_object_)
        * `name`: (_string_) the entity's name
        * `position`: (_array[number]_) the explosion position
        * `radius`: (_number_) the explosions deflagratation radius
    * `map`: (_object_) a mapping of ceil
      * `"[<x>, <y>]"`: (_string_) the new ceil overridding the previous one
    * `winner`: (_string_ or _null_) the player id who won the game
* A message with `didsmthhappen` on `false` should never be sent to the client
* An `entity unique id` can be weither the value given by python's `id()` function or the player id given by the web server, please check the `entity.name` to ensure weither it's a player or another entity
* The `entity.name` is the name of the class of the entity instance, it can be one of the following values:
  * `<Player>`
  * `<Bomb>`
  * `<Mine>`
* The `explosion.radius` is the radius of the deflagration, a value of 2 means both `[x, y]`, `[x+1, y]`, `[x+2, y]`, `[x-1, y]`, `[x-2, y]`, `[x, y+1]`, `[x, y+2]`, `[x, y-1]`, `[x, y-2]` (where x and y are given by `explosion.position`) will be part of the explosion
* The `map` keys are in fact arrays but javascript (and so JSON) doesn't allow array to be objects keys. So the key is an array encoded into JSON (and so a string) and must be decoded to get the new ceil position
* The `winner` key should only be used when the game is over, its value can weither be the id of the winner player or null if nobody won

Exemple:

    {
      "cmd": "status",
      "status": {
        "didsmthhappen": true,
        "entities": {
          "1": {
            "name": "<Player>",
            "isalive": true,
            "position": [18.12, 2.96],
            "ismoving": true
          }
          "2": {
            "name": "<Player>",
            "isalive": false,
            "position": [5.55, 9.4],
            "ismoving": false
          },
          "69709216": {
            "name": "<Bomb>",
            "isalive": true,
            "position": [18.5, 2.5],
            "ismoving": false
          }
        },
        "explosion": {
          "69839728": {
            "name": "<Mine>",
            "position": [7.5, 9.5],
            "radius": 3
          }
        },
        "winner": "1"
      }
    }

## `event`

Please refer to the [event commmand](https://github.com/Julien00859/Bomberman/wiki/Exchange-protocol#event).

The values given by the server side `get_events()` function are:
* `die`: kill the player
* `move`: start moving toward the given direction
  * `direction`: the direction
* `stop`: stop moving
* `plant`: pose a bomb or a mine
* `fuse`: exploses a mine (First mine planted, first mine exploded)

# Game configuration

A template with default values is available [here](https://github.com/Julien00859/Bomberman/blob/master/settings/game_settings.py)

### Game

* `GAME_TICKS_PER_SECOND`: (_int_) Number of time the `main()` function is called by second. Default: 20
* `GAME_OFFSET_PER_POSITION`: (_int_) Number of sub-ceil per ceil, only used to render the player on the map.

### Players

* `PLAYER_BOMB`: (_int_) Number of bomb(s) players start with.
* `PLAYER_POWER`: (_int_) Radius of players bomb at game start.
* `PLAYER_SPEED`: (_int_) Speed of players at game start.
* `PLAYER_START_WITH_MINE`: (_bool_) Weither players start with mines or not
* `PLAYER_START_WITH_HAMMER`: (_bool_) Weither players start with the hammer or not

### Bombs

* `BOMB_FUSE_TIME`: (_int_) Bombs countdown for self-explosion, value given in game tick
* `BOMB_SPEED`: (_int_) If a bomb is punched, its movement speed

### Map

* `MAP_VOID`: (_string_) Character used to define nothing, the void
* `MAP_WALL`: (_string_) Character used to define an unbreakable wall
* `MAP_BOMB`: (_string_) Characted used to define a bomb
* `MAP_MINE`: (_string_) Characted used to define a mine
* `MAP_BRICK`: (_string_) Characted used to define a breakable wall
* `MAP_POWERUP_BOMB`: (_string_) Characted used to define the powerup to get an additionnal bomb
* `MAP_POWERUP_MINE`: (_string_) Characted used to define the powerup to plant mines instead of bombs
* `MAP_POWERUP_POWER`: (_string_) Characted used to define the powerup to increase the bomb radius
* `MAP_POWERUP_SPEED`: (_string_) Characted used to define the powerup to increase the movement speed
* `MAP_POWERUP_HAMMER`: (_string_) Characted used to define the powerup to get the hammer

### Map ratio
* `MAP_BRICK_TO_VOID_RATIO`: (_float_) The chance (0=never, 1=always) to change a `MAP_BRICK` into a `MAP_VOID` during the map initialization
* `MAP_BRICK_TO_POWERUP_RATIO`: (_float_) The chance (0=never, 1=always) to change a `MAP_BRICK` into a powerup when the brick is blown up by a bomb/mine

### Powerups

* `POWERUPS`: (_list_) The list of available powerups along they drop chance (the higher the drop chance is, the higher the chance to have this powerup is)

### Directions

* `VECTORS`: (_dict_) The direction along the vector internaly used. Please do not modify this option. The keys are "N" for North, "E" for "East", "S" for South, "W" for "West"