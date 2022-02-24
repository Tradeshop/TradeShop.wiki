# Other Shop Commands

`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

| Command                                       | Aliases            | Usage               | Versions        | Permission              |
|-----------------------------------------------|--------------------|:--------------------|-----------------|:------------------------|
| [Close](Other-Shop-Commands#Close)            | N/A                | /TradeShop close    | [2.0.0+][2.0.0] | [N/A][Perm]             |
| [Open](Other-Shop-Commands#Open)              | N/A                | /TradeShop open     | [2.0.0+][2.0.0] | [N/A][Perm]             |
| [Switch](Other-Shop-Commands#Switch)          | N/A                | /TradeShop switch   | [2.0.0+][2.0.0] | [Edit and Create][Perm] |
| [Edit](Other-Shop-Commands#Edit)              | `e`                | /TradeShop edit     | [2.3.0+][2.3.0] | [Edit or Admin][Perm]   |
| [CreateTrade](Other-Shop-Commands#Create)     | `create`, `cr`     | /TradeShop create   | [2.5.0+][2.5.0] | [Create][Perm]          |
| [CreateBiTrade](Other-Shop-Commands#CreateBi) | `createbi`, `crbi` | /TradeShop createbi | [2.5.0+][2.5.0] | [Create Bi][Perm]       |
| [CreateiTrade](Other-Shop-Commands#CreateI)   | `createi`, `cri`   | /TradeShop createi  | [2.5.0+][2.5.0] | [Create Infinite][Perm] |


### Close

This command allows the player to close a shop they are looking at if they are a [user][shopUsers] that is capable of closing it.

### Open

This command allows the player to open a shop they are looking at if they are a [user][shopUsers] that is capable of opening it.

### Switch

This command allows the player to switch a shop they are looking at between a [Trade][shopType] and [BiTrade][shopType] shop if they are a [user][shopUsers] that is capable of switching it.

### Edit

This command allows the player to open an [edit GUI][EditGUI] for the shop they are looking at. The GUI allows graphical editing of Users, Products, and Costs.

**Note:** As of TradeShop v2.4.0, server administrators can use this command to access and edit another player's Shop setup.

### Create

This command allows the player to turn the sign they look at into a [Trade][shopType] Sign

### CreateBi

This command allows the player to turn the sign they look at into a [BiTrade][shopType] Sign

### CreateI

This command allows the player to turn the sign they look at into a [iTrade][shopType] Sign


# More Information

See

* [Shop Users][shopUsers] for more information about shop users and what each level can do. 
* [Sign Type][shopType] for more information about shop types.
* [Permissions][Perm] for more information about permissions.
* [Edit GUI][EditGUI] for more information about the Edit GUI.

[shopType]: Sign-Types
[shopUsers]: Shop-Users
[Perm]: Permissions.md
[EditGUI]: Edit-GUI
[2.0.0]: 2.0-Release-notes
[2.1.0]: 2.1-Release-notes
[2.3.0]: 2.3-Release-notes
[2.5.0]: ../Release%20Notes/2.5.0-Release-notes.md