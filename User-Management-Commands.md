# User Management Commands

`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

| Command     | Aliases                     | Usage                            | Versions | Permission |
|-------------|-----------------------------|----------------------------------|----------|------------|
| [Add Manager](User-Management-Commands#Add-Manager) | N/A                         | /TradeShop addManager `<player>` | 2.0.0+   | N/A        |
| [Add Member](User-Management-Commands#Add-Member)  | N/A                         | /TradeShop addMember `<player>`  | 2.0.0+   | N/A        |
| [Remove User](User-Management-Commands#Remove-User) | removeManager, removeMember | /TradeShop removeUser `<player>` | 2.0.0+   | N/A        |
| [Who](User-Management-Commands#Who)         | N/A                         | /TradeShop who                   | 2.0.0+   | Info       |

### Add Manager

This command allows the player to add [managers](shopUsers) to a shop that they are an owner of.

### Add Member

This command allows the player to add [members](shopUsers) to a shop that they are an owner or manager of.

### Remove User

This command allows the player remove [users](shopUsers) of a shop with a lower rank then them.

### Who

This command allows the player to view all [users](shopUsers) of a shop.

# More Information

See

* [Shop Users](shopUsers) for more information about shop users and what each level can do. 

[shopUsers]: Shop-Users