# Safe calls

Execute functions and files in a protected context.

Any errors that occur inside a protected context will *not* be propagated. An [error](logging.md#dmfmoderror) will be logged and the stack trace will be dumped to the log file. Note that some errors related to the Stingray engine are fatal even inside a protected context.


<!--========================================================================-->
## Functions

<!--========================================================================-->
### `DMFMod:pcall`
Executes a function in a protected context, displays error in the chat and logs full error information in case of failure.

**Parameters**

+ `func` _[function]_ Function.
+ `...` _[any]_ Arguments to the function.

**Returns**

+ `success` _[boolean]_ Indicator of whether the function execution was successful.
+ `...` _[any]_ Return values of the function.


<!--========================================================================-->
### `DMFMod:io_dofile`
Safely executes a file.

The first argument to the executed file chunk will be the file path.

**Parameters**

+ `file_path` _[string]_ Path to the file, without the `.lua` extension. This path is relative from the main "mods" folder. For example, a mod named NewMod may give this file path: "NewMod/scripts/mods/NewMod/NewModHudElement"

**Returns**

+ `...` _[any]_ Values returned by the file.
