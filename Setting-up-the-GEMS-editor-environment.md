# Initial Setup
* Everything you need is within the `_env` folder. 
* Extract `RetroArch.7z` and `dosbox_daum.7z` into their own folders.
# RetroArch Setup
* Move `libretro-git-genplus-x86_gems.dll` into the RetroArch folder.
* Go into the RetroArch folder, launch `retroarch.exe`, and close it.
* Open `retroarch-phoenix.exe`, and change the following settings:
  * RetroArch config file: The `retroarch.cfg` in your RetroArch folder.
  * RetroArch path: The `retroarch.exe` in your RetroArch folder.
  * libretro core path: The `libretro-git-genplus-x86_gems.dll` in your RetroArch folder.
# DOSBox Setup
* Open `dosbox.exe` and close it.
* Go to `%localappdata%/DOSBox`, and open `dosbox-SVN-Daum.conf` in a text editor.
* Change the following settings, or add if they are not present:
  * `core=simple`
  * `cycles=8000`
  * `midiinconfig=0`
  * `midioptions=inputmp401`


When you are done with this, you can now move onto launching the environment itself at [Launching the GEMS editor environment](https://github.com/MDTravisYT/SimpleGEMS/wiki/Launching-the-GEMS-editor-environment).
  * `parallel1=gems`
