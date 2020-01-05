Here you have this yaml:

```yaml
name: "John Steven"
family:
  - "Eric"
  - "Tomas"
  - "Mary"
age: 19
weight: 44.3
```

To create an object related to config, just create a class and extends ConfigFile

```java
/*
    find the locate inside the resource
    if your destination is not same as locate,
    you can add copyTo = "your/destination"
 */
@Resource(locate = "config.yml")
public class Config extends ConfigFile {

    public String name; //represent the string with path "name"
    public List<String> family; //represent the string list with path "family"
    public int age; //represent the integer with path "age"
    public double weight; //represent the double with path "weight"

    @Override
    public String toString() {
        return "Config{" +
                "name='" + name + '\'' +
                ", family=" + family +
                ", age=" + age +
                ", weight=" + weight +
                '}';
    }
}
```

then, in your onEnable():
```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Config.class).dump(); // register the config object
        Config cf = manager.getConfig(Config.class); // get the instance of config class
        getLogger().info("Config.class -> " + cf.toString()); //verbose
    }
```

Here's the result
![result](https://media.discordapp.net/attachments/415882741092057088/663315689347612682/unknown.png)