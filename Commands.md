List of Commands in PlasmaEnchants.

# User Commands

Commands available to all users.

### `/plasmaenchants info`

Displays the plugin information GUI.

# Admin Commands

Commands intended for administrator use.

### `/plasmareload`

Reloads the plugin configuration and metadata. **This will not replace the JAR if you upload a new one.** Also accessible via `/plasmaenchants reload`

### `/plasmaenchants enchantment add <enchantment> [level]`

**Permission**: `plasmaenchants.admin.manage_enchants`

Adds a PlasmaEnchants enchantment to your currently held item. Input your selected PlasmaEnchants enchantment and an optional level (default is 1.)

### `/plasmaenchants enchantment remove <enchantment>`

**Permission**: `plasmaenchants.admin.manage_enchants`

Removes a PlasmaEnchants enchantment from your currently held item. Input your selected PlasmaEnchants enchantment to remove.

### `/plasmaenchants enchantment clear`

**Permission**: `plasmaenchants.admin.manage_enchants`

Clears all PlasmaEnchants enchantments from your held item.

### `/plasmaenchants artifact set <artifact>`

**Permission**: `plasmaenchants.admin.manage_artifacts`

Sets the PlasmaEnchants artifact on your currently held item.

### `/plasmaenchants artifact remove`

**Permission**: `plasmaenchants.admin.manage_artifacts`

Removes the PlasmaEnchants artifact from the item you are currently holding.

### `/plasmaenchants item book <enchantment> [level]`

**Permission**: `plasmaenchants.admin.items`

Gives the player a PlasmaEnchants enchantment book, usable in an anvil to combine with a target item or another book.

### `/plasmaenchants item artifact [artifact]`

**Permission**: `plasmaenchants.admin.items`

Gives the player a PlasmaEnchants artifact item, usable in an anvil to combine with an item. If not specified, will give a Raw Artifact.