If you work on a workshop map or mod for Black Ops 3, one of the goals for
BO3MacFix is to make sure your mod just *works* without any effort from you,
but there's a few cases this can't be done.

**This page is for workshop authors only, if you're just a user this won't be
too useful for you, sorry.**

## Map has constant hitches/stutters on the Mac version

Aspyr has bad graphics conversion code. I don't quite know what causes the
hitches and stutters on the Mac version with specific maps, but I think it's
shader related. I don't have much guidance for anyone who's map has this issue,
nor any users who have those issues on certain maps.

## Fastfile versioning

As of BO3MacFix v1.2, the game is using core_patch, mp_patch and zm_patch zone
files from the Windows v100 version of the game, but still only has TU/patch
files up to v30 (v98). Using Windows patch files means most mods should be
compatible.

If you want to get the Windows version of the game into a state where you can
test your mods, downgrade to v98 (from 2018) using DepotDownloader or the Steam
console, but keep the core_patch, mp_patch and zm_patch .ff files from the v100
installation of the game.

## Detecting macOS and BO3MacFix from Lua

You can detect the macOS version of the game, as well as BO3MacFix being in use,
from a Lua script. The build changelist version is unique for the macOS port of
the game, and BO3MacFix adds another build int field to get the version of the
BO3MacFix plugin. 

**Detecting macOS:**

```lua
-- Detect the macOS v98 build
if Engine.GetBuildIntField( Enum.BuildIntField.BUILD_INTFIELD_CHANGELIST ) == 3017537 then
    -- ... mac specific behaviour here, even without macfix ...
end
```

**Detecting BO3MacFix:**

```lua
-- Detect BO3MacFix v1.2 or later
if Engine.GetBuildIntField( 0x4D616321 ) > 0 then
    -- returns a hex version number e.g. 0x0102 for 1.2
    local macfix_version = Engine.GetBuildIntField( 0x4D616321 )
    -- ... BO3MacFix specific behaviour here ...
end
```

For example, you could show a warning to the user if you know your mod uses
something BO3MacFix provides but they do not have it installed, or skip loading
an unimportant native DLL if you're running on macOS.

## Error Logging and Debugging

The macOS build of the game has more detailed logging enabled, as well as the
typical debugging log messages you get when making mods. Since the usual dev
console doesn't exist, you must use a "debug" build of BO3MacFix which has
printing to the Terminal enabled. Binaries aren't provided, you must build it
yourself.

**Compiling a debug version of BO3MacFix:**

1. Get the source code to BO3MacFix - `git clone https://github.com/InvoxiPlayGames/BO3MacFix.git`
2. In the new BO3MacFix folder, edit source/versioninfo.h and uncomment
  `#define MACFIX_DEBUG 1`.
3. Run `make` to compile the mod.
4. Run Black Ops 3 with your compiled dylib via the Terminal.
    * `DYLD_INSERT_LIBRARIES=/Users/username/BO3MacFix/BO3MacFix.dylib /path/to/steamapps/common/Call\ of\ Duty\ Black\ Ops\ III/CoDBlkOps3.app/Contents/MacOS/CoDBlkOps3_Exe`

(Note: to use a network password or spoofed username when launching from the
terminal, you must run `export BO3MACFIX_NETWORKPASSWORD="password"` or
`export BO3MACFIX_PLAYERNAME="Unknown Soldier"` before running the game)

## File I/O from Lua

With BO3MacFix v1.2 and later, `io.open` should work identically to how it does
on Windows, with paths being relative to the "Call of Duty Black Ops III" folder
in steamapps/common, next to the "players" folder.

Without BO3MacFix, or with an older version, `io.open` doesn't work at all, so any file
read/writes will fail - the files won't be able to be opened.

## Native DLL Components from Lua

macOS is not Windows, nor does the game run under a translation layer like Wine,
meaning any "native" code you use in your workshop mod that gets loaded as a DLL
by your Lua code will unfortunately not work out the box without being rewritten
as a native macOS dylib.

