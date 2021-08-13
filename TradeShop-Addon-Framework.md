[![](https://jitpack.io/v/Tradeshop/TradeShop.svg)](https://jitpack.io/#Tradeshop/TradeShop)

The TradeShop Addon Framework (TSAF) makes it possible to hook into the TradeShop plugin, and develop extra features, commands and shop types, and powers all of our [official addons](https://tradeshop.github.io/addons.html).

To use it, you simply add it to your project using Maven (see below), and consult the [api docs](https://tradeshop.github.io/docs/) for the full documentation.

## Setup
To use the TSAF in your project you can handle Maven or Gradle dependencies like so:

**Step 1.** Add the JitPack repository to your build file
```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>
```

**Step 2.** Add the dependency
```xml
<dependencies>
	<dependency>
	    <groupId>com.github.Tradeshop</groupId>
	    <artifactId>TradeShop</artifactId>
	    <version>Tag</version>
	</dependency>
</dependencies>
```

## Warning
At this point you are able to access all classes of the TradeShop plugin. However, it is highly recommended that you **do not use any of them**. Instead, setup listeners so that you can catch the plugin's events as they are fired. You can read live javadocs for the classes belonging to the framework [here](https://tradeshop.github.io/docs/). You can also see a very short example on how to use the plugin on the [wiki](https://github.com/Tradeshop/TradeShop/wiki/TradeShop-Addon-Framework).

## Example
Here is a small example on how to use it to create a little utility that tells administrators when somebody uses a shop to trade some items:

```java

@EventHandler
public void onTrade(SuccessfulTradeEvent e) {
    Location loc = e.getClickedBlock().getLocation();
    Bukkit.broadcast(ChatColor.translateAlternateColorCodes('&',
                        String.format("&c%s &6just traded items from &c%s&6's shop at &7%d %d %d&6",
                                       e.getPlayer().getName(), e.getShop().getOwner().getName(), loc.getX(), loc.getY(), loc.getZ())),
                    "tradeshop.admin");
}
```

Since the class `SuccessfulTradeEvent` represents a custom Bukkit event, you have to register the class containing the above listeners just like any normal event listener.

## Official addons

A curated list of addons officially maintained and supported by the TradeShop Dev Team can be found [here](https://tradeshop.github.io/addons.html).