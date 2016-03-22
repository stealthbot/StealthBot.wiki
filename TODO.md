- Overflow in frmChat.AddQ(), probably caused by GetTickCount().
- Add command (or sub-command) to get the number of shitlist entries or phrase bans.
- Make chat message filters default to having wildcards on both sides.
Add server-provided channel list to bot menu.
- Optionally infer username extensions (@Azeroth, @USEast, etc) from the calling user for commands.
- Database manager nodes are collapsed on save.
- Database manager group check boxes don't stick/have funky behavior.
- Crash when deleting a command from a script that no longer exists.
- Replace hard-coded strings with constant values, especially when they involve the config and file paths.
- Update installer with new Warden.dll, CheckRevision.ini, and libeay32.dll files from [this announcement](http://www.stealthbot.net/forum/index.php?/forum-4/announcement-4-diablo-2warcraft-iii-update-version-check-failed/).
- Find out if BNCSUtil.dll is still needed for anything and if not, remove it.

- Add BNFTP support
- Organize menus and settings
- Organize config.ini