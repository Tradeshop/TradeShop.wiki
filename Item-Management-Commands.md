`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

| Command                                                   | Aliases          | Usage                                         | Versions        | Permission   |
|-----------------------------------------------------------|------------------|-----------------------------------------------|-----------------|--------------|
| [Add Cost](Item-Management-Commands#Add-Cost)             | N/A              | /TradeShop addCost `[amount]` `[material]`    | [2.0.0][2.0.0]+ | [N/A][Perm]  |
| [Add Product](Item-Management-Commands#Add-Product)       | N/A              | /TradeShop addProduct `[amount]` `[material]` | [2.0.0][2.0.0]+ | [N/A][Perm]  |
| [List Cost](Item-Management-Commands#List-Cost)           | N/A              | /TradeShop listCost                           | [2.1.0][2.1.0]+ | [N/A][Perm]  |
| [List Product](Item-Management-Commands#List-Product)     | N/A              | /TradeShop listProduct                        | [2.1.0][2.1.0]+ | [N/A][Perm]  |
| [Remove Cost](Item-Management-Commands#Remove-Cost)       | delCost          | /TradeShop removeCost `<number>`              | [2.1.0][2.1.0]+ | [N/A][Perm]  |
| [Remove Product](Item-Management-Commands#Remove-Product) | delProduct       | /TradeShop removeProduct `<number>`           | [2.1.0][2.1.0]+ | [N/A][Perm]  |
| [Set Cost](Item-Management-Commands#Set-Cost)             | N/A              | /TradeShop setCost `[amount]` `[material]`    | [2.1.0][2.1.0]+ | [N/A][Perm]  |
| [Set Product](Item-Management-Commands#Set-Product)       | N/A              | /TradeShop setProduct `[amount]` `[material]` | [2.1.0][2.1.0]+ | [N/A][Perm]  |
| [What](Item-Management-Commands#What)                     | peek, shop, view | /TradeShop what                               | [2.0.0][2.0.0]+ | [Info][Perm] |


### Add Cost

This command allows the player to add a cost to the shop on top of what it already has.

### Add Product

This command allows the player to add a product to the shop on top of what it already has.

### Set Cost

This command allows the player set the cost of the shop, erasing what it previously had.

### Set Product

This command allows the player set the product of the shop, erasing what it previously had.

### List Cost

This command allows sends the player a number list of all the cost items on the shop.

### List Product

This command allows sends the player a number list of all the product items on the shop.

### Remove Cost

This command allows the player the remove a cost from the shop using the number retrieved from the list command

### Remove Product

This command allows the player the remove a product from the shop using the number retrieved from the list command

### What

This command shows the player the exact costs and products of a shop in a gui.

# More Information

See

* [Multi Items][multiItems] for more information about shop users and what each level can do. 
* [Permissions][Perm] for more information about permissions. 
* [2.0 Release Notes][2.0.0] for more information about the 2.0 release. 
* [2.1 Release Notes][2.1.0] for more information about the 2.1 release. 

[multiItems]: Multi-Items
[Perm]: Permissions
[2.0.0]: 2.0-Release-notes
[2.1.0]: 2.1-Release-notes