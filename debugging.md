# Debugging

DMF provides some methods to assist with the debugging of mods.

<!--========================================================================-->
## Inspecting Mod Option IDs

Enable **Developer Mode** and **Show Setting IDs** in the Darktide Mod Framework options to include each widget's `setting_id` in its tooltip.

<!--========================================================================-->
## Functions

<!--========================================================================-->
### `DMFMod:persistent_table`
Create a table that will persist between mod reloads.

The first time this function is called in a session, it will create a table or return the one received as default.
Subsequent calls within the same session will return the same table, even after a mod reload.

+ **The table is not stored between game sessions.** To store data between sessions, see [Settings](settings.md).
+ **The default value is not copied.** If a copy is required, you can use `table.clone`.
+ **Persistent tables are namespaced.** Two different mods can have a table with the same name.

**Parameters**

+ `table_name` _[string]_ Table identifier.
+ `default_table` _[table?]_ Default table.

**Returns**

The persistent table if it exists, otherwise the default table. If this is nil, an empty table is returned.


<!--========================================================================-->
### `DMFMod:dump`
Dumps a table to the game log. It can be effectively used with the developer console to examine some table's contents in real time.

**Parameters**

+ `dumped_object` _[table]_ Table to inspect.
+ `dumped_object_name` _[string?]_ Optional string with the table name.
+ `max_depth` _[number?]_ How many levels of nested tables will be dumped.

<!--========================================================================-->
### `DMFMod:dump_to_file`
+ **Alias:** `DMFMod:dtf`

Dumps a table to a JSON file.

**Parameters**

+ `dumped_object` _[table]_ Table to inspect.
+ `object_name` _[string?]_ Name of the file without the extension.
+ `max_depth` _[number?]_ How many levels of nested tables will be dumped.
