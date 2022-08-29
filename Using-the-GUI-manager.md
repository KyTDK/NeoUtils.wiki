Creating and opening your InventoryGUI
```java
InventoryGUI inventoryGUI= InventoryUtil.createInventoryGUI(null, 54, "My inventory");
```

You must open an inventory this way, any other way will result in an inventory that is unregistered, meaning it lacks all functionality
```java
inventoryGUI.open(plaer)
//or
InventoryUtil.openInventory(player, inventoryGUI);
```
