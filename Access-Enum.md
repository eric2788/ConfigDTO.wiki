Access an enum is simple, just does what you do on basic data access.

Here's your Yaml:

```yaml
name: "John Steven"
family:
  - "Eric"
  - "Tomas"
  - "Mary"
age: 19
weight: 44.3
color: AQUA
material: APPLE
```
Your Config class: 

```java
@Resource(locate = "config.yml")
public class Config extends ConfigFile {

    public String name;
    public List<String> family;
    public int age;
    public double weight;
    public ChatColor color; // org.bukkit.Color enum class
    public Material material; // org.bukkit.Material enum class

    @Override
    public String toString() {
        return "Config{" +
                "name='" + name + '\'' +
                ", family=" + family +
                ", age=" + age +
                ", weight=" + weight +
                ", color=" + color +
                ", material=" + material +
                '}';
    }
}
```

in your onEnable():

```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Config.class).dump(); // register the config object
        Config cf = manager.getConfig(Config.class); // get the instance of config class
        String name = cf.name;
        ChatColor color = cf.color;
        Material food = cf.material;
        ConsoleCommandSender sender = getServer().getConsoleSender();
        sender.sendMessage(name + " loves to eat " + color + food);
    }
```

Here's the result

![result](https://media.discordapp.net/attachments/415882741092057088/663320718238285834/unknown.png)

### Access Enum with Collections

Here's the Yaml
```yaml
name: "John Steven"
family:
  - "Eric"
  - "Tomas"
  - "Mary"
age: 19
weight: 44.3
colors:
  - AQUA
  - RED
  - YELLOW
  - GREEN
```

Here's your config class (just change it to List)

```java
@Resource(locate = "config.yml")
public class Config extends ConfigFile {

    public String name;
    public List<String> family;
    public int age;
    public double weight;
    public List<ChatColor> colors; // org.bukkit.Color enum class with List

    @Override
    public String toString() {
        return "Config{" +
                "name='" + name + '\'' +
                ", family=" + family +
                ", age=" + age +
                ", weight=" + weight +
                ", colors=" + colors +
                '}';
    }
}
```

in onEnable():

```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Config.class).dump(); // register the config object
        Config cf = manager.getConfig(Config.class); // get the instance of config class
        ConsoleCommandSender sender = getServer().getConsoleSender();
        cf.colors.forEach(s->sender.sendMessage("I am color "+s.toString()+s.name()));
    }
```

Here's the result

![result2](https://media.discordapp.net/attachments/415882741092057088/663321909362163712/unknown.png)

