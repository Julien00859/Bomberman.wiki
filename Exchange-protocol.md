# Exchange protocol

* Messages are JSON object
* Messages contain a key `cmd` with a value identifing the message structure
* Messages are be sent after the websocket connection has been established
* Message keys are in lower-case

## `join_queue`

Used by the client to join a specific game queue.

* Structure:
	* `queue`: (_string_) the queue the user wants to join

* The `queue` value is one of the keys from the `GAMES` dictionnary in `/settings/server_settings.py`. (See [wiki](Server-settings#game-manager))

Exemple:

	{
		"cmd": "join_queue",
		"queue": "bomberman"
	}

## `event`

Used by the client to fire an event into a game.

* Structure:
	* `event`: (_strint_) the function to call
	* `kwargs`: (_object_) the mapping of named arguments used by function
* The `event` value is one of the events given by `game.get_events()`, please refer to your game wiki to get those values ([Bomberman#event](https://github.com/Julien00859/Bomberman/wiki/Bomberman#event))
* The `kwargs` value may be an empty object

Exemple:

	{
		"cmd": "event",
		"event": "move",
		"kwargs": {"direction": "N"}
	}

## `startup_status`

Used by the server to give information related to a game startup

* Structure:
	* `startup_status`: (_object_) the mapping containing all informations related to a game startup
* Please refer to your game wiki to get additionnal details ([Bomberman#startup_status](https://github.com/Julien00859/Bomberman/wiki/Bomberman#startup_status))

## `status`

Used by the server to give information related to a game tick

* Structure:
	* `status`: (_object_) the mapping containing all informations related to a game tick
* Please refer to your game wiki to get additionnal details ([Bomberman#status](https://github.com/Julien00859/Bomberman/wiki/Bomberman#status))
