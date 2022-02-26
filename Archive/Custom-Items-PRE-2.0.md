This is being moved out of the main plugin as of the [2.0.0 update][2.0.0]. It will be support as an add-on plugin from version 2.2.0 onward.


Custom Items (Introduced in [update 1.7.0][1.7.0])allows server owners to create custom items that can be used in trades

## How to Use
Simply use the name of the custom item in place of the item material on any trade sign.<br />
For example, by default there is a custom item named `Key`.<br />
If you wanted to receive this item the 3<sup>rd</sup> line of the sign would be `1 Key`

## Related Config
* `allow-custom-illegal-items:` 
  - Whether or not to allow Custom Items when they use a [Illegal Item][Illegal Items]
* `customitems.yml` 
  - List of all custom items on the server.
  - It is recommended that you not edit this unless you know what you are doing. <br />
Items can be added and deleted from within the game using commands.

## Related Commands
All commands can be seen on the [Commands Page][Commands]
* `/ts getCustomItems`
  - Shows list of all custom items on server
* `/ts addItem <Item Name>`
  - Adds the item in hand to the custom items config with name specified
* `/ts removeItem <Item Name>`
  - Removes specified item from config

## More information
* [1.7 Release notes][1.7.0]
* [Commands][Commands]
* [Illegal Items][Illegal Items]

## Conflicts
* None

[1.7.0]: 1.7.0-Release-notes
[2.0.0]: 2.0.0-Release-notes
[Illegal Items]: Illegal-Items-PRE-2.5.0
[Commands]: Commands-PRE-2.0