# How to get the game files for a different operating system

## Before running the script
make sure that you have steamcmd installed. <br>
[how?](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD)

## Creating a script
Create a text file with the content below.<br>
Example: `nano update_factorio_x64_windows.txt`<br>

```
@ShutdownOnFailedCommand 1
@NoPromptForPassword 1
@sSteamCmdForcePlatformType windows
force_install_dir ../../factorio_windows_x64
login STEAM_USERNAME
app_update 427520 validate
quit
```
Replace `STEAM_USERNAME` with your logon name in steam (you might have to have steam open).<br>
**Important!** `force_install_dir` in the script, assumes your steam folder is in ~/.steam !

Possible values for `@sSteamCmdForcePlatformType` are `windows`,`linux` and `macos`

[more](https://developer.valvesoftware.com/wiki/SteamCMD#Creating_a_Script)

## Running the script
Finally, run the script with `steamcmd +runscript update_factorio_x64_windows.txt` <br>
After downloading, the game files can be found in ~/factorio_windows_x64

[steam cmd documentation](https://developer.valvesoftware.com/wiki/SteamCMD)<br>
