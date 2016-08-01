# Specific Exchanged Messages

## [`startup_status`](Exchange-protocol#startup_status)

Used by the server to give information related to a game start-up, it gives the position and the direction of all players and the map.

* Structure:
  * `startup_status`: (_object_)
    * `map`: (_array[2d:string]_) array 2 dimension of character for each [cell](#map)
    * `players`: (_object_) the mapping that contains all the players info
      * `<player_id>`: (_object_) a mapping that contains this player's position and direction
        * `position`: (_array_) the player position `[x, y]`
        * `direction`: (_string_) the [direction](Bomberman#directions) the player is looking at
* Each cell in the map is accessible by `map[x][y]` with an origin top right (instead of bottom right) that mean y=0 is the topest line of the map and y=n (where n is the total number of lines) is the lowest line.

Example:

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

## [`status`](Exchange-protocol#status]

The `status` command is used by the server to give information related to a game tick. It only contains the value that were updated since the last tick

* Structure:
  * `status`: (_object_) the mapping containing all informations
    * `didsmthhappen`: (_boolean_) whether something happened since last tick.
    * `tickno`: (_number_) the tick number
    * `entities`: (_object_) a mapping containing all information about the entities
      * `<entity unique id>`: (_object_)
        * `name`: (_string_) the entity's name
        * `isalive`: (_boolean_) whether the entity is alive or not
        * `position`: (_array_) the position `[x, y]`
        * `direction`: (_string_) the [direction](#directions) the entity is looking at
        * `ismoving`: (_boolean_) whether the entity is moving or not
    * `explosions`: (_object_) a mapping containing all the explosions
      * `<entity_unique_id>`: (_object_)
        * `name`: (_string_) the entity's name
        * `position`: (_array[number]_) the position of the explosion `[x, y]`
        * `radius`: (_number_) the radius of the explosions blast
    * `map`: (_object_) a mapping of cell
      * `"[<x>, <y>]"`: (_string_) the new cell overriding the previous one
    * `winner`: (_string_ or _null_) the player id who won the game
* A message with `didsmthhappen` on `false` is never sent to the client
* An `entity unique id` can be whether the value given by python's `id()` function or the player id given by the web server, please check the `entity.name` to ensure whether it's a player or another entity
* The `entity.name` is the name of the class of the entity instance, it can be one of the following values:
  * `<Player>`
  * `<Bomb>`
  * `<Mine>`
* The `explosion.radius` is the radius of the blast. The value `n` means that the range from `[x-n; y]` to `[x+n; y]` and `[x; y-n]` to `[x; y+n]` are part of the blast.
* The `map` key is an array encoded to JSON, to get the position, decode the key.
* The `winner` key is only used when the game is over, its value can whether be the id of the winner player or null if nobody won

Example:

    {
      "cmd": "status",
      "status": {
        "didsmthhappen": true,
        "entities": {
          "1": {
            "name": "<Player>",
            "isalive": true,
            "position": [18.12, 2.96],
            "direction": "E",
            "ismoving": true
          }
          "2": {
            "name": "<Player>",
            "isalive": false,
            "position": [5.55, 9.4],
            "direction": "N",
            "ismoving": false
          },
          "69709216": {
            "name": "<Bomb>",
            "isalive": true,
            "position": [18.5, 2.5],
            "direction": "S",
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

## [`event`](Exchange-protocol#event)

Refet to [Exchange-Protovol#event](Exchange-protocol#event) to get the command info.

The values given by the server side `get_events()` function are:
* `die`: kill the player
* `move`: start moving toward the given direction
  * `direction`: the [direction](#directions)
* `stop`: stop moving
* `plant`: pose a bomb or a mine
* `fuse`: explodes a mine (First mine planted, first mine exploded)

# Game configuration

A template with default values is available [here](https://github.com/Julien00859/Bomberman/blob/master/settings/game_settings.py)

### Game

* `GAME_TICKS_PER_SECOND`: (_int_) Frequency by second the `main()` function is called.
* `GAME_OFFSET_PER_POSITION`: (_int_) Number of sub-cell per cell, only used to render the player on the map

### Players

* `PLAYER_BOMB`: (_int_) Number of bomb(s) players start with
* `PLAYER_POWER`: (_int_) Radius of players bomb at game start
* `PLAYER_SPEED`: (_int_) Speed of players at game start
* `PLAYER_START_WITH_MINE`: (_bool_) Whether players start with mines or not
* `PLAYER_START_WITH_HAMMER`: (_bool_) Whether players start with the hammer or not

### Bombs

* `BOMB_FUSE_TIME`: (_int_) Bombs countdown for self-explosion, value given in game tick
* `BOMB_SPEED`: (_int_) Bomb speed when punched

### Map

* `MAP_VOID`: (_string_) The character that define nothing, the void
* `MAP_WALL`: (_string_) // define an unbreakable wall
* `MAP_BOMB`: (_string_) // define a bomb
* `MAP_MINE`: (_string_) // define a mine
* `MAP_BRICK`: (_string_) // define a breakable wall
* `MAP_POWERUP_BOMB`: (_string_) // define the powerup which get an additional bomb
* `MAP_POWERUP_MINE`: (_string_) // define the powerup needed to plant mines instead of bombs
* `MAP_POWERUP_POWER`: (_string_) // define the powerup which increase the bomb radius
* `MAP_POWERUP_SPEED`: (_string_) // define the powerup which increase the movement speed
* `MAP_POWERUP_HAMMER`: (_string_) // define the powerup needed to get the hammer

### Map ratio
* `MAP_BRICK_TO_VOID_RATIO`: (_float_) The chance (0=never, 1=always) to change a `MAP_BRICK` into a `MAP_VOID` during the map initialization
* `MAP_BRICK_TO_POWERUP_RATIO`: (_float_) The chance (0=never, 1=always) to change a `MAP_BRICK` into a powerup when the brick is blown up by a bomb/mine

### Powerups

* `POWERUPS`: (_list_) The list of available powerups along they drop chance (the higher the drop chance is, the higher the chance to have this powerup is)

### Directions

* `VECTORS`: (_dict_) The internally used vectors of the following direction:
  * `N`: North
  * `E`: East
  * `S`: South
  * `W`: West