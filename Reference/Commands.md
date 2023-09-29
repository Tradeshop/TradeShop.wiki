The plugins commands have been separated into 4 sections, you can click on the section headers for more info on each command in that section.

`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run


## [Other shop management commands](Other-Shop-Commands)

| Command                                        | Aliases            | Usage               | Versions        | Permission              |
|------------------------------------------------|--------------------|:--------------------|-----------------|:------------------------|
| [Close](Other-Shop-Commands#Close)             | N/A                | /TradeShop close    | [2.0.0+][2.0.0] | [N/A][Perm]             |
| [Open](Other-Shop-Commands#Open)               | N/A                | /TradeShop open     | [2.0.0+][2.0.0] | [N/A][Perm]             |
| [Switch](Other-Shop-Commands#Switch)           | N/A                | /TradeShop switch   | [2.0.0+][2.0.0] | [Edit and Create][Perm] |
| [Edit](Other-Shop-Commands#Edit)               | `e`                | /TradeShop edit     | [2.3.0+][2.3.0] | [Edit or Admin][Perm]   |
| [Create Trade](Other-Shop-Commands#Create)     | `create`, `cr`     | /TradeShop create   | [2.5.0+][2.5.0] | [Create][Perm]          |
| [Create BiTrade](Other-Shop-Commands#CreateBi) | `createbi`, `crbi` | /TradeShop createbi | [2.5.0+][2.5.0] | [Create Bi][Perm]       |
| [Create iTrade](Other-Shop-Commands#CreateI)   | `createi`, `cri`   | /TradeShop createi  | [2.5.0+][2.5.0] | [Create Infinite][Perm] |

## [Shop user management commands](User-Management-Commands)

| Command                                             | Aliases                         | Usage                            | Versions        | Permission   |
|-----------------------------------------------------|---------------------------------|----------------------------------|-----------------|--------------|
| [Add Manager](User-Management-Commands#Add-Manager) | N/A                             | /TradeShop addManager `<player>` | [2.0.0+][2.0.0] | [N/A][Perm]  |
| [Add Member](User-Management-Commands#Add-Member)   | N/A                             | /TradeShop addMember `<player>`  | [2.0.0+][2.0.0] | [N/A][Perm]  |
| [Remove User](User-Management-Commands#Remove-User) | `removeManager`, `removeMember` | /TradeShop removeUser `<player>` | [2.0.0+][2.0.0] | [N/A][Perm]  |

## [Shop item management commands](Item-Management-Commands.md)

| Command                                                      | Aliases         | Usage                                         | Versions        | Permission   |
|--------------------------------------------------------------|-----------------|-----------------------------------------------|-----------------|--------------|
| [Add Cost](Item-Management-Commands.md#Add-Cost)             | N/A             | /TradeShop addCost `[amount]` `[material]`    | [2.0.0+][2.0.0] | [N/A][Perm]  |
| [Add Product](Item-Management-Commands.md#Add-Product)       | N/A             | /TradeShop addProduct `[amount]` `[material]` | [2.0.0+][2.0.0] | [N/A][Perm]  |
| [List Cost](Item-Management-Commands.md#List-Cost)           | N/A             | /TradeShop listCost                           | [2.1.0+][2.1.0] | [N/A][Perm]  |
| [List Product](Item-Management-Commands.md#List-Product)     | N/A             | /TradeShop listProduct                        | [2.1.0+][2.1.0] | [N/A][Perm]  |
| [Remove Cost](Item-Management-Commands.md#Remove-Cost)       | `delCost`       | /TradeShop removeCost `<number>`              | [2.1.0+][2.1.0] | [N/A][Perm]  |
| [Remove Product](Item-Management-Commands.md#Remove-Product) | `delProduct`    | /TradeShop removeProduct `<number>`           | [2.1.0+][2.1.0] | [N/A][Perm]  |
| [Set Cost](Item-Management-Commands.md#Set-Cost)             | N/A             | /TradeShop setCost `[amount]` `[material]`    | [2.1.0+][2.1.0] | [N/A][Perm]  |
| [Set Product](Item-Management-Commands.md#Set-Product)       | N/A             | /TradeShop setProduct `[amount]` `[material]` | [2.1.0+][2.1.0] | [N/A][Perm]  |

## [Shop info/Player commands](Info-Player-Commands.md)

| Command                                                | Aliases                 | Usage                          | Versions        | Permission    |
|--------------------------------------------------------|-------------------------|--------------------------------|-----------------|---------------|
| [What](Info-Player-Commands.md#What)                   | `peek`, `shop`, `view`  | /TradeShop what                | [2.0.0+][2.0.0] | [Info][Perm]  |
| [Who](Info-Player-Commands.md#Who)                     | N/A                     | /TradeShop who                 | [2.0.0+][2.0.0] | [Info][Perm]  |
| [Multi](Info-Player-Commands.md#Multi)                 | `multiply`, `many`      | /TradeShop multi `[amount]`    | [2.1.0+][2.1.0] | [N/A][Perm]   |
| [Status](Info-Player-Commands.md#Status)               | `stats`, `s`            | /TradeShop status `[player]`   | [2.3.0+][2.3.0] | [Info][Perm]  |
| [Toggle Status](Info-Player-Commands.md#Toggle-Status) | `togglemotd`, `tstatus` | /TradeShop togglestatus        | [2.3.0+][2.3.0] | [Info][Perm]  |
| [Find](Find-feature) | `find` | /TradeShop find [options...] | [2.6.1+][2.6.1-Release-notes] | [Find][Perm] |

## [Other](Other-Commands.md)

| Command                                        | Aliases                   | Usage                                       | Versions        | Permission            |
|------------------------------------------------|---------------------------|---------------------------------------------|-----------------|-----------------------|
| [Bugs](Other-Commands.md#Bugs)                 | `bug`                     | /TradeShop bugs                             | [2.0.0+][2.0.0] | [N/A][Perm]           |
| [Help](Other-Commands.md#Help)                 | `?`                       | /TradeShop help `[command]`                 | [2.0.0+][2.0.0] | [Help][Perm]          |
| [Setup](Other-Commands.md#Setup)               | `start`, `create`, `make` | /TradeShop setup                            | [2.0.0+][2.0.0] | [Help][Perm]          |
| [Player Level](Other-Commands.md#Player-Level) | `pl`                      | /TradeShop playerlevel `<player>` `<level>` | [2.3.0+][2.3.0] | [Manage Plugin][Perm] |
| [Reload](Other-Commands.md#Reload)             | N/A                       | /TradeShop reload                           | [2.0.0+][2.0.0] | [Admin][Perm]         |
| [Admin](Other-Commands.md#Admin)               | N/A                       | /TradeShop admin `[True/False]`             | [2.4.0+][2.4.0] | [Admin][Perm]         |
| [Toggle Admin](Other-Commands.md#Toggle-Admin) | `tadmin`, `ta`            | /TradeShop toggleadmin                      | [2.4.0+][2.4.0] | [Admin][Perm]         |


## More Information
For more information use these links:
* [Permissions][Perm]
* [Sign Types](Sign-Types)


[Perm]: Permissions
[2.0.0]: 2.0.0-Release-notes
[2.1.0]: 2.1.0-Release-notes
[2.3.0]: 2.3.0-Release-notes
[2.4.0]: 2.4.0-Release-notes
[2.5.0]: 2.5.0-Release-notes