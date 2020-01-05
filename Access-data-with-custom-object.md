Here's your yaml:

```yaml
name: "John Steven"
family:
  - "Eric"
  - "Tomas"
  - "Mary"
age: 19
weight: 44.3
box:
  name: "Box"
  weight: 99.5
  content:
    - "pencil"
    - "gun"
```

Create a new class to represent the config section "box":

```java
public class Box {
    public String name;
    public double weight;
    public List<String> content;

    @Override
    public String toString() {
        return "Box{" +
                "name='" + name + '\'' +
                ", weight=" + weight +
                ", content=" + content +
                '}';
    }
}
```

finally add the property box into your config class:

```java
@Resource(locate = "config.yml")
public class Config extends ConfigFile {

    public String name;
    public List<String> family;
    public int age;
    public double weight;
    public Box box; // represent box section

    @Override
    public String toString() {
        return "Config{" +
                "name='" + name + '\'' +
                ", family=" + family +
                ", age=" + age +
                ", weight=" + weight +
                ", box=" + box +
                '}';
    }
}
```

In your onEnable():

```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Config.class).dump(); // register the config object
        Config cf = manager.getConfig(Config.class); // get the instance of config class
        getLogger().info("Box: "+cf.box.toString()); //verbose
    }
```

Here's the result

![result](https://media.discordapp.net/attachments/415882741092057088/663316783620423680/unknown.png)

### Custom Object with Collection

Now here what's your Yaml became
```yaml
name: "John Steven"
family:
  - "Eric"
  - "Tomas"
  - "Mary"
age: 19
weight: 44.3
boxes:
  one:
    name: "Box 1."
    weight: 99.5
    content:
      - "pencil"
      - "gun"
  two:
    name: "Box 2."
    weight: 66.5
    content:
      - "cloth"
      - "paper"
  three:
    name: "Box 3."
    weight: 91.5
    content:
      - "phone"
      - "laptop"
```

The property inside the box unchanged, so no need to modify the Box class.

Now, go to the config class and add the corresponding property:

```java
@Resource(locate = "config.yml")
public class Config extends ConfigFile {

    public String name;
    public List<String> family;
    public int age;
    public double weight;
    public Map<String, Box> boxes; // represent box section

    @Override
    public String toString() {
        return "Config{" +
                "name='" + name + '\'' +
                ", family=" + family +
                ", age=" + age +
                ", weight=" + weight +
                ", boxes=" + boxes +
                '}';
    }
}
```

In your onEnable():

```java
@Override
    public void onEnable() {
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        ConfigManager manager = factory.register(Config.class).dump(); // register the config object
        Config cf = manager.getConfig(Config.class); // get the instance of config class
        getLogger().info("Box 1: "+cf.boxes.get("one").toString());
        getLogger().info("Box 2: "+cf.boxes.get("two").toString());
        getLogger().info("Box 3: "+cf.boxes.get("three").toString());
        getLogger().info("Boxes: "+cf.boxes.toString());
    }
```

Here's the result

![result2](https://media.discordapp.net/attachments/415882741092057088/663318304517128202/unknown.png?width=1442&height=81)