This component simplifies the management of commands with sub-commands and aliases.

<table>
<tr><td><strong>Documentation</strong></td><td><a href="http://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/configuration/package-summary.html">JavaDoc</a></td></tr>
<tr><td><strong>Loader class</strong><br /><small>(for <code>loadComponents</code>)</small></td><td><em>See below</em></td></tr>
</table>

# The concept

The old way to manage configuration is pretty annoying. You have to access the main plugin class everytime, the data types are limited, the configuration paths are hard-coded...

Using zLib, you transform this...
```java
final Achievement achievement;
try
{
    achievement = Achievement.valueOf(MainPluginClass.getInstance().getConfig().getString("my_section.achievement", "OPEN_INVENTORY");
}
catch (IllegalArgumentException e)
{
    achievement = Achievement.OPEN_INVENTORY;
    MainPluginClass.getInstance().getLogger().warning("Invalid achievement set in config; using default value.");
}
```
...into this:
```java
final Achievement achievement = Config.MY_SECTION.ACHIEVEMENT.get();
```

Better, eh?

# Writing the configuration class

Behind the scenes, there is a class storing the configuration scheme.  
Here is the only small inconvenient of this configuration management: you have to duplicate the config in both the `config.yml` file and this class. But it's a small task, plus a tool exist to generate the configuration class from the `config.yml` (we'll talk about this later).

You'll have to write a class extending the [`Configuration`](https://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/configuration/Configuration.html) class. Let's call this class `Config`.

```java
import fr.zcraft.zlib.components.configuration.Configuration;

public final class Config extends Configuration
{

}
```

Then you add the configuration entries. The idea is to add a public and static field per entry, the data type being a [`ConfigurationItem<?>`](https://jenkins.carrade.eu/job/zLib/javadoc/index.html?fr/zcraft/zlib/components/configuration/ConfigurationItem.html).

```java
import fr.zcraft.zlib.components.configuration.Configuration;
import fr.zcraft.zlib.components.configuration.ConfigurationItem;

// I highly recommend to import this statically
import static fr.zcraft.zlib.components.configuration.ConfigurationItem.item;

public final class Config extends Configuration
{
    public static ConfigurationItem<String> MY_CONFIG = item("my_config", "default value");
}
```