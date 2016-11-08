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
<table>
  <tr>
    <th>Command</th>
    <th>Permission</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>help</td>
    <td>bot.help</td>
    <td>Display generic bot information and the command <code>help view</code></td>
  </tr>
  <tr>
    <td>help &lt;view&gt;</td>
    <td>bot.help.view</td>
    <td>Display a list of commands available to the user</td>
  </tr>
  <tr>
    <td>help view [all]</td>
    <td>bot.help.view.all</td>
    <td>Display a list of all commands to the user</td>
  </tr>
  <tr>
    <td>help view [UID]</td>
    <td>bot.help.view.user</td>
    <td>View the available commands to another user. Useful for debugging</td>
  </tr>
</table>


### Administrator commands ([top](#))
<table>
<tr>
<th>Command</th>
<th>Permission</th>
<th>Description</th>
</tr>
  <tr>
    <td>ban &lt;u:UID&gt;</td>
    <td>admin.guild.ban.perm</td>
    <td>Bans the specified user from the current guild indefinitely (permanently)</td>
  </tr>
<tr>
    <td>ban &lt;u:UID&gt; [r:reason]</td>
    <td>admin.guild.ban.param.reason</td>
    <td>Ban's the specified user with a reason</td>
  </tr>
<tr>
    <td>ban &lt;u:UID&gt; [d:duration]</td>
    <td>admin.guild.ban.param.duration</td>
    <td>Ban's the specified user for a duration.</td>
  </tr>
<tr>
    <td>ban &lt;u:UID&gt; [vc:VoiceChannel]</td>
    <td>admin.voicechannel.ban.param.voicechannel</td>
    <td>Bans the specified user from the VoiceChannel(s) indefinitely (permanently) </td>
  </tr>
</table>

## In-depth command parameters
### Multi-action commands ([top](#))
### Cross-guild commands ([top](#))
### Cross-guild commands ([top](#))