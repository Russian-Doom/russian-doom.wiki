# Install and startup

**Minimal system requirements:**

* OS:
	* Microsoft Windows XP / Vista / 7 / 8.1 / 10 / 11 (32 or 64 bit editions)
	* Linux
* CPU:
	* Intel Celeron/Pentium III or higher
	* AMD Athlon or higher
* RAM: 256 MB or more
* Free disk space: 64 MB or more

**IWAD required to run games:**
```
Doom Shareware ................................ DOOM1.WAD
Doom / Ultimate DOOM .......................... DOOM.WAD
SIGIL ......................................... DOOM.WAD + SIGIL.WAD
DOOM II: Hell on Earth ........................ DOOM2.WAD
DOOM II: No Rest for the Living ............... DOOM2.WAD + NERVE.WAD
Final DOOM: TNT Evilution ..................... TNT.WAD
Final DOOM: Plutonia Experimant ............... PLUTONIA.WAD
Freedoom: Phase 1 ............................. FREEDOOM1.WAD
Freedoom: Phase 2 ............................. FREEDOOM2.WAD
Heretic Beta / Shareware ...................... HERETIC1.WAD
Heretic / Shadows of the Serpent Riders ....... HERETIC.WAD
Hexen Demo / Hexen ............................ HEXEN.WAD
Hexen: Deathkings of the Dark Citadel ......... HEXEN.WAD + HEXDD.WAD
```

_Note that HACX, Strife and Chex Quest are not translated and not supported._

**Where to get official IWADs?**

Since these games may not be classificated as "Abandonware", they may be purchased legally in the following stores:

* Steam: http://store.steampowered.com
* GOG.com: https://www.gog.com

**Where to place IWADs?**

IWADs is necessary to be placed in root folder with executable files.

**How to start the game?**

There are few ways to start:

1) Command line parameter `-iwad`. Example of launching DOOM II: `inter-doom –iwad DOOM2.WAD`
2) Creating of batch files according the analogy of the order above.

No need to use `-file` for loading Russian resources, port will load them by itself, according to launched game, and it's version.

**Note:**
* Wad "Sigil" is starting through `-file`, i.e.: `inter-doom -file sigil.wad`.
* Addon "No Rest for the Living" is starting through `-file`, i.e.: `inter-doom -file nerve.wad`.
* Addon "Hexen: Deathkings of the Dark Citadel" is starting through `-file`, i.e.: `inter-hexen -file hexdd.wad`.


## Directory based wad autoload

Set `autoload_root` config variable to the path to autoload root directory or provide it with `-autoloadroot <dir>` command line parameter.  
Navigate to the specified directory, create a subdirectory with the name of wad (e.g. `doom.wad`, `nerve.wad`, etc.)
and place in that subdirectory PWADs and/or Dehacked patches you want to autoload after this wad.  
Autoload applied only for explicitly specified wads (e.g. IWAD or PWADs, loaded via `-file <path> ...` command line parameter).  
To disable autoload, use `-noautoload` command line parameter.

Loading order:
1) Explicitly specified wad
2) Associated internal resources
3) Associated autoloaded files in unspecified order
4) Next explicitly specified wad
