Example Yaml

```yaml
prefix: "&ePrefix//"

warning: "&cthis is a warning"

error: "&4this is an error"

info: "&ethis is an info"
```

If you want to use as Message Config, usually you don't need to declare any properties to access them.

**If you access them with properties, their color will not be translated.**

```java
@Resource(locate = "lang.yml")
@Prefix(path = "prefix") //declare the prefix path
public class Lang extends MessageFile {
 //can be empty
}
```

onEnable():

```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Lang.class).dump(); // register the config object
        Lang lang = manager.getConfig(Lang.class); // get the instance of config class
        ConsoleCommandSender sender = getServer().getConsoleSender();
        sender.sendMessage(lang.get("info")); // message with prefix
        sender.sendMessage(lang.get("warning")); 
        sender.sendMessage(lang.getPrefix()); // prefix
        sender.sendMessage(lang.getPure("error")); //message without prefix
    }
```




However, if your config class does not contain the property that you have written on Yaml, it will show a warning. You can just ignore it.

Result:

![result](https://media.discordapp.net/attachments/415882741092057088/663372423764246529/unknown.png)
