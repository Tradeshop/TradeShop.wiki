`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

| Command                                             | Aliases                     | Usage                            | Versions        | Permission   |
|-----------------------------------------------------|-----------------------------|----------------------------------|-----------------|--------------|
| [Add Manager](User-Management-Commands.md#Add-Manager) | N/A                         | /TradeShop addManager `<player>` | [2.0.0+][2.0.0] | [N/A][Perm]  |
| [Add Member](User-Management-Commands.md#Add-Member)   | N/A                         | /TradeShop addMember `<player>`  | [2.0.0+][2.0.0] | [N/A][Perm]  |
| [Remove User](User-Management-Commands.md#Remove-User) | removeManager, removeMember | /TradeShop removeUser `<player>` | [2.0.0+][2.0.0] | [N/A][Perm]  |



### Add Manager

This command allows the player to add [managers][shopUsers] to a shop that they are an owner of.

### Add Member

This command allows the player to add [members][shopUsers] to a shop that they are an owner or manager of.

### Remove User

This command allows the player remove [users][shopUsers] of a shop with a lower rank then them.


# More Information

See

* [Shop Users][shopUsers] for more information about shop users and what each level can do. 
* [Permissions][Perm] for more information about permissions. 

[shopUsers]: Shop-Users
[Perm]: Permissions
[2.0.0]: 2.0.0-Release-notes
[2.1.0]: 2.1.0-Release-notes
[2.3.0]: 2.3.0-Release-notes