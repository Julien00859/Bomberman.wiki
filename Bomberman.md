# Specific Exchanged Messages

## `startup_status`

The `startup_status` is used by the server to give information related to a game startup, it gives the position and the direction of all players and the map in a text format

* The `startup_status` has the following structure:
  * `startup_status`: (_object_) the mapping that contains all the stuff
    * `map`: (_array[2d:string]_) the game map where each ceil is accessible by `map[x][y]` (with an origin top left instead of bottom left ! That means y value is 0 at the top and `n` at the bottom)
    * `players`: (_object_) the mapping that contains all the players's info
      * `<player_id>`: (_object_) a mapping that contains this player's location and direction
        * `position`: (_array[number]_) the player position `[x, y]` (again, origin is top left)
        * `direction`: (_string_) the player direction. Must be a value of the keys in `/settings/game_settings/VECTORS`. By default: "N" for North, "E" for East, "S" for South, "W" for West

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