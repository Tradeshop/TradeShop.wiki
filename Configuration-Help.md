# config.yml
```yaml
# Should we check for updates when the server starts
check-updates: true

# Inventories to allow for shops. Allowed blocks are:
# Chest, Trapped_Chest, Dropper, Hopper, Dispenser, Shulker
allowed-shops:
- CHEST
- TRAPPED_CHEST
- SHULKER

# Directions a allowed shop can be from a sign. Allowed directions are:
# Up, Down, North, East, South, West
allowed-directions:
- DOWN
- WEST
- SOUTH
- EAST
- NORTH
- UP

# Name to put on the bottom of iTrade signs
itrade-shop-name: Server Shop

# Should we allow double trades with shift + click
allow-double-trade: true

# Should we allow quadruple trades with shift + jump + click
allow-quad-trade: true

# max distance a player can be from a shop to edit its users
max-edit-distance: 4

# Maximum users a shop can have (Increasing this to much can put significant strain on the server)
max-shop-users: 5

# Material types that cannot be used in trades
illegal-items:
- Bedrock
- Command_Block

# Should custom items bypass illegal items
allow-custom-illegal-items: true

# The next 3 allow you to configure the text used to create a shop
# They all must be different
# [Trade] shop
tradeshop-name: Trade
# [iTrade] shop
itradeshop-name: iTrade
# [BiTrade] shop
bitradeshop-name: BiTrade

# Allow us to connect anonymous metrics so we can see how our plugin is being used to better develop it
allow-metrics: true

```

# messages.yml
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

# Text to display when the shop does not have enough identical items:
shop-full-amount: '&cThe shop does not have &e{AMOUNT} &cof a single type of &e{ITEM}&c!'

# Text to display when the player does not have enough identical items:
full-amount: '&cYou must have &e{AMOUNT} &cof a single type of &e{ITEM}&c!'

# Text to display when the shop does not have enough items:
shop-empty: '&cThis TradeShop does not have &e {AMOUNT1} {ITEM1}&c!'

# Text to display when the shop is to full to recieve the trade:
shop-full: '&cThis TradeShop is full, please contact the owner to get it emptied!'

# Text to display when the players inventory is too full to recieve the trade:
player-full: '&cYour inventory is full, please make room before trading items!'

# Text to display when a player left-clicks a TradeSign:
confirm-trade: '&eTrade &6 {AMOUNT1} {ITEM1} &e for &6 {AMOUNT2} {ITEM2} &e?'

# Text to display when a player uses the /item command
held-item: "\n&6You are currently holding: \n&2Material: &e{MATERIAL}\n&2ID Number:\
  \ &e{ID}\n&2Durability: &e{DURABILITY}\n&2Amount: &e{AMOUNT}\n&6You do not need\
  \ to use the durability if it is 0\n&6Put this on your TradeShop sign: \n&e{AMOUNT}\
  \ {MATERIAL}:{DURABILITY} \n&e{AMOUNT} {ID}:{DURABILITY}"

# Text to display when the player is not holding anything
held-empty: '&eYou are currently holding nothing.'

# Text to display when console tries to use a player only command
player-only-command: '&eThis command is only available to players.'

# Text to display when a shop is missing its chest
missing-shop: '&cThere is not currently a shop here, please tell the owner or come
  back later!'

# Text to display when a player is too far from a shop
no-sighted-shop: '&cNo shop in range!'

# Text to display when shop users have been updated successfully
updated-shop-members: '&aShop owners and members have been updated!'

# Text to display when shop users could not be updated
unsuccessful-shop-members: '&aThat player is either already on the shop, or you have
  reached the maximum number of users!'

# Text to display when players use the who command
who-message: |-
  &6Shop users are:
  &2Owners: &e{OWNERS}
  &2Members: &e{MEMBERS}

# Text to display when a player tries to buy form a shop in which they are a user
self-owned: '&cYou cannot buy from a shop in which you are a user.'

# Text to display when a player tries to create a sign by a shop that is owned by someone else
not-owner: '&cYou cannot create a sign for a shop that you do not own.'

# Text to display when a shop failed creation due to an illegal item 
illegal-item: '&cYou cannot use one or more of those items in shops.'

# Text to display when a shop sign failed creation due to missing an item
missing-item: '&cYour sign is missing an item for trade.'

# Text to display when a shop sign failed creation due to missing necessary information
missing-info: '&cYour sign is missing necessary information.'

# Text to display when a shop sign failed creation due to missing an amount for each item
amount-not-num: '&cYou should have an amount before each item.'

# Text to display when a shop could not be traded with due to improper formatting
buy-failed-sign: '&cThis shop sign does not seem to be formatted correctly, please
  notify the owner.'
```

# customitems.yml
```yaml
#
#
# Be very careful when editing this file, improper changes could cause errors!!
#
#
Key:
  type: TRIPWIRE_HOOK
  meta:
    ==: ItemMeta
    meta-type: UNSPECIFIC
    display-name: Key
    lore:
    - '&aThe key to your dreams.'

```