The plugins commands have been separated into 4 sections, you can click on the section headers for more info on each command in that section.

`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

## [Shop user management commands](User-Management-Commands)

| Command     | Aliases                     | Usage                            | Versions | Permission |
|-------------|-----------------------------|----------------------------------|----------|------------|
| Add Manager | N/A                         | /TradeShop addManager `<player>` | 2.0.0+   | N/A        |
| Add Member  | N/A                         | /TradeShop addMember `<player>`  | 2.0.0+   | N/A        |
| Remove User | removeManager, removeMember | /TradeShop removeUser `<player>` | 2.0.0+   | N/A        |
| Who         | N/A                         | /TradeShop who                   | 2.0.0+   | Info       |

## [Shop item management commands](Item-Management-Commands)

| Command        | Aliases          | Usage                                         | Versions | Permission |
|----------------|------------------|-----------------------------------------------|----------|------------|
| Add Cost       | N/A              | /TradeShop addCost `[amount]` `[material]`    | 2.0.0+   | N/A        |
| Add Product    | N/A              | /TradeShop addProduct `[amount]` `[material]` | 2.0.0+   | N/A        |
| List Cost      | N/A              | /TradeShop listCost                           | 2.1.0+   | N/A        |
| List Product   | N/A              | /TradeShop listProduct                        | 2.1.0+   | N/A        |
| Remove Cost    | delCost          | /TradeShop removeCost `<number>`              | 2.1.0+   | N/A        |
| Remove Product | delProduct       | /TradeShop removeProduct `<number>`           | 2.1.0+   | N/A        |
| Set Cost       | N/A              | /TradeShop setCost `[amount]` `[material]`    | 2.1.0+   | N/A        |
| Set Product    | N/A              | /TradeShop setProduct `[amount]` `[material]` | 2.1.0+   | N/A        |
| What           | peek, shop, view | /TradeShop what                               | 2.0.0+   | Info       |

## [Other](Other-Commands)

| Command | Aliases             | Usage                       | Versions | Permission |
|---------|---------------------|-----------------------------|----------|------------|
| Bugs    | bug                 | /TradeShop bugs             | 2.0.0+   | N/A        |
| Help    | ?                   | /TradeShop help `[command]` | 2.0.0+   | Help       |
| Reload  | N/A                 | /TradeShop reload           | 2.0.0+   | Admin      |
| Setup   | start, create, make | /TradeShop setup            | 2.0.0+   | Help       |

## [Other shop management commands](Other-Shop-Commands)

| Command | Aliases        | Usage                       | Versions | Permission |
|---------|----------------|-----------------------------|----------|------------|
| Close   | N/A            | /TradeShop close            | 2.0.0+   | N/A        |
| Multi   | multiply, many | /TradeShop multi `<amount>` | 2.1.0+   | N/A        |
| Open    | N/A            | /TradeShop open             | 2.0.0+   | N/A        |
| Switch  | N/A            | /TradeShop switch           | 2.0.0+   | Edit       |