## Bugs
- Overflow in frmChat.AddQ(), probably caused by GetTickCount().
- Command manager: crash when deleting a command from a script that no longer exists.
- redundant messages shown when /who'ing a restricted channel

## Features
- Optionally infer username extensions (@Azeroth, @USEast, etc) from the calling user for commands.
- add right click menu option to "add to database" for channel list users
- **Scripting**
 - Integrate script manager
 - Expose CheckRevision (?)

## Internal
- make a function to get console access, or make console access a static object instead of building it every time
- stop using the old udtDatabase type and switch to clsDBEntryObj for the database
- clean up: modBNCS (clsBNCS like clsMCPHandler?), modBNLS (clsBNLS?), modWar3Clan (merge into clsClanPacketHandler?), clsFriendlistHandler (packet buffer?)

