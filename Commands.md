SaltBot aims to provide an extensive range of commands, allowing for the complete management and control of any guild or user. The commands also allow for an easy interaction with [Configuration files](./Configs), letting the bot adapt to your guild, _and_ your users.

> * Arguments encased with _`<>`_ show required parameters.

> * Arguments encased with _`[]`_ show optional parameters.

> * Arguments may be listed with internal text. This text is the _type_ of data that needs to be supplied.

> * `UID` stands for User-ID, and represents a username, or an ID

> * Usernames can be partial. If the user isn't allowed to specify multiple users, the first-found username containing the parameter will be used, otherwise, all users matching the parameter will be used

> * Durations are specified in a set format (`Months:Weeks:Days:Hours:Minutes:Seconds`), I.E., 2w3d represents two weeks and 3 days.

# Contents
* [Utility commands](#utility-commands-top)
* [Administrator commands](#administrator-commands-top)
* [Multi-action commands](#multi-action-commands-top)

## The components of a command 
Command-prefix, command, arguments

## Commands and Permissions
### Utility commands ([top](#))
Command|Permission|Description
---|---|---
help|bot.help|Display generic bot information and the command `help view`
help view|bot.help.view|Display a list of commands available to the user
help view [all]|bot.help.view.all|Display a list of all commands to the user
help view [UID]|bot.help.view.user|View the available commands to another user. Useful for debugging

### Administrator commands ([top](#))
Command|Permission|Description
---|---|---
ban \<u:UID\>|admin.ban.perm|Bans the specified user indefinitely (permanently) 
ban \<u:UID\> [r:reason]|admin.ban.param.reason|Ban's the specified user with a reason
ban \<u:UID\> [d:duration]|admin.ban.param.duration|Ban's the specified user for a duration. 
ban \<u:UID\> [r:reason] [d:duration]|admin.ban.info.*|Ban's the specified user with a reason, for a duration

## In-depth command parameters
### Multi-action commands ([top](#))
### Cross-guild commands ([top](#))