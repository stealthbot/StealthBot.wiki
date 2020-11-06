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
| Game | String | STAR | The 4-digit product code associated with the game to be emulated. Supported products:<br><ul><li>STAR: StarCraft</li><li>SEXP: StarCraft Broodwar</li><li>W2BN: WarCraft 2: Battle.net Edition</li><li>D2DV: Diablo 2</li><li>D2XP: Diablo 2: Lord of Destruction</li><li>WAR3: WarCraft 3: Reign of Chaos</li><li>W3XP: WarCraft 3: The Frozen Throne</li><li>DSHR: Diablo Shareware</li><li>DRTL: Diablo Retail</li><li>SSHR: StarCraft Shareware</li><li>JSTR: Japanese StarCraft</li> |
| Server | String | useast.battle.net | The hostname or IP of the Battle.net server to connect to. |
| HomeChannel | String |  | Name of the channel to automatically join once the bot enters chat. |
| AutoConnect | Bool | False | Automatically connects the bot when it's opened. |
| UseRealm | Bool | False | Attempts to join a Diablo 2 realm (D2DV/D2XP only) |
| UseBNLS | Bool | True | Uses a special server to assist the bot in connecting. If this is disabled then you will need the hash files for the game you are attempting to connect with placed in their appropriate location in your bot folder. |
| BNLSServer | String |  | The hostname or IP of the BNLS server to connect to. |
| UseBNLSFinder | Bool | True | Finds an available BNLS server from a pool of recommended servers. |
| BNLSFinderSource | String |  | Overrides the location where BNLS servers are found. |
| UseProxy | Bool | False | If TRUE, attempts to connect to Battle.net through a configured SOCKS4 or SOCKS5 proxy.<br>(see Client\ProxyIP, Client\ProxyPort, and Client\ProxyType) |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |


### Main
| Key | Description | Type |
| --- | ----------- | ---- |
| ConfigVersion | Config format version | Long |
| DisableNews | Disables the StealthBot news and update checking | Boolean |

### Client
| Key | Description | Type |
| --- | ----------- | ---- |
| Username | The bot's classic Battle.net username | String |
| Password | The bot accounts password | String |
| CdKey | A CD key for the base game (non-expansion) of the game set in _Client\Game_. | String |
| ExpKey | A CD key for the expansion pack of the chosen game. | String |
| UseSpawn | Set to true to use the spawn system. | Boolean |
| Game | The game code that the bot should connect with. | String |
| Server | The Battle.net server that the bot should connect to. | String |
| HomeChannel | The channel for the bot to automatically join. | String |
| AutoConnect | Automatically connects the bot after starting. | Boolean |
| UseD2Realms | Allows the bot to login to a Diablo 2 realm character. | Boolean |
| UseBNLS | Uses a 3rd party server to assist with the login process. | Boolean |
| BNLSServer | The BNLS server to use. | String |
| UseBNLSFinder | Automatically finds a BNLS server to connect to. | Boolean |
| BNLSFinderSource | Overrides the source of BNLS servers used by the BNLS finder. | String |
| UseProxy | Enables the use of a SOCKS proxy to connect to the Battle.net server. | Boolean |
| ProxyIP | The IP address or hostname of the proxy server to connect through. | String |
| ProxyPort | The remote port on the proxy to connect to. | Long |
| ProxyType | The type of proxy to use. | String |
| ProxyServerResolve | Asks the proxy server to resolve the servers hostname. | Boolean |
| ProxyUsername | The username to use to authenticate the proxy server. | String |
| ProxyPassword | The password to use when authenticating to the proxy server. | String |
| ProxyBNLS | Uses the proxy to connect to the BNLS server. | Boolean |
| ProxyMCP | Uses the proxy to connect to the Diablo 2 realm server. | Boolean |
| AccountMode | The default action to take when logging into the account. | String |
| ManageOnAccountError | Opens the command manager if an error occurs while logging in. | Boolean |
| NewPassword | The password to change your account to. | String |

