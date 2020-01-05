To access a ConfigurationSerializable object, make sure the object you want to access has extended ConfigurationSerializable.

Here's the yaml

```yaml
# this is the yaml format inbuilt from the Location class
location:
  ==: org.bukkit.Location
  world: world
  x: 20.0
  y: 55.0
  z: 99.0
  pitch: 33.0
  yaw: 11.0
# this is the yaml format inbuilt from the ItemStack class
stack:
  ==: org.bukkit.inventory.ItemStack
  v: 1976
  type: STONE
  amount: 10
  meta:
    ==: ItemMeta
    meta-type: UNSPECIFIC
    display-name: test
    lore:
    - one
    - two
    - three
```

the config class does nothing special, just declare the corresponding properties

```java
@Resource(locate = "config.yml")
public class Config extends ConfigFile {
    public ItemStack stack;
    public Location location;
}
```

on Enable():

```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Config.class).dump(); // register the config object
        Config cf = manager.getConfig(Config.class); // get the instance of config class
        Location loc = cf.location;
        getLogger().warning(loc.toString());
        ItemStack stack = cf.stack;
        getLogger().warning(stack.toString());
        ItemMeta meta = stack.getItemMeta();
        getLogger().warning("display name: "+meta.getDisplayName());
        getLogger().warning("lore: "+meta.getLore());
    }
```

and the result:
![result](https://media.discordapp.net/attachments/415882741092057088/663358475526471692/unknown.png?width=764&height=88)

How about ConfigurationSerializable with Collections ?

of course!

```yaml
stacks:
    one:
      ==: org.bukkit.inventory.ItemStack
      v: 1976
      type: STONE
      amount: 10
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: test
        lore:
        - one
        - two
        - three
    two:
      ==: org.bukkit.inventory.ItemStack
      v: 1976
      type: APPLE
      amount: 10
      meta:
        ==: ItemMeta
        meta-type: UNSPECIFIC
        display-name: "test two"
        lore:
        - hello
        - world
        - three
```

```java
@Resource(locate = "config.yml")
public class Config extends ConfigFile {
    public Map<String, ItemStack> stacks;
}
```

```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Config.class).dump(); // register the config object
        cf = manager.getConfig(Config.class); // get the instance of config class
        cf.stacks.forEach((s, item) -> getLogger().warning(s+": "+item.toString()));
    }
```

Result:

![result2](https://media.discordapp.net/attachments/415882741092057088/663359711340527636/unknown.png)



