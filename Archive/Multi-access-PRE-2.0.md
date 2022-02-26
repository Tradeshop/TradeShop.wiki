Multi-access (Introduced in [update 1.6.0][1.6.0]) allows shop owners and server administrators to give a user permissions and access to their tradeshops. Currently, there are four types of access level:
* `default` - default access level, aka everyone (normal buyers);
* `member` - every shop has its members, aka people the owner trusts and have permissions to open the chests and manage the shops' inventories;
* `owner` - the owner of the shop, who has permission to break the sign/chest as well as grant/revoke ``member`` and ``owner`` access to/from other users;
* `administrators` - usually server operators or players with the permission [`tradeshop.admin`](Permissions-PRE-2.0).

## More information
See the
* [1.6 Release notes][1.6.0] for more information about the update
* [Command Reference](Commands-PRE-2.0) for more information on how to manage your shop's collaborators.

## Conflicts
* Plugins that modify the chest inventory's title may cause conflicts. If you see errors and think it may be because of this, contact us to be sure and downgrade to 1.5.2 (latest supported version for such plugins).
* As of 1.6.0, **CraftBukkit/Spigot 1.8** (and their forks) are **no longer compatible!** We will **not** accept reports about this nor will this be fixed. Read the [1.6 Release notes][1.6.0] for more information.

[1.6.0]: 1.6.0-Release-notes