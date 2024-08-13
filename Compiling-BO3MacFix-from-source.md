# Requirements

To build BO3MacFix you'll need to be running macOS 10.13 or later, with either Xcode installed or the Command Line Tools.

To install the Command Line Tools, run `xcode-select --install` inside a terminal to install them.

# Compiling (BO3MacFix)

1. Clone the BO3MacFix repo: `git clone https://github.com/InvoxiPlayGames/BO3MacFix.git && cd BO3MacFix`
2. Type `make` inside the repo you cloned it to build the BO3MacFix plugin.

# Launching from Terminal

You can launch the game with BO3MacFix loaded by opening a terminal to your Black Ops 3 install directory and running:

`SteamAppId=311210 DYLD_INSERT_LIBRARIES=/path/to/your/compiled/BO3MacFix.dylib ./CoDBlkOps3.app/Contents/MacOS/CoDBlkOps3_Exe`

Replacing the path in DYLD_INSERT_LIBRARIES with the path of the BO3MacFix.dylib your source folder. Note that you'll still need the cod2map files from the BO3MacFix release files, otherwise custom maps won't load. Steam also must be open in the background.

# Compiling (Launcher)

TODO

# Compiling (c2mpatch)

TODO. Requires an x64 Windows install and Visual Studio...