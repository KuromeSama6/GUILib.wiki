## Basic Structure

There are two main classes in GUILib - GUIMenu and GUIPage.

GUIMenu reprensents an inventory that is opened to the player. A `GUIMenu` may contain multiple `GUIPage`s.

GUILib provides a base `PageBuilder`, which can be used to build a `GUIPage`. An extension of `PageBuilder`, `LinkedPageBuilder`, is also available, which builds a page that has left and right arrows to flip to previous and next pages.

## Page Building

See the following code segment for an example:

```java
// constructs a menu with a title (color codes are translated) and size 6*9.
GUIMenu menu = new GUIMenu("&emy menu title", 6);
```

See the following code for building the page.

```java
PageBuilder builder = new PageBuilder(menu) // pass in the menu
    // There is a cursor that points to slot 0 initially

    // Adds the item to the slot the cursor points add, and increments the cursor.
    .addItem(new ItemStack(Material.APPLE))

    // Adds the item but with an ItemBuilder.
    .addItem(new ItemBuilder(Material.APPLE, 1) // Pass in a material and a quantity.
        .disp("This is an apple") // Sets the display name
        .lore("It keeps doctors away") // Sets the lores
        .build()
    )

    // Moves the cursor to the specified position, then does the same as addItem (incrementing the cursor afterwards).
    .addItem(5, new ItemStack(Material.APPLE))

    // same effect as above
    .setCursor(5)
    .addItem(new ItemStack(Material.APPLE))

    // Takes in a BiPredicate<Integer, ItemStack> with its first parameter being the slot which the item is located and the second of the item itself, and replaces all items inside that inventory matching the predicate with the specified item in the second parameter of addItemMasked (in this case, STAINED_GLASS_PANE).
    .addItemMasked((slot, item) -> {
        return slot < 9 && item == null;
    }, new ItemStack(Material.STAINED_GLASS_PANE))

    // Adds a callback (BiConsumer<Player, ItemClickData>) that handles clicking of a specific slot. This will not trigger if the specified slot is empty.
    .addCallback(0, (player, itemClickData) -> {
        player.sendMessage("You clicked the 0th slot!");
    })

    // Adds a callback (BiConsumer<Player, ItemClickData>) that handles clicking of all slots.
    .validResultHandler((player, result) -> {
        player.sendMessage("You clicked item " + result.clicked.getType().toString());
    })

    // Adds a callback (BiConsumer<Player, ItemClickData>) that handles closing of the GUI.
    .invalidResultHandler((player) -> {
        player.sendMessage("You closed the inventory!");
    });

```

```java
GUIPage page = builder.build();
menu.AddPage(page);
menu.Open(player);
```