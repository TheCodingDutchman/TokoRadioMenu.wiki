This sure isn't the best way to do it, but it shouldn't be too hard.
In the client folder open client.lua with something like [Notepad++](https://notepad-plus-plus.org/download/).
Now copy the first radio code and paste it directly underneath it, then edit `radio1` to a different name like for example `radio2`, also edit the ids of the radios.
After you done that it should look like something as this:
```lua
...
-- RADIOS
local state = {"Off", "On"}
local radio1 = NativeUI.CreateListItem("Police radio", state, false)
mainMenu:AddItem(radio1)
mainMenu.OnListChange = function(sender, item, index)
if item == radio1 then
currentSelectedIndex = item:IndexToItem(index)
	if currentSelectedIndex == "Off" then
		if exports.tokovoip_script:isPlayerInChannel(1) == true then
            exports.tokovoip_script:removePlayerFromRadio(1)
        end
    end
    if currentSelectedIndex == "On" then
		if exports.tokovoip_script:isPlayerInChannel(1) == false then
			exports.tokovoip_script:addPlayerToRadio(1)
        end
    end
end
local radio2 = NativeUI.CreateListItem("Firefighter radio", state, false)
mainMenu:AddItem(radio2)
mainMenu.OnListChange = function(sender, item, index)
if item == radio2 then
currentSelectedIndex = item:IndexToItem(index)
	if currentSelectedIndex == "Off" then
		if exports.tokovoip_script:isPlayerInChannel(2) == true then
            exports.tokovoip_script:removePlayerFromRadio(2)
        end
    end
    if currentSelectedIndex == "On" then
		if exports.tokovoip_script:isPlayerInChannel(2) == false then
			exports.tokovoip_script:addPlayerToRadio(2)
        end
    end
end
local radio3 = NativeUI.CreateListItem("EMS radio", state, false)
mainMenu:AddItem(radio3)
mainMenu.OnListChange = function(sender, item, index)
if item == radio1 then
currentSelectedIndex = item:IndexToItem(index)
	if currentSelectedIndex == "Off" then
		if exports.tokovoip_script:isPlayerInChannel(3) == true then
            exports.tokovoip_script:removePlayerFromRadio(3)
        end
    end
    if currentSelectedIndex == "On" then
		if exports.tokovoip_script:isPlayerInChannel(3) == false then
			exports.tokovoip_script:addPlayerToRadio(3)
        end
    end
end


-- COMMANDS
...
```
For now it will be all directly stacked beneath each other.