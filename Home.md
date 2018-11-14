Welcome to the SchedulerBot wiki!

# Quick Start

1. [Invite the bot](http://bit.ly/schedulerbot-discord) to your Discord server.
2. Run `+init <timezone>` with a timezone of your choice (e.g. `+init America/Los_Angeles`). See [this link](http://bit.ly/tz-timezones) under the TZ column for a list of valid timezones.
3. Create your first event (e.g. `+event CSGO Scrims 30 Dec 8pm-10pm`).
4. Sit back and wait for the bot to notify you when your event is starting!

# Command List

**NOTE:** This command list is a work in progress. All of the bot's commands are listed here but may not have descriptions and examples. You can find greater details on the command's usage by typing `+help <command>` with the bot itself, where `<command>` is the command that you want to look up.

All command examples assume the use of the default `+` command prefix.

## General Commands

Command | Description | Syntax | Example
---|---|---|---
**init** | Initialises the guild calendar with a specific TZ timezone. This command **must** be run first before creating events. See [this link](http://bit.ly/tz-timezones) under the TZ column for a list of valid timezones. | `init <timezone>`; `<timezone>`: A timezone name from the TZ database (case-sensitive) | `+init America/Los_Angeles`
**ping** | Pings the bot. | `ping` | `+ping`
**info** | Get information about the bot. | `info` | `+info`
**prefix** | View the bot's current prefix | `prefix` | `+prefix`
**time** | Get the current time in the set timezone. *NOTE: You must initialise the calendar's timezone first with the `init` command before using this command. | `time` | `+time`
**support** | Get an invite link to the bot's support Discord server. | `support` | `+support`
**invite** | Get an invite link for the bot. | `invite` | `+invite`
**help** | Get help for using the bot. | `help [command]`; `[command]`: The command that you would like to get additional help for (optional) | `+help`, `+help event update`, `+help settings`

## Event Commands

Command | Description | Syntax | Example
---|---|---|---
**event** | | |
**event list** | | |
**event update** | | |
**event delete** | | |
**event rsvp** | | |

To be completed

## Permissions Commands

Command | Description | Syntax | Example
---|---|---|---
**perms allow** | | |
**perms deny** | | |
**perms show** | | |
**perms nodes** | | |

To be completed

## Settings Commands

Command | Description | Syntax | Example
---|---|---|---
**settings** | | |
**settings prefix** | | |
**settings defaultchannel** | | |
**settings timezone** | | |

To be completed