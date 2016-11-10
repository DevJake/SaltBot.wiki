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
Multi-action commands allow a command's parameters to specify multiple elements of the same data type. This allows for a single command to function on a large-scale.

If, for example, you wish to mute 10 users, you would be required to perform a slightly variant command 10 times. Multi-action commands avoid this dilemma. Multi-action commands allow a parameter to separate data entries with a pre-defined separating character. Example:
`.mute u:Username1;UserID1;Username2; r:Voice spamming vc:*`

The above command would mute _Username1_, _Username2_ and the user with ID _UserID1_, permanently, in all VoiceChannels. Each would receive the reason _Voice spamming_. As can be seen, a semicolon (`;`) is the default separator. 

Of course, multiple elements can also be entered by repeating the same tag, such as

`.mute u:Username1 u:UserID1 u:Username2; r:Voice spamming vc:*`

Although the multi-action command can make multiple entries easier to perform.

Multi-action parameters can be used for any parameter, but some parameters require additional data to function. In the example of the `.mute` command:

`.mute u:Salt001 r:Voice spamming;Annoying d:1h`

This command would function, but 

`.mute u:Salt001 r:Voice spamming;Annoying d:1h;2d`

would fail to run. The first command would mute _Salt001_ for an hour, for two reasons, whilst the second command would attempt to mute _Salt001_ for two reasons, for two different time-scales. The solution to this issue is discussed below.

### Partial and full-action commands ([top](#))
As was shown above, multi-action commands can break with certain parameters. To avoid this, parameters are split between _partial_ and _full_ actions. Partial and full action commands refer to how the command parameters should be laid out, when using multi-action parameters. 

**Note:** When talking about multi-action commands, data is split into _elements_: `.mute u:Salt001 r:Element1;Element2` 

#### Full-action commands
In a full-action command, the number of elements in a parameter must be equal to either 1, or the number of elements in a required parameter. 

#### Partial-action commands
In a partial-action command, the number of elements in a parameter can be equal to any amount, but if the amount of elements is equal to the number of elements in all other parameters, the program then supports switching from disjunctive operation to successive operation. 

### Disjunctive and Successive commands ([top](#))
#### Disjunctive commands
In a disjunctive command, the effects of optional parameters are applied to each conditional parameter. 

<table>
<tbody>
<tr>
<td><br />Parameter</td>
<td>u:UID</td>
<td>r:Reason</td>
<td>d:Duration</td>
<td>&nbsp;vc:VoiceChannel</td>
</tr>
<tr>
<td rowspan="2">Element</td>
<td>&nbsp;Salt001</td>
<td>Spamming&nbsp;</td>
<td>&nbsp;1d</td>
<td>&nbsp;General</td>
</tr>
<tr>
<td>Salt002&nbsp;</td>
<td>Annoying&nbsp;</td>
<td>&nbsp;null</td>
<td>null&nbsp;</td>
</tr>
</tbody>
</table>

In the example of the `mute` command, _null_ elements represent a lack of a specified value. In the example, both _Salt001_ and _Salt002_ would be muted for two reasons, for 1 day, in the _General_ VoiceChannel. 

#### Successive commands

In the example above, the command would also work as a successive command, but would function differently. If the command was ran successively, _Salt001_ would be muted for Spamming, for 1 day, in the _General_ VoiceChannel, whilst Salt002 would be muted for being annoying, for indefinite length, in all VoiceChannels. 

This functions, because of how the data is inputted. By default, commands attempt to operate in a disjunctive method, but can be set to successive mode by appending the `--succ` extension at the end of the command. To perform the example multi-action mute command in successive mode:

`.mute Salt001;Salt002 r:Spamming;Annoying d:1d; vc:General; --succ`

As can be seen, the table shows `null` values, which aren't written in the command itself. In a command, null values are written mid-parameter as two semicolons (`;;`). At the end of the parameter, a single semicolon (`;`) can be used. This functions, because the semicolon instructs the program to search for information directly after the semicolon. If no data is specified, a null value is used instead. 

---

<table>
<tbody>
<tr>
<td>Command</td>
<td>Parameters</td>
<td>Data description</td>
<td>Required?</td>
<td>Supports multi-action?</td>
<td>Default value</td>
</tr>
<tr>
<td rowspan="4">mute</td>
<td><br /><br />u:UID<br /><br /></td>
<td>The username or ID of a user</td>
<td>Yes</td>
<td>Yes</td>
<td>N/A</td>
</tr>
<tr>
<td>r:Reason</td>
<td>The reason for the mute</td>
<td>No</td>
<td>Yes</td>
<td>None</td>
</tr>
<tr>
<td>d:Duration</td>
<td>The length the user is muted for</td>
<td>No</td>
<td>Yes</td>
<td>Indefinite duration</td>
</tr>
<tr>
<td>vc:VoiceChannel</td>
<td>The VoiceChannel to mute the user in</td>
<td>No</td>
<td>Yes</td>
<td>The VoiceChannel of the command executor. If not, the VoiceChannel of the user being muted. If not, the first VoiceChannel from the guild</td>
</tr>
</tbody>
</table>
### Cross-guild commands ([top](#))