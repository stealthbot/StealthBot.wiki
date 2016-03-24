This is a list of variables declared in modGlobals and their purpose. Items marked with [REMOVED] have been taken out in the reorg branch.

- long uTicks - tracks uptime, incremented every second on a timer
- [REMOVED] byte ForcedJoinsOn - appears to be unused
- long ReconnectTimerID - used for auto reconnecting
- long ExReconnectTimerID - used for reconnecting
- [REMOVED] long UnsquelchTimerID - appears to be unused
- long SCReloadTimerID - used to delay script reloads
- long ClanAcceptTimerID - used to time clan invites
- long QueueTimerID - used for timing the queue
- [REMOVED] long AutoChatFilter - appears to be unused
- bool rtbWhispersVisible - if the whisper window is visible
- bool cboSendHadFocus - resets focus to send box on form focus
- long cboSendSelStart - used for tracking cursor position in send box (for auto-complete)
- long cboSendSelLength - same purpose as cboSendSelStart
- bool RealmError - true if the realm process encountered an error
- [REMOVED] string PacketLogFilePath - appears to be unused
- bool LogPacketTraffic - indicates that packet traffic should be logged
- [REMOVED] long ScriptMenu_ParentID - unused
- long CfgVersion - config file version

- udtGetAccessResponse VoteInitiator - user who initiated vote

- clsQueue g_Queue - outgoing message queue
- clsOSVersion g_OSVersion - operating system version info, for version specific functions
- clsScriptSupportClass SharedScriptSupport - exposes functionality to scripting system
- clsBNCSRecvBuffer BNCSBuffer - holds data received by BNCS
- clsBNLSRecvBuffer BNLSBuffer - holds data received by BNLS
- clsErrorHandler GErrorHandler - used for looking up error codes

- [REMOVED] bool AttemptedFirstReconnect - appears to be unused
- string ConfigOverride - overriden location of config file (-cpath arg)
- string CommandLine - command line arguments
- long lLauncherVersion - version of the launcher

- long rtbChatLength - length of the text in frmChat rtb

- bool g_Connected - tracks if connected to a bnet server
- bool g_Online - tracks if entered chat

- bool AwaitingSystemKeys - sent request for my account stats
- bool AwaitingSelfRemoval - removing yourself from the clan

- clsQuotesObj g_Quotes - stores quotes
- clsChannelobj g_Channel - stores info about the current channel
- clsLogger g_Logger - used for writing to log files
- clsClanObj g_Clan - stores info about the bot's clan
- Collection g_Friends - bot's friend list
- clsBNCSQueue g_BNCSQueue - BNCS packet queue

- bool UserCancelledConnect - has the user stopped the connection? (don't reconnect)
- bool BotIsClosing - the bot is closing, don't do stuff
- bool GotBNLSList - if we've gotten the remote bnls server list
- bool LocatingAltBNLS - are we currently trying to find another bnls server?

- string CurrentUsername - the bot's current username
- bool ProfileRequest - true if requesting a user's profile
- bool Protect - true if  channel protection is active
- string[] QC - quick channels
- Collection PublicChannels - stores public channel list sent by the server
- bool SkipUICEvents - don't process UserInChannel events (for performance reasons in certain channels)

- [REMOVED] bool DisableMonitor - unused
- bool JoinMessagesOff - join leave messages are disabled
- bool Filters - true if chat filtering is enabled.. should really be renamed
- bool mail - indicates if the mail system is enabled
- [REMOVED] string Mimic - unused
- bool BotLoaded - appears to be set and never referenced
- string ProtectMsg - channel protection message, should really be in botvars or something

- string LastWhisper - the last whisper received by the bot
- Date LastWhisperFromTime - time the last whisper was received
- string LastWhisperTo - last user a whisper was sent to, for /rw
- bool Caching - waiting for information, used with channel sweep commands
- [REMOVED] string[] UserTracker - unused
- bool Dii - true if using diablo 2
- bool PPL - true if requesting a public profile
- string PPLRespondTo - user requesting a public profile
- long MyFlags - the bot's current channel flags
- [REMOVED] bool Unsquelching - true if unsquelching someone, doesn't appear to be used
- int BanCount - it's a global variable.. and also a local variable in many places, and a property of the  channel object... i dunno
- string g_lastQueueUser - the last user ... for something, used in ssc.addq
- bool PassedClanMotdCheck - used for passive, silent motd update checks
- bool g_request_receipt - true if waiting on a response for something

- [REMOVED] byte LastAdd - unused
- string WatchUser - user being watched (red highlight)
- bool bFlood - checked several times but never assigned, appears to be part of the old emergency flood protection system
- clsBotVars BotVars - bot variables

- Collection colLastSeend - last time a user was seen by the bot
- Collection colProfiles - appears to be part of an attempt at a profile system, not actually used

- long LastWhisperTime - last tick count when a whisper was received, assigned but never used

- string[] Phrases - phrase bans
- [REMOVED] string[] ClientBans - unused, held banned clients before this was done by the database
- bool PhraseBans - true if phrase bans are enabled
- bool SuppressProfileOutput - hides server response to a profile request
- string SpecificProfileKey - a specific profile key waiting to be received
- string[] Catch - list of catch phrases
- [REMOVED] udtChanList gChannel - old channel info struct
- udtBanList[] gBans - the bot's internal banlist
- udtOutFilters[] gOutFilters - outgoing chat filter replacements
- [REMOVED] Collection colSafelist - unused, list of safelisted users before new database system
- string[] gFilters - list of chat filters
- [REMOVED] Collection colQueue - appears to be unused
- udtDatabase[] DB - the user database
- [REMOVED] string[] gFloodSafelist - probably unused, part of the old EFP system
- [REMOVED] string[] Last4Messages - unused, referenced in commented out modOtherCode.SpamCheck()
- int AutoModSafelistValue - level of access required to be safe from automatic moderation

- long ExReconTicks - used with the extended reconnect timer
- long ExReconMinutes - used with the extended reconnect timer

- int VoteDuration - duration of a vote (/vote system)
- clsDataBuffer PBuffer - outgoing packet buffer
- clsCTooltip ListToolTip - tool tip for lists (channel, clan, etc)
- [REMOVED] byte AwaitingEmailReg - unused
- [REMOVED] int g_ThisIconCode - appears to be unused, assigned but never checked

- [REMOVED] bool Highlighted - appears to be unused
- long MatchIndex - something with name auto-complete
