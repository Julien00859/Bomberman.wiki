# Exchange protocol

* All messages **MUST** be encoded to JSON object
* All messages **MUST** contain a key `cmd` with a value identifing the message structure
* All messages **MUST** be sent after the websocket connection has been established
* All messages keys **MUST** be in lower-case

## `join_queue`

The `join_queue` command is used by the client to join a specific game queue.

* The `join_queue` command has the following structure:
	* `queue`: (_string_) the queue the user wants join

* The `queue` value must be one of the keys from the `GAMES` dictionnary in `/settings/server_settings.py`. (See [wiki](Server-settings#game-manager))

Exemple:

	{
		"cmd": "join_queue",
		"queue": "bomberman"
	}

## `event`

The `event` command is used by the client to fire an event into a game.

* The `event` command has the following structure:
	* `event`: (_strint_) the function this event will call
	* `kwargs`: (_object_) the mapping of named arguments used along the function call
* The `event` must be one of the events given by `game.get_events()`, please refer to your game wiki to get those values ([Bomberman#event](https://github.com/Julien00859/Bomberman/wiki/Bomberman#event))
* The `kwargs` value may be an empty object

Exemple:

	{
		"cmd": "event",
		"event": "move",
		"kwargs": {"direction": "N"}
	}

## `startup_status`

The `startup_status` is used by the server to give information related to a game startup

* The `startup_status` command has the following structure:
	* `startup_status`: (_object_) the mapping containing all informations related to a game startup
* As the each game may give a different `startup_status` mapping there is no extra rules about it, please refer to your game wiki to get additionnal details ([Bomberman#startup_status](https://github.com/Julien00859/Bomberman/wiki/Bomberman#startup_status))

## `status`

The `status` command is used by the server to give information related to a game tick

* The `status` command has the following structure:
	* `status`: (_object_) the mapping containing all informations related to a game tick
* As the each game may give differents `status` mapping there is no extra rules about it, please refer to your game wiki to get additionnal details ([Bomberman#status](https://github.com/Julien00859/Bomberman/wiki/Bomberman#status))
