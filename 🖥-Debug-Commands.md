# NOTE: THIS IS NOT IN THE CURRENT VERSION YET

The AutoRename Extension has a debugger built in for those who are interested on how it works.

To Enable, make sure to enable `Developer Mode` on your Google Chrome or Microsoft Edge browser. Once that is enabled, click on `Inspect views` and then click on `Background page`. 

By default, the `DevMode` flag is set to `false`. You must set this to `true` to enable debugging functions and verbose logging.

Great! You have enabled the DevMode flag, you just need to know what commands to use. Below are the list of commands you can use.

In the Console window, type `Debug.<COMMAND()>(<"OPTIONAL PARAMETER">)`

Example: `Debug.Settings("all")`

***
## List of Commands

Command | Parameter | Description
:--|:--|:--
Settings | `all` <br/> `general` <br/> `twitter` <br/> `lineblog` | Returns all settings <br/> Returns extension general settings <br/> Returns Twitter settings <br/> Returns LINE BLOG settings
GetPlatformInfo | -None- | Get current platform information. This returns the following: <br/> **`arch`** The machine's processor architecture. <br/> **`nacl_arch`** The native client architecture. <br/> **`os`** Operating System