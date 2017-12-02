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
| Section | Key | Description | Type | Notes |
| ------- | --- | ----------- | ---- | ----- |
| Main | ConfigVersion | Config format version | Long | DO NOT MODIFY |
| Main | DisableNews | Disables the StealthBot news and update checking | Boolean |  |
| Client | Username | The bot's classic Battle.net username | String | Does not include namespace (#Azeroth, #USEast, etc) |
| Client | Password | The bot accounts password | String | This is stored in plain text. It is case-insensitive to be compatible with the official game clients unless the _Emulation\UseLowerCasePassword_ setting is set to False. |
| Client | CdKey | A CD key for the base game (non-expansion) of the game set in _Client\Game_. | String | This is stored in plain text and can be saved to and retrieved from the CD key manager. |
| Client | ExpKey | A CD key for the expansion pack of the chosen game. | String | This is only required if using a game with an expansion. See: _Client\CdKey_ |
| Client | UseSpawn | Set to true to use the spawn system. | Boolean | Only available when _Client\Game_ is set to STAR, JSTR, or W2BN. |
| Client | Game | The game code that the bot should connect with. | String | Must be exactly 4 characters. |
| Client | Server | The Battle.net server that the bot should connect to. | String | |
| Client | HomeChannel | The channel for the bot to automatically join. | String | If this is left blank, the bot will join the default channel for its game, as determined by the server. |
| Client | AutoConnect | Automatically connects the bot after starting. | Boolean | |
| Client | UseD2Realms | Allows the bot to login to a Diablo 2 realm character. | Boolean | If this is set to False, Open Battle.net will be used. |
| Client | UseBNLS | Uses a 3rd party server to assist with the login process. | Boolean | If this is set to False, you will be required to have the hash files for the chosen game in your bots folder. |
| Client | BNLSServer | The BNLS server to use. | String | Only used if _Client\UseBNLS_ is set to True. |
| Client | UseBNLSFinder | Automatically finds a BNLS server to connect to. | Boolean | Only used if _Client\UseBNLS_ is set to True. |
| Client | BNLSFinderSource | Overrides the source of BNLS servers used by the BNLS finder. | String | If left blank, the StealthBot.net finder service will be used. |
| Client | UseProxy | Enables the use of a SOCKS proxy to connect to the Battle.net server. | Boolean | |
| Client | ProxyIP | The IP address or hostname of the proxy server to connect through. | String | |
| Client | ProxyPort | The remote port on the proxy to connect to. | Long | |
| Client | ProxyType | The type of proxy to use. | String | Can be either "SOCKS4" or "SOCKS5". |
| Client | ProxyServerResolve | Asks the proxy server to resolve the servers hostname. | Boolean | |
| Client | ProxyUsername | The username to use to authenticate the proxy server. | String | |
| Client | ProxyPassword | The password to use when authenticating to the proxy server. | String | |
| Client | ProxyBNLS | Uses the proxy to connect to the BNLS server. | Boolean | |
| Client | ProxyMCP | Uses the proxy to connect to the Diablo 2 realm server. | Boolean | |
| Client | AccountMode | The default action to take when logging into the account. | String | This setting is controlled by the Account Manager (Bot -> Account Manager). |
| Client | ManageOnAccountError | Opens the command manager if an error occurs while logging in. | Boolean | |
| Client | NewPassword | The password to change your account to. | String | |
| Features | UseBackupChannel | Joins a backup channel should the bot be kicked or banned from a channel. | Boolean | |
| Features | BackupChannel | The channel to join when kicked or banned. | String | |
| Features | ReconnectType | The timing strategy to use when reconnecting. | Long | 0 = disabled, 1 = static delay, 2 = delay * try |
| Features | ReconnectDelay | The initial delay to use when reconnecting using Type 1 or 2. | Long | ?? units ?? |
| Features | ReconnectDelayMax | The maximum time to wait when reconnecting using Type 2. | Long | ?? units ?? |
| Features | BotMail | Allows bot users to leave messages for other users. | Boolean | |
| Features | ProfileAmp | Automatically updates the bot account's profile with Now Playing information from a local media player. | Boolean | |
| Features | VoidView | Allows the bot to see users in the channel "The Void". | Boolean | May cause lag. |
| Features | GreetMessage | Enables a message to be sent to users when they join the bot's channel. | Boolean | |
| Features | GreetMessageText | The message to send to joining users. | String | |
| Features | WhisperGreet | Uses the /whisper system to send greet messages. | Boolean | |
| Features | IdleMessage | Sends a customizable message at a set interval. | Boolean | |
| Features | IdleText | The text to send with the idle message. | String | |
| Features | IdleDelay | The interval to send idle messages. | Long | ?? units ?? |
| Features | IdleType | The type of idle message to use. | String | Accepted values: msg, uptime, mp3, quote |
| Features | Trigger | The string used to identify commands. | String | This trigger is required before a command to identify it. Can be multiple characters. |
| Features | BotOwner | The account to give full access to the bot to. | String | Set this as the bot sees it, including namespaces (#Azeroth, #USEast, etc). This user will be given rank 200. |
| Features | ChatFilters | Reduces spam in the chat window. | Boolean | |
| Features | WhisperWindows | Separates whispers into individual, IM-style windows. | Boolean | |
| Features | WhisperCommands | Whispers command replies to users. | Boolean | |
| Features | ChatDelay | The delay to use when combining chat events. | Long | |
| Features | MediaPlayer | The name of the media player to use. | String | |
| Features | PlayerPath | The path to the media player executable. | String | |
| Features | AllowMP3 | Enables commands for controlling a the media player. | Boolean | |
| Features | NameAutoComplete | Enables tab-auto-completion of usernames from the chat window. | Boolean | |
| Features | AutoCompletePostfix | The string to append to the username when using auto-complete. | String | |
| Features | CaseSensitiveFlags | Differentiates between flag D and flag d in the user database. | Boolean | |
| Features | MultiLinePostfix | Specifies the string that is appended to a line that exceeds the maximum character limit for a message. | String | The entire message will still be sent, it will just be broken up into several messages, with this value at the end of each line before the last. |
| Features | FriendsListTab | Enables the friends list tab and friend tracking. | Boolean | |
| Features | RealmAutoChooseServer | The name or index of the preferred D2 realm server to connect to. | String | |
| Features | RealmAutoChooseCharacter | The name of index of the preferred D2 realm character to login as. | String | |
| Features | RealmAutoChooseDelay | The time to wait before automatically choosing a realm character. | Long | ?? units ??
 |

## In the code
### Adding a new setting
Adding a new setting to the configuration is done entirely within clsConfig.cls.
1. **Pick a section** for the setting to go in. If none of the sections apply you can consider adding a new one, just be sure to define the section name as a SECTION_<NAME> constant at the top of the file.
2. **Create a private field.** Each setting has a private field in the config class. Find the section you've chosen for your setting and add a member for it there. Please follow the naming convention that the other settings use.
3. **Create public GET/LET properties.** Each setting also has a public GET and LET property. This property sets or returns the value of the private field. Find the section for your setting and add properties for it. You should put all of these in the same relative place within the section.
4. **Add a default value** for the setting in the LoadDefaults() method. Again, be sure to put it in the section in the same relative place as the field and properties.
5. **Load the setting's value.** Find the load functions for the config versions this setting can be found in (you usually do not need to create a new one just to add a setting). Using the same methods as the other settings, load the value for your setting here. _Note: ReadSetting() returns a string. ReadSettingB() returns a bool. ReadSettingL() returns a long. There is no method for doubles or other variable types so you will either have to make a function for that type of do the manual conversion from string in the load function._
6. **Save the setting.** Add the setting to the Save() method. Be sure to specify the default value parameter as the private field, so the default system works correctly.