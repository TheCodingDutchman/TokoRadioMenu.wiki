You may want to translate/edit the text or maybe have different radio ids.
Editing is done in the `client/client.lua` file.

## Translate/edit text
These are the things that can be changed:
* Menu header: `local _mainMenu = NativeUI.CreateMenu("<name>", "~b~<description>", 0, 0)`
* The items variable: `local items = {"<off>", "<on>"}`
* Radio names: `local radio1 = NativeUI.CreateSliderItem("<radio name>", items, 1, false)`

**NOTE: If you change the items variable you will need to edit the lines with** `if currentSelectedIndex == "<off/on>" then` **too!**

## Change radio ids
Everything from tokovoip will start with `exports.tokovoip_script` and have a `(<number>)` behind it. That number is the id of the radio, so change that to the correct one if needed. 