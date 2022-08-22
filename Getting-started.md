For the main class of your spigot project, you will need to do some reconfiguring

1. Ensure your main class extends NeoUtils

2. Ensure you replace your onEnable and onDisable with the onPluginEnable and onPluginDisable


```java
public final class main extends NeoUtils {
@Override    
    public void onPluginEnable() {
        // On plugin startup
    }
@Override
    public void onPluginDisable() {
        // Plugin shutdown logic
    }
}