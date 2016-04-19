This page describes the plan for a future logging system.

## Matrix

| Type | Daily Master | Master | Daily ISO | ISO | Temporary |
| ---- | :------: | :------: | :-----: | :-----: | :-----: |
| RAW | X | - | - | - | - |
| Events | - | - | - | - | - |
| Packets | - | - | - | - | X |
| Chat | - | - | X | - | - |
| Commands | - | X | - | - | - |
| Errors | - | - | - | - | - |
| Debug | - | - | - | - | X |
| Scripts | - | - | - | - | - |

* Daily master: the current format for most of the bot's logging. One file for each day, shared between all log types.
* Master: a single file shared between all log types. (such as the current master.txt)
* Daily ISO: one file for each day, unique to each log type
* ISO: a single file unique to each log type
* Temporary: one log file, unique for each log type. Old data is deleted when the bot starts.

## Log Format
* Text
* HTML
* XML

## File Structure
* Logs
  * master
    * 4-8-2016.log
    * 4-9-2016.log
    * 4-10-2016.log
  * chat
    * 4-8-2016.log
    * 4-9-2016.log
    * 4-10-2016.log
  * master.log
  * packets-temp.log
  * debug-temp.log
 