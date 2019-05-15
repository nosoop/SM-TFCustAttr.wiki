## With the basic Custom Attribute Manager

1.  Add a section in `configs/tf_custom_attributes.txt` with the item definition index you want to add custom attributes to.
2.  Add the attribute name and value.
3.  Reload the manager using the `tf2custattrman_reload` command and re-equip any weapons that have changed.

## With Custom Weapons 2 / Custom Weapons 3

1.  Install `custom_weapons_adapter.smx` (the attribute plugins can be located anywhere).
2.  In your custom weapon config (`configs/customweaponstf/*`), create a section for the attribute name as with any other attributes.
    * You can place it under `attributes` or `cw3_attributes`; the adapter responds to both.  That said, there may be a few quirks with CW3 due to the forward using weapon slots instead of passing the weapon entity directly.
3.  Set the plugin name to either `custom-attribute-adapter` or `custom-attribute-adapter/${PLUGIN_NAME}`.
    * The adapter only processes attributes starting with `custom-attribute-adapter`.
    * If the second format is used, `${PLUGIN_NAME}` must be the name a loaded plugin for the adapter to process it.  This allows CW2/CW3 to report better diagnostics to ensure the plugin is loaded.

## With Custom Weapons 4

1.  Install `custom_weapons_adapter.smx` as `custom-attribute-adapter.smx` in `plugins/customweaponstf/`.
2.  Create `custom-attribute-adapter.cfg` in `plugins/customweaponstf/`.
    * Declare the attribute definitions for the custom attributes here.
3.  Set only `custom-attribute-adapter` as the plugin name in your weapon config.
