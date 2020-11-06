All of the functional configuration for a bot profile is stored in a file called Config.ini. 
This file is divided into several sections for different types of settings:
* **Main**: general purpose settings
* **Client**: game client settings
* **Features**: general bot features
* **Moderation**: channel moderation features
* **UI**: user interface controls
* **UI-Position**: recorded position of the bot window
* **Logging**: chat logging settings
* **Queue**: outbound message queue / anti-flood settings
* **Scripting**: scripting system settings
* **Emulation**: advanced settings to control how the bot emulates the BNCS protocol
* **Debug**: debugging settings
* **FilePaths**: overrides the directory to search for bot files in

## Settings Explained
(WIP)
### Main
General purpose settings.

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| ConfigVersion | Long | 6 | Config format version. Only 5 and 6 are supported. Version 5 will be upgraded to 6 automatically. |
| DisableNews | Bool | False | If TRUE, disables the fetching and display of news and updates from StealthBot.net. |

### Client
Defines network client behavior.
| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| Username | String |  | Name of the Battle.net account to login with. Names longer than 15 characters can be truncated by the server. Only certain characters are allowed. |
| Password | String |  | Password for the account being logged into. Due to Blizzard's implementation this is not case-sensitive.<br>(this behavior can be overriden with Emulation\LowerCasePassword) |
| CdKey | String |  | The 13, 16, or 26 digit product key associated with your selected game's base product. |
| ExpKey | String |  | The 13, 16, or 26 digit product key associated with your selected game's expansion product. |
| Spawn | Bool | False | If TRUE, the bot will attempt to authenticate as a "spawn" client. (STAR, JSTR, and W2BN only) |
| Game | String | STAR | The 4-digit product code associated with the game to be emulated. Supported products:<br><ul><li>STAR: StarCraft</li><li>SEXP: StarCraft Broodwar</li><li>W2BN: WarCraft 2: Battle.net Edition</li><li>D2DV: Diablo 2</li><li>D2XP: Diablo 2: Lord of Destruction</li><li>WAR3: WarCraft 3: Reign of Chaos</li><li>W3XP: WarCraft 3: The Frozen Throne</li><li>DSHR: Diablo Shareware</li><li>DRTL: Diablo Retail</li><li>SSHR: StarCraft Shareware</li><li>JSTR: Japanese StarCraft</li></ul> |
| Server | String | useast.battle.net | The hostname or IP of the Battle.net server to connect to. |
| HomeChannel | String |  | Name of the channel to automatically join once the bot enters chat. |
| AutoConnect | Bool | False | Automatically connects the bot when it's opened. |
| UseRealm | Bool | False | Attempts to join a Diablo 2 realm (D2DV/D2XP only) |
| UseBNLS | Bool | True | Uses a special server to assist the bot in connecting. If this is disabled then you will need the hash files for the game you are attempting to connect with placed in their appropriate location in your bot folder. |
| BNLSServer | String |  | The hostname or IP of the BNLS server to connect to. |
| UseBNLSFinder | Bool | True | Finds an available BNLS server from a pool of recommended servers. |
| BNLSFinderSource | String |  | Overrides the location where BNLS servers are found. |
| UseProxy | Bool | False | If TRUE, attempts to connect to Battle.net through a configured SOCKS4 or SOCKS5 proxy.<br>(see Client\ProxyIP, Client\ProxyPort, and Client\ProxyType) |
| ProxyIP | String | 127.0.0.1 | The IP address of the proxy to connect through. |
| ProxyPort | Long | 1080 | The port number on the proxy IP to connect to. 1-65535 |
| ProxyType | String | SOCKS4 | Controls the type of proxy used. Can be 'SOCKS4' or 'SOCKS5'. |
| ProxyServerResolve | Bool | False | If TRUE, resolves the Battle.net server IP on the proxy rather than the local system. |
| ProxyUsername | String |  | Username used for authenticating to the proxy (SOCKS5 only) |
| ProxyPassword | String |  | Password for authenticated to the proxy (SOCKS5 only) |
| ProxyBNLS | Bool | False | Uses the configured proxy for the connection to BNLS. |
| ProxyMCP | Bool | True | Uses the configured proxy for the connection to the Diablo 2 realm. |
| AccountMode | String | LOGON | Controls account actions taken during login.<ul><li>LOGON: Login to the account (default)</li><li>CREATE: Create an account without first attempting to login.</li><li>CHANGEPASS: Changes the account password to the value in Client\NewPassword</li><li>RESETPASS: Requests your password to be reset. Prompts you to enter an email address unless Emulation\RegisterEmailDefault is set.</li><li>CHANGEEMAIL: Requests your email address to be changed. Prompts you to enter an email unless Emulation\RegisterEmailDefault and Emulation\RegisterEmailChange are set.</li></ul> |
| ManageOnAccountError | Bool | True | If TRUE, opens the account manager when an error occurs while logging in. |
| NewPassword | String |  | The new password to set when Client\AccountMode is "CHANGEPASS". |

