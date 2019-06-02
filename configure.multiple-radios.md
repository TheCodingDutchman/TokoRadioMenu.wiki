This sure isn't the best way to do it, but it shouldn't be too hard.
In the client folder open client.lua with something like [Notepad++](https://notepad-plus-plus.org/download/).
Now copy the first radio menu code and paste it directly underneath it, then edit `radio1` to a different name like for example `radio2`, also edit the name that you want in the menu. Then under MENU FUNCTIONS you'll need to copy the if statement and paste it directly beneath it, change if to elseif and edit the radio name and number.
After you done that it should look like something as [this](https://github.com/GameMaster2030/TokoRadioMenu/blob/master/examples/multiple-radios.lua)
For now it will be all directly stacked beneath each other.