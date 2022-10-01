Creating and opening your InventoryGUI
```java
InventoryGUI inventoryGUI = InventoryUtil.createInventoryGUI(null, 54, "My inventory");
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
    new InventoryItem.InventoryItemBuilder(
    () -> ItemUtil.createItem(button, ChatColor.GREEN + "Left"))
    .setAction((event) -> new OpenInventory(pages.get(pages.size() - 2)).action(event), ClickType.RIGHT)//Leave second parameter out for all click types
    .setType(InventoryItemType.NAVIGATION)//Setting type is not required, and is rarely used
    .build());
```
Setting an item requires the index unless you use `addItem` and `InventoryItem`.
InventoryItem has one required parameter:
* An item, lambda is used to allow for item updates
To update an inventory use `inventoryGUI.update()`