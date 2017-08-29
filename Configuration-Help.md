# ``config.yml``
*Added in 1.6* (Not yet released!)

# ``messages.yml``
```yaml
# Text to display when invalid arguments are submitted through the "/tradeshop" command:
invalid-arguments: '&eTry &6/tradeshop help &eto display help!'

# Text to display when a player attempts to run administrator commands:
no-command-permission: '&aYou do not have permission to execute this command'

# Text to display on "/tradeshop setup":
setup-help: "\n&2Setting up a TradeShop is easy! Just make sure to follow these steps:\n\
  \ \nStep 1: &ePlace down a chest.\n&2Step 2: &ePlace a sign on top of the chest.\n\
  &2Step 3: &eWrite the following on the sign\n&6[Trade]\n<amount> <item_you_sell>\n\
  <amount> <item_you_buy>\n&6&oEmpty line\n"

# Text to display when a player attempts to setup a shoptype they are not allowed to create:
no-ts-create-permission: '&cYou don''t have permission to create TradeShops!'

# Text to display when a player attempts to place a sign without placing the chest first:
no-chest: '&cYou need to put a chest under the sign!'

# Text to display when the sign is wrongly formatted:
invalid-sign: '&cInvalid sign format!'

# Text to display when a player attempts to destroy a shop they do not own:
no-ts-destroy: '&cYou may not destroy that TradeShop'

# Text to display when a player successfully creates a TradeShop:
successful-setup: '&aYou have sucessfully setup a TradeShop!'

# Text to display when a player attempts to open a shop they do not own nor have been granted access to (1.6):
no-ts-open: '&cThat TradeShop does not belong to you'

# Text to display when a player places a TradeSign above an empty chest:
empty-ts-on-setup: '&cTradeShop empty, please remember to fill it!'

# Text to display upon a successful trade:
on-trade: '&aYou have traded your&e {AMOUNT2} {ITEM2} &a for &e {AMOUNT1} {ITEM1} &awith {SELLER}'

# Text to display when the player does not have enough items:
insufficient-items: '&cYou do not have &e {AMOUNT2} {ITEM2}&c!'

# Text to display when the chest does not have enough items:
shop-empty: '&cThis TradeShop does not have &e {AMOUNT1} {ITEM1}&c!'

# Text to display when a player left-clicks a TradeSign:
confirm-trade: '&eTrade &6 {AMOUNT1} {ITEM1} &e for &6 {AMOUNT2} {ITEM2} &e?'
```