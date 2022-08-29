Creating and opening your InventoryGUI
```java
InventoryGUI inventoryGUI= InventoryUtil.createInventoryGUI(null, 54, "My inventory");
```

You must open an inventory this way, any other way will result in an inventory that is unregistered, meaning it lacks all functionality
```java
inventoryGUI.open(player)
//or
InventoryUtil.openInventory(player, inventoryGUI);
```
Customizing the InventoryGUI
```java
newPage.setItem(
    getSize() - 9,
    new InventoryItem(
    () -> ItemUtil.createItem(button, ChatColor.GREEN + "Left"),
    (event) -> new OpenInventory(this).action(event),
    null));
```
Setting an item requires the index unless you use `addItem` and `InventoryItem`.
InventoryItem has three parameters respectively:
* An item, lambda is used to allow for item updates
* An action
* Item type, don't worry about this, 99% of the time using null will do.
To update an inventory use `inventoryGUI.update()`