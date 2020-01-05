To access a ConfigurationSerializable object, make sure the object you want to access has extended ConfigurationSerializable.

Here's the yaml
```
# this is the yaml format inbuilt from the Location class
location:
  world: world
  x: 20.0
  y: 55.0
  z: 99.0
  pitch: 33.0
  yaw: 11.0
# this is the yaml format inbuilt from the ItemStack class
stack:
  v: 1976
  type: STONE
  amount: 10
  meta:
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

