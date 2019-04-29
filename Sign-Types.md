## [Trade]

<details>
<summary>Expand for information</summary>

### Description
This is the *normal* TradeSign:
* The first line of the sign is constant, and contains the text ``§2[Trade]``, where "§2" stands for the dark green colour. * When the player does not spell it this way, the input will be replaced by that sample.
* The second and third lines contain the details concerning the transaction, the second line being the item that will pass from the chest to the player and the third one the item used as "currency". The screenshots below will show the exact usage.
* As of version 1.5, the last line of the sign no longer hasto contain the name of the owner. Older signs are still supported as backwards compatibility is a key feature of 1.5 & 1.6. Read the [1.5 Release notes](https://github.com/SparklingComet/TradeShop/wiki/1.5-Release-notes) for more information.
### Permission
* All permissions may be found on the [Permissions](Permissions) page.
### Screenshots
*Coming soon.*
### Related Config Settings
* `tradeshop.header:` 
  - Default: Trade
  - Change this to what you want the header of a 'Trade' shop sign to be
* `tradeshop.allow-explode:` 
  - Default: false
  - Change to true to allow the sign to be destroyed by explosions

</details>

## [iTrade]

<details>
<summary>Expand for information</summary>

### Description
This shop is very similar to the [Trade](#trade) sign, except that:
* the header has the constant value of ``§2[Trade]``, where "§2" stands for the dark green colour,
* the permission used to create the sign is not ``tradeshop.create`` like for the Trade sign, but ``tradeshop.create.infinite`` as the ***i*** of ``[iTrade]`` stands for ***infinite***.
### Permission
* All permissions may be found on the [Permissions](Permissions) page.
### Screenshots
*Coming soon.*
### Related Config Settings
* `tradeshop.header:` 
  - Default: iTrade
  - Change this to what you want the header of a 'iTrade' shop sign to be
* `tradeshop.allow-explode:` 
  - Default: false
  - Change to true to allow the sign to be destroyed by explosions
* `itradeshop.owner:`
  - Default: Server Shop
  - Change this to what you want the shop to show as its Owner

</details>

## [BiTrade]

<details>
<summary>Expand for information</summary>

### Description
* This sign is remarkably different from the other two. When right clicked, it behaves exactly as the [Trade](#trade) sign, but when the player ***left clicks***, the trade is reversed, aka the item in the 2nd line is taken out of the player's inventory and the item which was used as currency during the regular" transaction is the item that is given to the player.
* Currently, there is no way to create admin (*infinite*, aka ***i-***) shops that support this kind of trade.
### Permission
* All permissions may be found on the [Permissions](Permissions) page.
### Screenshots
*Coming soon.*
### Related Config Settings
* `bitradeshop.header:` 
  - Default: Trade
  - Change this to what you want the header of a 'BiTrade' shop sign to be
* `bitradeshop.allow-explode:` 
  - Default: false
  - Change to true to allow the sign to be destroyed by explosions

</details>