With BO3MacFix v1.2 and later, `package.loadlib` will check if the provided file
is a macOS dylib. This means that if you have a native macOS version of your
native plugin, you could load the macOS version specifically:

**Example Lua code:**

```lua
local dllFolder = [[.\mods\my_epic_mod\zone\]]
local dllName = "my_native_hooks.ff"

-- detect BO3MacFix and load a dylib instead
if Engine.GetBuildIntField( 0x4D616321 ) > 0 then
    dllName = "my_native_osx_hooks.ff"
end

local my_cool_function = require("package").loadlib(dllFolder..dllName, "my_cool_function")
my_cool_function()
```

If it isn't a macOS dylib, or the file doesn't exist, an error message will be
shown to the user warning them the mod doesn't work. Ideally, you will handle
this error gracefully in your mod's code, and either continue to work without
using any native functionality or display an error message.

If your mod works without the native components, and is only enhanced by them,
I recommend checking for the macOS version (see above example) and skipping over
your calls to loadlib and all your native function calls, which will stop
BO3MacFix from showing an error message and possibly scaring the user.
Note that if you do this, I won't be able to step in and write my own compatibility
layer.

BO3MacFix also has support for overriding specific DLL files with DYLIB versions
bundled with the mod itself. If a Windows DLL is given to loadlib, BO3MacFix
first checks `BO3MacFix/natives/dllname.dll-dll_sha1_here.dylib` (with the
relevant information replaced) to see if I've made a compatibility layer for the
mod.

### Porting Native Components

Porting over native game mods to macOS is a time-consuming task. It boils down
to re-structuring the project to output an x86-64 dylib and porting all
function addresses and hooks to use the Mac version's, instead of the Windows
version's.

I don't expect anyone to want to do this themselves, but I'll gladly try to help
or port the entire mod myself. 

BO3MacFix exports the following functions that can be used in your dylib, some
exported from [Dobby](https://github.com/jmpews/Dobby) to allow for code
patching and hooking.

```c
// Gets the base address of the game's binary.
// Equivalent to (uint64_t)GetModuleHandleA(NULL) on Windows
extern uint64_t BO3MacFix_GetBaseAddress();

// Patches bytes in the game binary with the provided address.
// Example: BO3MacFix_DobbyCodePatch((void *)(base_address + 0x6969), my_cool_patch, 6);
extern int BO3MacFix_DobbyCodePatch(void *address, uint8_t *buffer, uint32_t buffer_size);

// Hooks a given function in the game binary with the provided address, and
// outputs a stub for the 
// Example: BO3MacFix_DobbyHook((void *)(base_address + 0x6969), my_new_function, &my_old_function);
extern int BO3MacFix_DobbyHook(void *address, void *fake_func, void **out_origin_func);
```

I'll write a better example and guide for porting in the future, but here's
some things worth noting, both positive and negative:

* This version of the game has no Arxan, so it does not need a bypass.
* The compiler used for this version has a tendency to inline a few important
  functions, meaning they may have to be re-created by hand.
* Microsoft's Detours library will not work. BO3MacFix exports Dobby, but you
  can bundle your own copy of Dobby if you want.
* Clang and the macOS SDK require the use of more generic POSIX functions and
  types.
  For example, `DWORD` would need to be `uint32_t`, `CreateFileA` calls need
  to be `fopen` instead, etc.
* Your dylib **must** be x86_64. If you're using an Apple Silicon/ARM Mac for
  development, it will default to arm64. You have to specify `-march=x86_64`
  when compiling and linking the dylib.
* Havok Lua will try to call a function named `DllMain` *every time* loadlib is
  invoked. Don't make a DllMain. Use a dylib constructor.

If you want to get in touch with me to help with porting, or port your mod's
native directly, please leave a GitHub Issue letting me know what your mod is,
what it does and, if your mod is closed source, some way for me to get in
touch with you (e.g. Discord, Steam, Matrix)
