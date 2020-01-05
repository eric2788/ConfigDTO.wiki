To create a custom ConfigurationSerializable object, first the object need to have two methods: 

- serialize(Map<String, Object>) 
- static deserialize(Map<String, Object>)

with these two, the api will know how to handle them.

Therefore, the first you need to do is to create a class which implements ConfigurationSerializable

```java
public class Rectangle implements ConfigurationSerializable {

    private double area;
    private double perimeter;
    private double length;
    private double width;

    public Rectangle(double length, double width){
        this.length = length;
        this.width = width;
        this.area = length * width;
        this.perimeter = (length + width) * 2;
    }

    public double getArea() {
        return area;
    }

    public double getPerimeter() {
        return perimeter;
    }

    @Override
    public Map<String, Object> serialize() {
        return Map.of("length", length, "width", width);
    }
    
    public static Rectangle deserialize(Map<String, Object> map){ // don't forget to add this static method !!
        double length = (Double)map.get("length");
        double width = (Double)map.get("width");
        return new Rectangle(length, width);
    }

    @Override
    public String toString() {
        return "Rectangle{" +
                "area=" + area +
                ", perimeter=" + perimeter +
                ", length=" + length +
                ", width=" + width +
                '}';
    }
}
```

config class:

```java
@Resource(locate = "config.yml")
public class Config extends ConfigFile {
    public String name;
    public Rectangle rectangle;
}
```

Here's our Main Class

```java
public class TestFunction extends JavaPlugin {

    private ConfigManager manager;
    private Config cf;
    @Override
    public void onEnable() {
        ConfigurationSerialization.registerClass(Rectangle.class); // remember to do this before registering config !!
        ConfigFactory factory = ConfigDTO.Api.getFactory(this); // get config factory with this plugin instance
        manager = factory.register(Config.class).dump(); // register the config object
        cf = manager.getConfig(Config.class); // get the instance of config class
        Rectangle rec = cf.rectangle;
        if (rec == null) return;
        getLogger().warning(rec.toString());
    }



    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length < 1) return false;
        switch (args[0].toLowerCase()) {
            case "change":
                cf.name = "rectangle";
                cf.rectangle = new Rectangle(44, 44); // save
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

save Result

![result](https://i.gyazo.com/f78fbc626b94310eed2a3844dd05cb31.gif)

## Result of access data

![result2](https://media.discordapp.net/attachments/415882741092057088/663386570111320066/unknown.png)