### Features
| Key | Description | Type |
| --- | ----------- | ---- |
| UseBackupChannel | Joins a backup channel should the bot be kicked or banned from a channel. | Boolean |
| BackupChannel | The channel to join when kicked or banned. | String |
| ReconnectType | The timing strategy to use when reconnecting. | Long |
| ReconnectDelay | The initial delay to use when reconnecting using Type 1 or 2. | Long |
| ReconnectDelayMax | The maximum time to wait when reconnecting using Type 2. | Long |
| BotMail | Allows bot users to leave messages for other users. | Boolean |
| ProfileAmp | Automatically updates the bot account's profile with Now Playing information from a local media player. | Boolean |
| VoidView | Allows the bot to see users in the channel "The Void". | Boolean |
| GreetMessage | Enables a message to be sent to users when they join the bot's channel. | Boolean |
| GreetMessageText | The message to send to joining users. | String |
| WhisperGreet | Uses the /whisper system to send greet messages. | Boolean |
| IdleMessage | Sends a customizable message at a set interval. | Boolean |
| IdleText | The text to send with the idle message. | String |
| IdleDelay | The interval to send idle messages. | Long |
| IdleType | The type of idle message to use. | String |
| Trigger | The string used to identify commands. | String |
| BotOwner | The account to give full access to the bot to. | String |
| ChatFilters | Reduces spam in the chat window. | Boolean |
| WhisperWindows | Separates whispers into individual, IM-style windows. | Boolean |
| WhisperCommands | Whispers command replies to users. | Boolean |
| ChatDelay | The delay to use when combining chat events. | Long |
| MediaPlayer | The name of the media player to use. | String |
| PlayerPath | The path to the media player executable. | String |
| AllowMP3 | Enables commands for controlling a the media player. | Boolean |
| NameAutoComplete | Enables tab-auto-completion of usernames from the chat window. | Boolean |
| AutoCompletePostfix | The string to append to the username when using auto-complete. | String |
| CaseSensitiveFlags | Differentiates between flag D and flag d in the user database. | Boolean |
| MultiLinePostfix | Specifies the string that is appended to a line that exceeds the maximum character limit for a message. | String |
| FriendsListTab | Enables the friends list tab and friend tracking. | Boolean |
| RealmAutoChooseServer | The name or index of the preferred D2 realm server to connect to. | String |
| RealmAutoChooseCharacter | The name of index of the preferred D2 realm character to login as. | String |
| RealmAutoChooseDelay | The time to wait before automatically choosing a realm character. | Long |

### Moderation
| Key | Description | Type |
| --- | ----------- | ---- |
| BanEvasion | Enables ban evasion enforcement | Boolean |
| PhraseBans | Enables phrase banning | Boolean |
| PhraseKick | Kicks instead of bans for phrase violations | Boolean |
| LevelBanW3 | Sets the minimum WarCraft 3 level required to join the channel. | Long |
| LevelBanD2 | Sets the minimum Diablo 2 character level required to join the channel. | Long |
| LevelBanMessage | The message sent when banning a user because of not meeting the level requirements. | String |
| PeonBan | Bans WarCraft 3 peons. | Boolean |
| KickOnYell | Kicks users for typing in all capital letters. | Boolean |
| ShitlistGroup | The default usergroup to add people to when using the /shitadd command. | String |
| TagbansGroup | The default usergroup to add people to when using the /tagadd command. | String |
| SafelistGroup | The default usergroup to add people to when using the /safeadd command. | String |
| RetainOldBans | Retains a list of banned users across channel joins (for Ban Evasion). | Boolean |
| StoreAllBans | Stores bans done by other channel operators (for Ban Evasion). | Boolean |
| ProtectMessage | The message used when channel protection is enabled. | Boolean |
| RemoveIdleUsers | Bans users that have not been active in the channel. | Boolean |
| IdleBanDelay | The time that a user must be idle before being banned. | Long |
| KickIdleUsers | Kicks idle users instead of banning them. | Boolean |
| IPBans | Bans squelched users. | Boolean |
| UDPBan | Bans users with a UDP lag plug. | Boolean |
| AutoSafelistLevel | The minimum rank required for a user to be automatically safelisted. | Long |
| ChannelProtection | Bans non-safelisted users from the channel. | Boolean |
| QuietTime | Bans non-safelisted users that talk in the channel. | Boolean |
| QuietTimeKick | Kicks non-safelisted users that talk in the channel. | Boolean |
| PingBan | Bans users with a ping higher than a set value. | Boolean |
| PingBanLevel | The maximum allowed ping before a user is banned. | Long |

## In the code
### Adding a new setting
Adding a new setting to the configuration is done entirely within clsConfig.cls.
1. **Pick a section** for the setting to go in. If none of the sections apply you can consider adding a new one, just be sure to define the section name as a SECTION_<NAME> constant at the top of the file.
2. **Create a private field.** Each setting has a private field in the config class. Find the section you've chosen for your setting and add a member for it there. Please follow the naming convention that the other settings use.
3. **Create public GET/LET properties.** Each setting also has a public GET and LET property. This property sets or returns the value of the private field. Find the section for your setting and add properties for it. You should put all of these in the same relative place within the section.
4. **Add a default value** for the setting in the LoadDefaults() method. Again, be sure to put it in the section in the same relative place as the field and properties.
5. **Load the setting's value.** Find the load functions for the config versions this setting can be found in (you usually do not need to create a new one just to add a setting). Using the same methods as the other settings, load the value for your setting here. _Note: ReadSetting() returns a string. ReadSettingB() returns a bool. ReadSettingL() returns a long. There is no method for doubles or other variable types so you will either have to make a function for that type of do the manual conversion from string in the load function._
6. **Save the setting.** Add the setting to the Save() method. Be sure to specify the default value parameter as the private field, so the default system works correctly.