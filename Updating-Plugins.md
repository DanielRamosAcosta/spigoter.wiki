# Updating Plugins

    spiogter update

This command downloads all the plugins listed in `plugins.yml` and places them in the configured plugin directory.

Options for plugins:

`type`:
* Possible values:
  * `curse`: The plugin is hosted in Curse
  * `devbukkit`: The plugin is hosted in devBukkit
  * `spigot`: The plugin is hosted in SpigotMC

`url`: The url of the plugin location

Example file:
```yaml
Authme:
  type: curse
  url: "http://mods.curse.com/bukkit-plugins/minecraft/authme-reloaded"
ChopTree:
  type: spigot
  url: "https://www.spigotmc.org/resources/choptree.2046/"
Dynmap:
  type: devbukkit
  url: "http://dev.bukkit.org/bukkit-plugins/dynmap/"
```