### Features
General bot and automation features.
| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| UseBackupChannel | Bool | False | If TRUE, automatically joins a backup channel when kicked. |
| BackupChannel | String |  | The channel to join when kicked if Features\UseBackupChannel is TRUE. |
| ReconnectType | Long  | 2 | Controls behavior when the bot is disconnected from Battle.net.<br><ul><li>0: do not reconnect</li><li>1: reconnect on a fixed timer</li><li>2: reconnect on a timer with an increasing delay for each attempt</li></ul> |
| ReconnectDelay | Long | 300 | The base number of seconds between reconnect attempts (type 1 and 2) |
| ReconnectDelayMax | Long | 3600 | The maximum number of seconds between reconnect attempts (type 2 only) |
| BotMail | Bool | True | If TRUE, allows users to leave messages for each other that will be sent when they next join the channel or check their mail. |
| ProfileAmp | Bool | False | If TRUE, regularly updates the bot's profile with the currently playing track from a configured media player. |
| VoidView | Bool | False | If TRUE, sends periodic /unignore commands when in a channel with SILENT flags to attempt to detect other users. May not always work. |
| GreetMessage | Bool | False | Sends a message to users when they join the channel. See Features\GreetMessageText. |
| GreetMessageText | String |  | The message to send users who join the channel when Features\GreetMessage is enabled. Supports some variables:<ul><li>%user: the user's name</li><li>%ping: the user's ping</li><li>%mail: number of unread bot mail messages the user has (Features\BotMail must be enabled)</li><li>%r: the user's rank in the user database</li><li>%f: the user's flags in the user database</li><li>%chan: name of the current channel</li><li>%me: bot's username</li><li>%ver: bot's version</li><li>%botup: the bot's current uptime</li><li>$cpuup: the bot's system uptime</li><li>%mp3: the name of the song currently being played by the bot's media player (see Features\MediaPlayer)</li><li>%quote: a random quote from the bot's quote list</li><li>%rnd: the name of a random person in the channel</li><li>%bc: the number of people on the bot's internal ban list</li><li>%t: the current time</li><li>%d: the current date</li></ul> |
| WhisperGreet | Bool | False | If TRUE, greet messages will be whispered to the user instead of posted publicly. |
| IdleMessage | Bool | False | Sends a pre-configured message at a fixed interval. See Features\IdleText, Features\IdleDelay, Features\IdleType |
| IdleText | String |  | The text to send when Features\IdleMessage is enabled. Supports some variables:<ul><li>%chan: name of the current channel</li><li>%me: bot's username</li><li>%ver: bot's version</li><li>%botup: the bot's current uptime</li><li>$cpuup: the bot's system uptime</li><li>%mp3: the name of the song currently being played by the bot's media player (see Features\MediaPlayer)</li><li>%quote: a random quote from the bot's quote list</li><li>%rnd: the name of a random person in the channel</li><li>%bc: the number of people on the bot's internal ban list</li><li>%t: the current time</li><li>%d: the current date</li></ul> |
| IdleDelay | Long | 12 | Number of minutes between idle messages. |
| IdleType | String | msg | The type of idle message to send. No value will use "msg".<ul><li>msg: sends a pre-configured message</li><li>uptime: sends the bot's current uptime</li><li>mp3: sends the name of the currently playing song from the bot's media player (see Features\MediaPlayer)</li><li>quote: sends a random quote from the bot's quote file</li></ul> |
| Trigger | String | {.} | The string used to access bot commands. Should be encapsulated in curly brackets {}. Can be >1 character in length. |
| BotOwner | String |  | The name of another user that will be given complete control over the bot. Automatically assigns database rank 200. |
| ChatFilters | Bool | True | If TRUE, enables the blocking of users and messages as well as the combining of related chat events. See also Features\ChatDelay. |
| WhisperWindows | Bool | False | If TRUE, separates whisper conversations into separate windows for each user. |
| WhisperCommands | Bool | False | If TRUE, command responses will be whispered back even when a command is used in the channel. |
| ChatDelay | Long | 500 | The time in milliseconds in which related chat events should be combined. |
| MediaPlayer | String | Winamp | The name of the media player to use with music-related commands. Can be Winamp or iTunes. |
| PlayerPath | String |  | The path to the EXE of the media player. If not set it will be detected automatically. |
| AllowMP3 | Bool | True | If TRUE, allows the use of music-related commands and functionality. |
| NameAutoComplete | Bool | True | If TRUE, pressing TAB while typing a username in the send box will attempt to auto-complete that name from the names in the current channel. |
| AutoCompletePostfix | String | {,} | A string to be appended after a name when TAB auto-complete is used. Should be encapsulated in curly brackets {}. A space will automatically be added after this value. |
| CaseSensitiveFlags | Bool | True | If TRUE, flags in the user database will be case sensitive (flag 'D' will be different from flag 'd') |
| MultiLinePostfix | Long | { [more]} | A string to be appended to any lines from messages that are split up for being too long. Should be encapsulated in curly brackets {}. See also Emulation\MaxMessageLength |
| FriendsListTab | Bool | True | If FALSE, disables the friends list tab and automatic tracking of friend status. |
| RealmAutoChooseServer | String |  | If set, automatically joins a realm with the given name or index (D2DV/D2XP only). Client\UseRealm must be enabled. |
| RealmAutoChooseCharacter | String |  | If set, automatically selects the character with the given name or index (D2DV/D2XP only). Client\UseRealm must be enabled. |
| RealmAutoChooseDelay | Long | 30 | The number of seconds before automatically choosing a realm character.<ul><li>-1: disables automatic choosing</li><li>0: immediately chooses without showing the character selection screen</li></ul>(D2DV/D2XP only) Client\UseRealm must be enabled and Features\RealmAutoChooseCharacter must be set. |

