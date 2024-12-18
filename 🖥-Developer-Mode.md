## Enable Developer Mode

Public functions that are available on the extension can be accessed through the console. You must enable `developer mode` on Google Chrome or Microsoft Edge then click on `service worker` to launch the console.

![image](https://github.com/user-attachments/assets/fa15f325-5af3-42bd-8536-206f6888c5f6)

## List of available public functions

Function | Description
:--|:--
AutoRename | Global variable for the extension. To access, simply type `AutoRename` in the console, followed by a period. You may refer to the list of objects available below: <br/><br/>`CurrentTabName`: The name of the active tab <br/><br/>`CurrentTabId`: ID of the active tab<br/><br/>`EnableLogging`: If you want to show additional logging in the console. By default this is `false` but can be changed<br/><br/>`GetUserAgent`: User agent for the AutoRename extension. User agent will depend on the browser but for this functionality, it will append **AutoRename/_version number_** alongside the browser user agent<br/><br/>`Icon`: Path to extension icon<br/><br/>`Language`: The current language used in the browser<br/><br/>`LogLevel`: Log level enums<br/><br/>`SetLogLevel`: Set which logging to see in the console. By default, this will be set to `debug`.<br/><br/>`Version`: Return the version number of the extension
Settings | Load and Save extension settings <br/><br/> `Settings.Load()` will return an array containing various settings. Each have different categories and can be accessed depending on usage. For example, if you want to pull settings for X, you must type `Settings.Load().Twitter`. This will return an array containing the settings for X <br/><br/>`Settings.Save()` will save values. It accepts two parameters `Settings.Save(<key name>, <value>)`