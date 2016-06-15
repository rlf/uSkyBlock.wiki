![uSkyblock-Revived](http://i.imgur.com/JbSV18m.png)

How to manually build a uSkyBlock jar-file (release).

# Requirements
* Java Development Kit 7 (aka SDK)
* Maven 2
* Git 1.9
* Gettext (https://www.gnu.org/software/gettext/)
* A recent locally installed version of Bukkit 1.8 (to your $HOME/.m2 folder)
    * or a local revision of the Spigot build (see http://www.spigotmc.org/threads/bukkit-craftbukkit-spigot-1-8.36598/)

## Configure Environment and Run Maven
Note: If you are using the same environment, as the one you used to build Spigot, everything should simply compile,
since all dependencies are already in your local maven repository.

1. Run `mvn install` in the uSkyBlock folder
2. `target/uSkyBlock.jar` - plugin, ready for installation in Spigot/Bukkit
3. `target/uSkyBlock-api.jar` - jar-file of the API only, only requirement for integrating against USB.