### Moderation
Controls channel moderation functions
| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| BanEvasion | Bool | True | If TRUE, bans any users who join that are on the bot's internal ban list. |
| PhraseBans | Bool | True | If TRUE, bans users who send any message containing a phrase on the banned phrases list. |
| PhraseKick | Bool | True | If TRUE, kicks users instead of banning them for saying banned phrases. |
| LevelBanW3 | Long | 0 | If >0, bans WAR3/W3XP users with a level lower than the set value. |
| LevelBanD2 | Long | 0 | If >0, bans D2DV/D2XP users with a level lower than the set value. |
| LevelBanMessage | String |  | The reason used when banning a user for having a low level. |
| PeonBan | Bool | False | If TRUE, bans WAR3/W3XP users who have the default peon icon. |
| KickOnYell | Bool | False | If TRUE, kicks users who send a message in ALL CAPS. Messages must be longer than 5 characters and be more than 90% uppercase. |
| ShitlistGroup | String |  | The name of a group in the user database to assign to users added to the shitlist. |
| TagbansGroup | String |  | The name of a group in the user database to assign to phrases added to the tagban list. |
| SafelistGroup | String |  | The name of a group in the user database to assign to phrases added to the safelist. |
| RetainOldBans | Bool | False | Keeps bans on the internal ban list even after the issuing operator leaves the channel. |
| StoreAllBans | Bool | False | Adds bans from other operators to the bot's internal ban list. |
| ProtectMessage | String | Lockdown | The reason used when banning users when Moderation\ChannelProtect is enabled. |
| RemoveIdleUsers | Bool | False | If TRUE, bans users who are in the channel longer than a set time without saying anything. See Moderation\IdleBanDelay |
| IdleBanDelay | Long | 300 | The number of seconds from when a user last talked before they will be banned if Moderation\RemoveIdleUsers is enabled. |
| KickIdleUsers | Bool | False | Kicks users instead of banning them when Moderation\RemoveIdleUsers is enabled. |
| IPBans | Bool | True | Enables use of the /ipban command and automatically bans any users with the SQUELCHED flag. |
| BanUDPPlugs | Bool | False | If TRUE, automatically bans users with the UDP plug flag. |
| AutoSafelistLevel | Long | 20 | The level of rank required to be safe from auto-moderation functions. |
| ChannelProtect | Bool | False | If TRUE, automatically bans any non-safelisted users who join the channel. |
| QuietTime | Bool | False | If TRUE, bans any non-safelisted users in the channel who send a message. |
| QuietTimeKick | Bool | False | If TRUE, kicks users who talk when Moderation\QuietTime is enabled instead of banning them. |
| PingBan | Bool | False | If TRUE, bans users with a ping value higher than the level configured in Moderation\PingBanLevel |
| PingBanLevel | Long | 5000 | The maximum allowed ping before a user is banned when Moderation\PingBan is enabled. |

### UI
Controls the look and function of the bot's user interface.
| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |


## In the code
### Adding a new setting
Adding a new setting to the configuration is done entirely within clsConfig.cls.
1. **Pick a section** for the setting to go in. If none of the sections apply you can consider adding a new one, just be sure to define the section name as a SECTION_<NAME> constant at the top of the file.
2. **Create a private field.** Each setting has a private field in the config class. Find the section you've chosen for your setting and add a member for it there. Please follow the naming convention that the other settings use.
3. **Create public GET/LET properties.** Each setting also has a public GET and LET property. This property sets or returns the value of the private field. Find the section for your setting and add properties for it. You should put all of these in the same relative place within the section.
4. **Add a default value** for the setting in the LoadDefaults() method. Again, be sure to put it in the section in the same relative place as the field and properties.
5. **Load the setting's value.** Find the load functions for the config versions this setting can be found in (you usually do not need to create a new one just to add a setting). Using the same methods as the other settings, load the value for your setting here. _Note: ReadSetting() returns a string. ReadSettingB() returns a bool. ReadSettingL() returns a long. There is no method for doubles or other variable types so you will either have to make a function for that type of do the manual conversion from string in the load function._
6. **Save the setting.** Add the setting to the Save() method. Be sure to specify the default value parameter as the private field, so the default system works correctly.