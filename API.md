uSkyBlock has an API

To use it, simply drop the api-jar to the classpath of your own plugin, and write some code along these lines:

```java
uSkyBlockAPI usb = Bukkit.getPluginManager().getPlugin("uSkyBlock");
if (usb != null && usb.isEnabled()) {
  player.sendMessage(String.format(
    "\u00a79Your island score is \u00a74%5.2f!", 
    usb.getIslandLevel(player)
  ));
}
```