Welcome to the SatanicBot wiki!

# Configuration
Configuration for SatanicBot/LittleHelper is done through a YAML file in the project root. This file must be named `config.yml`. Please see `exampleconfig.yml` for an example.

## irc
The irc hash contains information regarding the bot's connection, and what-not. It has the following values:
* server `String`: The IRC server to connect to.
* port `Int`: The IRC port to connect with.
* channels `Array<String>`: The channels to connect to.
* dev_channels `Array<String>`: The channels to connect to when the `-d` option is used.
* username `String`: The IRC username to log in as.
* password `String`: The password to that IRC username.
* nicknames `Array<String>`: The nicknames to use in order of priority.
* default_auth_pass `String`: The default password to use for the in-bot authentication.

## wiki
The wiki hash contains information regarding the bot's wiki commands. It has the following values:
* url `String`: The URL to the wiki.
* username `String`: The wiki username.
* password `String`: The wiki password.

## twitter
The twitter hash contains information regarding the bot's Twitter commands. It has the following values:
* consumer_key `String`: The consumer key for the Twitter application.
* consumer_secret `String`: The consumer secret for the Twitter application.
* access_token `String`: The access token for the Twitter application.
* access_secret `String`: The access secret string for the Twitter application.

## wunderground
The wunderground hash contains information regarding the bot's weather commands. It has the following values:
* api_key `String`: The Weather Underground API key.

## github
The github array contains information regarding the bot's GitHub commands. Each array contains a hash of the following values:
* channel `String`: The channel to allow for the issue number linking feature.
* repo `String`: The full repository name `username/repository`.

## pastee
The Pastee hash contains information regarding the $categorymembers command, and possibly others which utilize Pastee. It has the following pairs:
* api_key `String`: The Pastee API key.