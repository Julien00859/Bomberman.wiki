# Server Settings

A template with default values if available [here](https://github.com/Julien00859/Bomberman/blob/master/settings/server_settings.py)

### OS Specific settings
* `CHROOT_TO_PROJECT_DIR`: (_bool_) Whether the project should be chrooted or not (availability: posix)

### Web Server
* `HOST`: (_string_) The web server host address
* `PORT`: (_int_) The web server port number

### Security
* `TOKEN_LENGTH`: (_int_) The length of the unique token generated

### Game Manager
* `PLAYERS_PER_GAME`: (_int_) Number of players required to be in queue to start a new game
* `GAMES`: (_dict_) The games available
  * `<game_identifier>`: (_dict_)
    * `gamefunc`: (_class_) The class used by the game
    * `initfunc`: (_function_) The function to call to get a dict in order to init the game

### Log
* `LOG_FILE`: (_string_) The file name where logs will be stored
* `FILE_LEVEL`: (_string_) The log level for the file
* `CONSOLE_LEVEL`: (_string_) The log level for the console
* `KEEP_LOG`: (_string_) Whether the previous log file will be GZipped and renamed at each start or not