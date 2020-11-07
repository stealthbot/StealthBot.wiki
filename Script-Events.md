(WIP)

## Creating an event handler
To create an event handler in your script, simply declare a sub-routine with "Event_" followed by the event name, for example to handle the "UserTalk" event you would declare:
```vb
Sub Event_UserTalk(Username, Flags, Message, Ping)
    If Message = "hello" Then
        AddQ "world!"
    End If
End Sub
```
With this example, whenever someone says "hello" in the channel, the bot will respond with "world!".

## List of script events

### Bot status changes
| Event Name | Arguments | Description |
| ---------- | --------- | ----------- |
| FirstRun |  | the bot first starts (and not on subsequent script reloads) |
| Load |  | each time the script is loaded (bot start, script enabled, scripts reloaded) |
| LoggedOn | <ul><li>**Username**: the bot's username, including D2 character name if applicable</li><li>**Product**: the bot's 4-digit product code, reversed (ex: PX2D)</li></ul> | The bot successfully logs in and enters chat (received SID_ENTERCHAT back from the server) |
| ChannelJoin | <ul><li>**ChannelName**: name of the channel</li><li>**Flags**: channel's numeric flags (see [BNETDocs - Chat Flags](https://bnetdocs.org/document/15/chat-flags))</li></ul> | the bot joins a new channel |
| ChannelLeave |  | the bot leaves a channel |
| Close |  | each time the script is unloaded (bot close, script disabled, scripts reloaded) |
| LoggedOff |  | the bot disconnects from Battle.net |
| Shutdown |  | the bot closes |

### Bot functions
| Event Name | Arguments | Description |
| ---------- | --------- | ----------- |
| Command | <ul><li>**CommandObj**: an object providing details about the execution of a command</li></ul> | a command is issued to the bot (does not mean it was successfully executed) |
| MessageQueued | <ul><li>**MessageID**: a numeric identifier for the message</li><li>**Message**: the text of the queued message</li><li>**Tag**: a meta-tag associated with the queued message</li></ul> | a message was added to the bot's outgoing message queue |
| MessageSent | <ul><li>**MessageID**: a numeric identifier for the message</li><li>**Message**: the text of the sent message</li><li>**Tag**: a meta-tag associated with the sent message</li></ul> | a message was taken off the queue and sent to the server |
| Error | <ul><li>**Number**: a number identifying the error</li><li>**Description**: a string describing the error</li><li>**Line**: the line number in the script where the error occurred (may not always match the actual line in the script file)</li><li>**Column**: the position in the line where the error occurred</li><li>**Text**: ??</li><li>**Source**: ??</li></ul> | an error occurs in the execution of a script |
| PressedEnter | <ul><li>**Text**: the contents of the send box</li></ul> | the ENTER/RETURN key is pressed while focus is on the send box |
| PacketReceived | <ul><li>**Protocol**: a string identifying the protocol that the packet is associated with (ex: BNCS, BNLS, MCP)</li><li>**ID**: indicates the packet's format and purpose (see [BNETDocs - Packet Index](https://bnetdocs.org/packet/index))</li><li>**Length**: the full length of the packet</li><li>**Data**: a string containing the raw packet data, including any headers</li></ul> | the bot receives a packet on one of its internal sockets |
| PacketSent | <ul><li>**Protocol**: a string identifying the protocol that the packet is associated with (ex: BNCS, BNLS, MCP)</li><li>**ID**: indicates the packet's format and purpose (see [BNETDocs - Packet Index](https://bnetdocs.org/packet/index))</li><li>**Length**: the full length of the packet</li><li>**Data**: a string containing the raw packet data, including any headers</li></ul> | the bot sends a packet on one of its internal sockets |

### Chat events
| Event Name | Arguments | Description |
| ---------- | --------- | ----------- |
| UserEmote | <ul><li>**Username**: the name of the user that sent the message</li><li>**Flags**: the flags of the user that sent the message</li><li>**Message**: the text of the message sent</li></ul> | a user in the channel sends an emote (/emote or /me command) |
| UserInChannel | <ul><li>**Username**: the name of the user</li><li>**Flags**: the user's chat flags</li><li>**Message**: a string describing the user's product and product-specific stats (ex: "WarCraft II: Battle.net Edition (0 wins)")</li><li>**Ping**: the user's ping</li><li>**Product**: the user's 4-digit product code, in forward order (ex: D2XP)</li><li>**StatUpdate**: TRUE if this is an update for an existing user</li></ul> | occurs once for each user in the channel when the bot first joins it, and again whenever a user's statstring is updated |
| UserJoins |  |  |
| UserLeaves |  |  |
| UserTalk |  |  |
| WhisperFromuser |  |  |
| FlagUpdate |  |  |
|  |  |  |
|  |  |  |
|  |  |  |