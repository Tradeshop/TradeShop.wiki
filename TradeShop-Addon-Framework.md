[![](https://jitpack.io/v/Tradeshop/TradeShop.svg)](https://jitpack.io/#Tradeshop/TradeShop)

The TradeShop Addon Framework (TSAF) makes it possible to hook into the TradeShop plugin, and develop extra features, commands and shop types, and powers all of our [official addons](https://tradeshop.github.io/addons.html).

To use it, you simply add it to your project using Maven ([how-to](https://tradeshop.github.io/tsaf.html)), and consult the [api docs](https://tradeshop.github.io/docs/) for the full documentation.

Here is a small example on how to use it to create a little utility that tells administrators when somebody uses a shop to trade some items:

```java

@EventHandler
public void onTrade(SuccessfulTradeEvent e) {
    Location loc = e.getClickedBlock().getLocation();
    Bukkit.broadcast(ChatColor.translateAlternateColorCodes('&',
                        String.format("&c%s %6just traded items from %s's shop at %d %d %d",
                                       e.getPlayer(), e.getShop().getOwner().getName(), loc.getX(), loc.getY(), loc.getZ())),
                    "tradeshop.admin");
}
```

Since the class `SuccessfulTradeEvent` represents a custom Bukkit event, you have to register the class containing the above listeners just like any normal event listener.