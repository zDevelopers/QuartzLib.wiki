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
    achievement = Achievement.valueOf(MainPluginClass.get().getConfig().getString("my_section.achievement", "OPEN_INVENTORY");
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