## Bugs
- Overflow in frmChat.AddQ(), probably caused by GetTickCount().
- Database manager: change color of check mark in group box, or come up with a new indicator
- Command manager: crash when deleting a command from a script that no longer exists.
- redundant messages shown when /who'ing a restricted channel
- scripting enable/disable menu state can become out of sync with the script's status, and can only be reset by manually entering a command or reloading scripts

## Features
- Optionally infer username extensions (@Azeroth, @USEast, etc) from the calling user for commands.
- add right click menu option to "add to database" for channel list users
- **Scripting**
 - Integrate script manager
 - Expose CheckRevision (?)

## Internal
- make a function to get console access, or make console access a static object instead of building it every time
- stop using the old udtDatabase type and switch to clsDBEntryObj for the database

## Misc
- Update installer with new Warden.dll, CheckRevision.ini, and libeay32.dll files from [this announcement](http://www.stealthbot.net/forum/index.php?/forum-4/announcement-4-diablo-2warcraft-iii-update-version-check-failed/).

