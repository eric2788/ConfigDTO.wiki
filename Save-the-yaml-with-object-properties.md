Saving is simple. When you get the object of the config class, you can use save() to save all of the data.

**Remember, create a new instance of the config class manually will not work.**

```java
public class TestFunction extends JavaPlugin {

    private Config cf;
    private ConfigManager manager;

    @Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        manager = factory.register(Config.class).dump(); // register the config object
        cf = manager.getConfig(Config.class); // get the instance of config class
    }


    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length < 1) return false;
        switch (args[0].toLowerCase()) {
            case "change":
                ItemStack stack = new ItemStack(Material.STONE);
                stack.setAmount(10);
                ItemMeta meta = stack.getItemMeta();
                if (meta != null) {
                    meta.setDisplayName("changed");
                    meta.setLore(List.of("one changed", "two changed", "three changed"));
                    stack.setItemMeta(meta);
                }
                cf.stacks.put("two", stack);
                cf.name = "hey man";
                cf.color = ChatColor.RED;
                cf.age = 20;
                cf.weight = 99.4;
                cf.save();
                sender.sendMessage("Something edited!!");
                return true;
            case "reload":
                manager.reload(Config.class);
                cf = manager.getConfig(Config.class);
                sender.sendMessage("reloaded");
                sender.sendMessage("latest config.class is " + cf.toString());
                return true;
            default:
                return false;
        }
    }
}

```

Here's the result

![result](https://i.gyazo.com/c9263c4ca6965e21b88d07f546841487.gif)

## Reload config

```java
manager.reload(Config.class); // reload the config to cache
cf = manager.getConfig(Config.class); // get the latest config to instance
```
