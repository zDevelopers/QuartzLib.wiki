This component simplifies the management of commands with sub-commands and aliases.

<table>
<tr><td><strong>Documentation</strong></td><td><a href="http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/commands/package-summary.html">JavaDoc</a></td></tr>
<tr><td><strong>Loader class</strong><br /><small>(for <code>loadComponents</code>)</small></td><td><a href="http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/commands/Commands.html"><code>fr.zcraft.zlib.components.commands.Commands</code></a></td></tr>
</table>
  
 

## Writing commands

Each sub-command of a command is a class [extending `Command`](http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/commands/Command.html), with a [`@CommandInfo`](http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/commands/CommandInfo.html) annotation to describe the command (name, parameters help, aliases).

In the `Command` sub-class, you have to override the `run()` (and optionally `complete()`) methods, respectively to execute the command and to auto-complete it.

```java
package fr.zcraft.ztoaster.commands;

import fr.zcraft.zlib.components.commands.Command;
import fr.zcraft.zlib.components.commands.CommandException;
import fr.zcraft.zlib.components.commands.CommandInfo;

@CommandInfo(name = "awesomeness")
public class AwesomeCommand extends Command
{
    @Override
    protected void run() throws CommandException
    {
        // Your awesome command here
        sender.sendMessage(ChatColor.GOLD + "Such awesomeness");
        sender.sendMessage(ChatColor.GREEN + "Very grassy");
        sender.sendMessage(ChatColor.GRAY + "Wow.");
    }
}
```

Alongside, a few methods are available to easily retrieve and parse parameters, or to send answers. All the attributes (like `sender` in the example code above) and methods are described in the [documentation of the `Command` class](http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/commands/Command.html).

Errors are managed with exceptions: if something bad happens, throw a [`CommandException`](http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/commands/CommandException.html) with the good [reason](http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/commands/CommandException.Reason.html). Methods are here to do that for you, too.

Method|Description
------|------------
`error(String message)`|To be called if something bad happens.
`throwInvalidArgument(String reason) `|To be called if an argument is invalid (explain why with `reason`).
`playerSender()`|Returns the sender casted to `Player` or throws a `CommandException` with the reason `COMMANDSENDER_EXPECTED_PLAYER`.
`getBooleanParameter(int index)`<br />`getDoubleParameter(int index) `<br />`getFloatParameter(int index)`<br />`getIntegerParameter(int index)`<br />`getLongParameter(int index)`<br />`getEnumParameter(int index, Class<T> enumType)` |Returns the parameter at the given index casted to the required type, and throws a `CommandException` with the reason `INVALID_PARAMETERS` if it's not possible.  
 

## Registering commands

When the subcommands are ready, you'll have to register them like this.
```java
// "toaster" is the name of the root command: /toaster ...
Commands.register("toaster", AwesomeCommand.class, AnotherCommand.class);
```  
 

## Writing documentation

This component auto-generates the user documentation of the commands, through a description when the command is executed without subcommand and an auto-generated `help` subcommand.

This said, the documentation does not comes from no-where: the help texts are wrote in a `help` subdirectory of your `resources` directory (next to the `plugin.yml` file).