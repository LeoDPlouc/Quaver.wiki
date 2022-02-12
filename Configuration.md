Here is a complete list of environment variables you can use to configure Quaver.

Those environment variable can be passed to quaver via the ```-e``` argument using docker-cli, via the ```environment:``` section using docker-compose, by running ```export ENV=value``` in the shell before running Quaver or by putting ```Env=value``` in the beginning of a shell command.

|Environment Variable|Description|Default|
|--------------------|-----------|-------|
|QUAVER_DB_IP|Ip or hostname of the machine hosting the database|```mongo```|
|QUAVER_DB_PORT|The Port used by the database|```27017```|
|QUAVER_DB_USER|Username used by quaver to connect to the database||
|QUAVER_DB_PASSWORD|The password of the user used by quaver to connect to the database||
|QUAVER_SESSION_SECRET|The secret used by quaver to sign user's session ID Cookie||
|QUAVER_PORT|The port used by Quaver|```8080```|
|QUAVER_MUSIC_PATH|The path of the music library. This path must be accessible by Quaver|```/music```|
|QUAVER_IMAGES_PATH|The path where the cover are stored. This path must be accessible by Quaver|```/images```|
|QUAVER_FPCALC_PATH|The path to libchromaprint. Required if not in PATH||
|QUAVER_HEADLESS|True or False. Starts Quaver in headless mode. The frontend won't be accessible|```false```|