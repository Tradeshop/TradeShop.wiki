`[variable]` = Optional, is not needed for command to run. All optional variables before it are required

`<variable>` = Required, must be present for command to run

| Command                                    | Aliases             | Usage                                               | Versions        | Permission             |
|--------------------------------------------|---------------------|-----------------------------------------------------|-----------------|------------------------|
| [Bugs](Other-Commands#Bugs)                | bug                 | /TradeShop bugs                                     | [2.0.0+][2.0.0] | [N/A][Perm]            |
| [Help](Other-Commands#Help)                | ?                   | /TradeShop help `[command]`                         | [2.0.0+][2.0.0] | [Help][Perm]           |
| [Setup](Other-Commands#Setup)              | start, create, make | /TradeShop setup                                    | [2.0.0+][2.0.0] | [Help][Perm]           |
| [Player Level](Other-Commands#Player-Level)| pl                  | /TradeShop playerlevel `<Playe Name>` `<New Level>` | [2.3.0+][2.3.0] | [Manage Plugin][Perm]  |
| [Reload](Other-Commands#Reload)            | N/A                 | /TradeShop reload                                   | [2.0.0+][2.0.0] | [Admin][Perm]          |



### Bugs

Sends the player a link to report bugs.

### Help

When no variables are used, this will send the player a list of all commands they have permission for.
When a variable is given, this will give the player command specific help if they have permission for it.

### Reload

This will reload all of the plugins data files.

### Setup

This command sends the player a message detailing the setup process of a basic shop.


# More Information

See

* [Permissions][Perm] for more information about permissions. 

[Perm]: Permissions
[2.0.0]: 2.0-Release-notes
[2.1.0]: 2.1-Release-notes
[2.3.0]: 2.3-Release-notes