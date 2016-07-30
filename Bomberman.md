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