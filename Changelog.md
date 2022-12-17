## International Doom 6.1 (2022-??-??)

Clean installation of the distribution is recommended. You can still use your old config files and saves.

### Directory based wad autoload

Replaced `autoload_*_* config` variables with directory based autoload like in Crispy Doom (by Dasperal).

Set `autoload_root` config variable to the path to autoload root directory
or provide it with `-autoloadroot <dir>` command line parameter.  
Navigate to the specified directory, create a subdirectory with the name of wad (e.g. `doom.wad`, `nerve.wad`, etc.)
and place in that subdirectory PWADs and/or Dehacked patches you want to autoload after this wad.  
Autoload applied only for explicitly specified wads (e.g. IWAD or PWADs, loaded via `-file <path> ...` command line parameter).  
To disable autoload, use `-noautoload` command line parameter.

Loading order:
1) Explicitly specified wad
2) Associated internal resources
3) Associated autoloaded files in unspecified order
4) Next explicitly specified wad

### Technical improvements

* Updated SDL library to 2.26.0.
* Fixed renderer freeze after playing about ~30 consecutive hours.
* Fixed Antivirus false positives (by Dasperal).
  If your antivirus still detects viruses, report it to your antivirus maintainers as false positive.
* Suppressed interpolation of some objects for the first tic.
* Suppressed interpolation of instant-raising/lowering sectors (thanks @mikeday0 and @OpenRift412).
* Setting Default Skill Level no longer requires program restart.
* Updated `libsamplerate` to version 0.1.9-2 (by Dasperal).
* Due to previous update to SDL_mixer 2.6.1, removed no longer needed libraries that been replaced by internal SDL_mixer components:
  *  `libvorbis` and `libvorbisfile` replaced by `stb_vorbis` component of SDL_mixer.
  *  `libflac` replaced by `dr_flac` component of SDL_mixer.
  *  `libmpg123` replaced by `dr_mp3` component of SDL_mixer.

  And added `libopus` and `libopusfile` for OPUS audio support (by Dasperal).
* Replaced `libpng` and `zlib` libraries with the `miniz` library (by Dasperal).
* Removed no longer needed `libgcc_s_dw2-1.dll` from windows distribution (by Dasperal).
* Fixed crush on a window resize in Fedora Linux (by Dasperal).

### Bug fixes

* Fixed incorrect distance calculation in extreme heights for X/Y/Z sound attenuation axises.
* Bullet puffs no longer "slippering" from the floor to the closest wall in strict vanilla mode.
* To provide maximum compatibility with complicated mapping tricks, the following improvements have been removed from improved "Collision Physics":
  * Hexen-style collision with things.
  * Smooth sliding along diagonal two-sided blocking linedefs.
  * Removed wallrunning on S-N walls.
* Disabled interpolation for instant-raising/lowering sectors (Thanks mikeday0 and OpenRift412).
* Fixed internal demos playback didn't start while the user in a menu.

### Visual

* Blood now colorized via HSV if custom PLAYPAL is loaded.
* Weapon bobbing is now always interpolated.

### Menu

* Added back "Sampling frequency" menu item in the "Sound system" menu (by Dasperal).

### Physical

* Floating powerups feature now safe for demos and available in Strict mode.
* Renamed "Weapon bobbing while firing" feature to "Weapon attack alignment", added "Centered" option (thanks nickxcom).

### Automap

* Added option to select position of the statistics widget: "Top" or "Bottom".


## International Hexen 5.2 (2022-??-??)

Clean installation of the distribution is recommended. You can still use your old config files and saves.

### Directory based wad autoload

Replaced `autoload_*_* config` variables with directory based autoload like in Crispy Doom (by Dasperal).

Set `autoload_root` config variable to the path to autoload root directory
or provide it with `-autoloadroot <dir>` command line parameter.  
Navigate to the specified directory, create a subdirectory with the name of wad (e.g. `hexen.wad`, `hexdd.wad`, etc.)
and place in that subdirectory PWADs you want to autoload for this wad.  
Autoload applied only for explicitly specified wads (e.g. IWAD or PWADs, loaded via `-file <path> ...` command line parameter).  
To disable autoload, use `-noautoload` command line parameter.

Loading order:
1) Explicitly specified wad
2) Associated internal resources
3) Associated autoloaded files in unspecified order
4) Next explicitly specified wad

### Technical improvements

* Added `--version` command line parameter (by Dasperal).
* Updated SDL_mixer library to 2.6.1 (by Dasperal).
  Due to this, removed no longer needed libraries that been replaced by internal SDL_mixer components:
  *  `libvorbis` and `libvorbisfile` replaced by `stb_vorbis` component of SDL_mixer.
  *  `libflac` replaced by `dr_flac` component of SDL_mixer.
  *  `libmpg123` replaced by `dr_mp3` component of SDL_mixer.

  And added `libopus` and `libopusfile` for OPUS audio support.
* Updated SDL_net library to 2.2.0.
* Updated libogg and libmodplug libraries to versions bundled with SDL_mixer 2.6.1 (by Dasperal).
* Updated zlib library to 1.2.12 (by Dasperal).
* Removed `-debug` and `-debugfile` command line parameters (by Dasperal).
* Added `-map` alias for `-warp` command lime parameter and extend their syntax with `MAP<x>` which
  selects level by map number instead of hxvisit number (thanks GreenCake, by Dasperal).
* Added `-lang <lang>` command line parameter to force language on startup. Valid values are: `en`, `ru` (by Dasperal).
* Add `--help` (`-h`, `-help`, `/?`, `-?`) command line parameter which prints out all available command line parameters and their description.
  Affected by `-lang <lang>` (by Dasperal).
* (!!! TODO: `13d40d4` wasn't done for Hexen !!!) More performance improvements have been made to rendering and drawing functions.
* Added bash completion and Man pages on Linux (by Dasperal).
* Binaries on Linux now installed to `game` instead of `bin` (by Dasperal).
* Added component-based install when building from sources
  (See [CCOMPILING.MD](https://github.com/JNechaevsky/inter-doom/blob/master/COMPILING.md)) (by Dasperal).
* Updated SDL library to 2.26.0.
* Fixed renderer freeze after playing about ~30 consecutive hours.
* Fixed Antivirus false positives (by Dasperal).
  If your antivirus still detects viruses, report it to your antivirus maintainers as false positive.
* Updated `libsamplerate` to version 0.1.9-2 (by Dasperal).
* Replaced `libpng` and `zlib` libraries with the `miniz` library (by Dasperal).
* Removed no longer needed `libgcc_s_dw2-1.dll` from windows distribution (by Dasperal).

### Bug fixes

* Disabled interpolation for instant-raising/lowering sectors (Thanks mikeday0 and OpenRift412).

### Cheat codes

* Reimplemented `VERSION` cheat code (by Dasperal).

### Menu

* Added the "Skip artefact on 'use' while running" option in the "Controls" menu replacing removed `-artiskip` command line parameter (by Dasperal).
* Keybinding for "Detail level" was separated from "Suicide" and works as intended (by Dasperal).
* Added back "Sampling frequency" menu item in the "Sound system" menu (by Dasperal).


## International Heretic 6.0 (2022-??-??)

Clean installation of the distribution is recommended. You can still use your old config files and saves.

### Directory based wad autoload

Replaced `autoload_*_* config` variables with directory based autoload like in Crispy Doom (by Dasperal).

Set `autoload_root` config variable to the path to autoload root directory
or provide it with `-autoloadroot <dir>` command line parameter.  
Navigate to the specified directory, create a subdirectory with the name of wad (e.g. `heretic.wad`)
and place in that subdirectory PWADs and/or Hehacked patches you want to autoload for this wad.  
Autoload applied only for explicitly specified wads (e.g. IWAD or PWADs, loaded via `-file <path> ...` command line parameter).  
To disable autoload, use `-noautoload` command line parameter.

Loading order:
1) Explicitly specified wad
2) Associated internal resources
3) Associated autoloaded files in unspecified order
4) Next explicitly specified wad

### Demo compatibility restored

Full compatibility with "vanilla" demos now restored.
Demos recorded under Inter-Heretic are also playable in respective engines.

### Optional 100% vanilla game mechanics

There are numerous small bug fixes which sometimes affect game mechanics more or less.
Some of them are optional, but many are not, and previously was disabled only in `-vanilla` game mode.
Having dozens of micro-switches for all possible fixes was a no-go, so I've added one simple menu item,
available in the Gameplay section: "Game Mechanics: Strict vanilla mode".
By setting it to "on", all fixes will be disabled for retaining 100% original game mechanics.
No changes will be made to the values of "unsafe" gameplay options, they just be shaded to indicate their inactivity.

In more simple words: if you prefer accurate gameplay, set this option to "on".
If you prefer casual gameplay, then leave this option as "off".

Note: while demo playing or recording, all fixes are always disabled for compatibility reasons.

### New screen renderer: OpenGL ES 2.0

Or blitter, or backend, or scaling api, or whatever you prefer, available in the Rendering menu.
In practice, it is faster than usual Direct 3D and may give more FPS in both common usage and `-timedemo` benchmarking.
To make sure is it better for your system, you can try to run `-timedemo` benchmark with both renderers
and see which one is giving more average FPS.
Example of benchmarking command:
```
inter-heretic.exe -timedemo demo1
```

However, it has a notable limitation on Windows OS – it's not very friendly with screen capturing software.

### Technical improvements

* More performance improvements have been made to rendering and drawing functions.
* Added `--version` command line parameter (by Dasperal).
* Updated SDL_mixer library to 2.6.1 (by Dasperal).
  Due to this, removed no longer needed libraries that been replaced by internal SDL_mixer components:
  *  `libvorbis` and `libvorbisfile` replaced by `stb_vorbis` component of SDL_mixer.
  *  `libflac` replaced by `dr_flac` component of SDL_mixer.
  *  `libmpg123` replaced by `dr_mp3` component of SDL_mixer.

  And added `libopus` and `libopusfile` for OPUS audio support.
* Updated SDL_net library to 2.2.0.
* Updated libogg and libmodplug libraries to versions bundled with SDL_mixer 2.6.1 (by Dasperal).
* Updated zlib library to 1.2.12 (by Dasperal).
* Removed `-debug` and `-debugfile` command line parameters (by Dasperal).
* Added `-map` alias for `-warp` command lime parameter and extend their syntax with `E<x>M<y>` (thanks GreenCake, by Dasperal).
* Added `-lang <lang>` command line parameter to force language on startup. Valid values are: `en`, `ru` (by Dasperal).
* Add `--help` (`-h`, `-help`, `/?`, `-?`) command line parameter which prints out all available command line parameters and their description.
  Affected by `-lang <lang>` (by Dasperal).
* Added bash completion and Man pages on Linux (by Dasperal).
* Binaries on Linux now installed to `game` instead of `bin` (by Dasperal).
* Added component-based install when building from sources
  (See [CCOMPILING.MD](https://github.com/JNechaevsky/inter-doom/blob/master/COMPILING.md)) (by Dasperal).
* Updated SDL library to 2.26.0.
* Fixed renderer freeze after playing about ~30 consecutive hours.
* Fixed Antivirus false positives (by Dasperal).
  If your antivirus still detects viruses, report it to your antivirus maintainers as false positive.
* Sounds no longer played in `-nodraw` mode.
* Removed INTERCEPTS and SPECHIT limits.
* Updated `libsamplerate` to version 0.1.9-2 (by Dasperal).
* Replaced `libpng` and `zlib` libraries with the `miniz` library (by Dasperal).
* Removed no longer needed `libgcc_s_dw2-1.dll` from windows distribution (by Dasperal).

### Bug fixes

* [Linux] Fixed possible framebuffer overflow when drawing the automap background (thanks hfc2x).
* Fixed glitched translucency of Shadow Sphere pickup fog.
* Limited bonus palette time to 4 seconds.
  Game screen no longer stands yellow for a huge amount of time if a player picks up hundreds of items in a short time period.
* Disabled interpolation for instant-raising/lowering sectors (Thanks mikeday0 and OpenRift412).
* Fixed internal demos playback didn't start while the user in a menu.

### Demos

* Added demo fast-forward feature from Crispy Doom.
* Added demo progress bar and timer features from Crispy Doom.
* Spy mode (`F12`) now showing status bar and messages of chosen player.
* Command line parameter `-demoextend` no longer mandatory for demo playback.
* Added ability to pause demo playback. And unfortunately, internal demo playback is now unable to start while the menu is active.

### Multiplayer

* Fixed incorrect prayers coloring in netgame.
* Players who left the game no longer interpolated.
* Added missing "Player № left the game" message.
* Fixed wrong font in coop tally screen.
* Updated chat code:
  * Sent message is replicated locally, instead of "-message sent-" text.
  * Chat line no longer overlapped by level stats widgets.

### Gameplay

* Added "Default Skill Level" option (Thanks mikeday0).

### Visual

* Added "Window options" to "Rendering options" menu:
  * "Bordered window" with values "On" and "Off".
  * "Window size". Can be changed faster by holding the "Run" button.
  * "Window title" with values "Brief" and "Full".
  * "Always on top" with values "On" and "Off".
  * "Preserve window aspect ratio" with values "On" and "Off".
* Added the "Diminished lighting" option to the "Rendering options" menu.
* Fixed missing brightmaps on extra translucent columns.
* Added circular flowing effect to swirling liquids.
* Weapon bobbing is now always interpolated.

### Cheat codes

* Reimplemented `VERSION` cheat code (by Dasperal).

### Menu

* Added the "Skip artefact on 'use' while running" option in the "Controls" menu replacing removed `-noartiskip` command line parameter (by Dasperal).
* The main Menu behavior is now the same as in Doom; toggleables no longer opening the menu while playing demos.
* Fixed menu lock-up by pressing the mouse button.
* Fixed coloring of the gold strings broken after transition to HSV.
* Page numbers now colored gray.
* Added back "Sampling frequency" menu item in the "Sound system" menu (by Dasperal).

### Physical

* Renamed "Weapon bobbing while firing" feature to "Weapon attack alignment", added "Centered" option (thanks nickxcom).

### Automap

* Redrawing of map lines while player movement, panning and zooming now interpolated (thanks Roman Fomin).
* Fixed possible automap lines overflow/disappearing near the edges of huge maps (thanks Andrey Budko).
* `RAVMAP` cheat code working again, added extended colors and things now have their actual radius.
* Fixed player arrow jerking and wrong angle in netgame.
* Added option to select position of the statistics widget: "Top" or "Bottom".
* Added option to show level name in the statistics widget.


## International Doom 6.0.1 (2022-09-24)

### Bug fixes

* Fixed broken hitscan attacks in non-strict gameplay mode (thanks @nesper8).

### Improvements

* Improved texture alignment fix for Doom E2M4.
* Fixed false positive on [Virustotal](https://www.virustotal.com/) for `inter-doom.com` console wrapper for x64 version (by Dasperal).
* Improved brightmap of COMPUTE1 texture (thanks @NightFright2k19).
* Better synchronization code for animated textures and flats (thanks @jeffdoggett and @andrikpowell).
* On Linux, binaries now again installed to `bin` directory. Directory `games` isn't recognized by all distros (by Dasperal).


## International Doom 6.0 (2022-09-16)

Sixth anniversary of the project!
This is a new major version, with lots of performance and stability improvements,
with fully restored compatibility with vanilla demos (complevels 0-4) and 100% original game mechanics,
available in one simple menu item.

### Demo compatibility restored

Full compatibility with "vanilla" demos now restored.
This includes complevel-standards, recorded under original DOS executables
and famous demo-friendly source ports like Crispy Doom, PrBoom+ and DSDA Doom:
* **`0`** – Doom v1.2 
* **`1`** – Doom v1.666
* **`2`** – Doom v1.9
* **`3`** – Ultimate Doom
* **`4`** – Final Doom

Demos recorded under Inter-Doom are also playable in respective engines.

### Optional 100% vanilla game mechanics

There are numerous small bug fixes which sometimes affect game mechanics more or less.
Some of them are optional, but many are not, and previously was disabled only in `-vanilla` game mode.
Having dozens of micro-switches for all possible fixes was a no-go, so I've added one simple menu item,
available in the Gameplay section: "Game Mechanics: Strict vanilla mode".
By setting it to "on", all fixes will be disabled for retaining 100% original game mechanics.
No changes will be made to the values of "unsafe" gameplay options, they just be shaded to indicate their inactivity.

In more simple words: if you prefer accurate gameplay, set this option to "on".
If you prefer casual gameplay, then leave this option as "off".

Note: while demo playing or recording, all fixes are always disabled for compatibility reasons.

### New screen renderer: OpenGL ES 2.0

Or blitter, or backend, or scaling api, or whatever you prefer, available in the Rendering menu.
In practice, it is faster than usual Direct 3D and may give more FPS in both common usage and `-timedemo` benchmarking.
To make sure is it better for your system, you can try to run `-timedemo` benchmark with both renderers
and see which one is giving more average FPS.
Example of benchmarking command:
```
inter-doom.exe -timedemo demo1
```

However, it has a notable limitation on Windows OS – it's not very friendly with screen capturing software.

### Technical improvements

* Significant performance improvements have been made to level loading time and rendering functions.
* Slightly optimized memory consumption.
* Reduced loading time of vanilla levels with "Fix errors on vanilla maps" feature enabled.
* Port now supports `ANIMATED` and `SWITCHES` lumps (thanks Fabian Greffrath).
* Removed `MAXSPECIALCROSS` vanilla limit.
* Added `--version` command line parameter (by Dasperal).
* Updated SDL_mixer library to 2.6.1 (by Dasperal).
* Updated SDL_net library to 2.2.0.
* Updated libogg and libmodplug libraries to versions bundled with SDL_mixer 2.6.1 (by Dasperal).
* Updated zlib library to 1.2.12 (by Dasperal).
* Made `-nodehlump` command line parameter full alias of `-nodeh` (by Dasperal).
* Removed `-netdemo` command line parameter. Use `-solo-net` instead (by Dasperal).
* Added `-map` alias for `-warp` command lime parameter and extend their syntax 
  with `E<x>M<y>` for Doom and `MAP<x>` for Doom 2 (thanks GreenCake, by Dasperal).
* Added `-lang <lang>` command line parameter to force language on startup. Valid values are: `en`, `ru` (by Dasperal).
* Added `--help` (`-h`, `-help`, `/?`, `-?`) command line parameter which prints out all available command line parameters and their description.
  Affected by `-lang <lang>` (by Dasperal).
* Fixed Windows native MIDI transitions across level changes (thanks ceski-1).
* Added support for Doom 1 IWADs version 1.0 and 1.1.
* Added `-shorttics` command line parameter for playing with low turning resolution to emulate demo recording.
* Added bash completion and Man pages on Linux (by Dasperal).
* Binaries on Linux now installed to `game` instead of `bin` (by Dasperal).
* Added component-based install when building from sources
  (See [CCOMPILING.MD](https://github.com/JNechaevsky/inter-doom/blob/master/COMPILING.md)) (by Dasperal).
* Added `-complevel <0-4>` command line parameter.

### Bug fixes

* Fixed bug when the status bar background was turned into Tutti-Frutti effect. It was causing rare silent crashes as well.
* Fixed incorrect monster movement speeds provided in Dehacked patches. Notably in REKKR's Jackalope monsters.
* Fixed possible crash on drawing fuzzy sprites as translucent sprites. Notably in STRAIN's BFG ball explosion with enabled translucency. (thanks Daniil Petrov).
* Negative health is showing correctly when a player dies by voodoo doll kill.
* Fixed non-working brown/red color translation.

### Demos

* Restored full compatibility with Doom 1.2/1.25, 1.6/1.666, 1.9, Ultimate Doom and Final Doom demos (a.k.a. complevels 0, 1, 2, 3 and 4).
* Spy mode (`F12`) now showing status bar and messages of chosen player.
* Demo recording/playback timer now using HH:MM:SS.MS values.
* Fixed incorrect demo timer value and demo bar length for multiplayer demos (thanks Fabian Greffrath and Roman Fomin).
* Fixed incorrect length of demo progress bar in emulated 4:3 screen of wide screen mode.

### Multiplayer

* Level Time widget will be replaced with Timer if `-timer <n>` parameter is present.
* In Deathmatch mode full automap is revealed initially.
* Added interpolation and fixed incorrect angles for all players.
* Added support for color translation of "translucent" fuzz effect. Players with partial invisibility are now colored properly.

### Gameplay

* Level fixes: kept only small texture fixes and removed all others. Enabled feature now safe for demos and network games.
* Added an option to display disk icon activity on top of the screen.
* Dead monsters placed on maps now also can be randomly flipped.
* The blue and red Wolfenstein background is now shown only in original Doom II upon entering MAP31 and MAP32 respectively.
* Removed "Aggressive Lost Souls" features as an obscure.
* Added "Default Skill Level" option.

### Visual

* Further improvements have been made to animated glowing brightmaps (Flaming Barrel, Evil Eye and Floating Skull Rock objects):
  * Animation is now smoother.
  * Objects no longer unlit sometimes while wipe animation of game loading.
  * Safer code.
* Crushed monsters resurrected by Arch-Vile (a.k.a. "Ghost monsters")
  now more translucent and having less color saturation for more "ghostly" effect if "Colored blood and corpses" feature is enabled.
* Status bar weapon is no longer "shaking" for one frame while bobbing and toggling automap on/off.
* Improved contrast of CR_GREEN coloring translation table for better matching up of other colors.

### Status Bar

* Transparent sign FRAGS will appear in Deathmatch instead of ARMS.
* Face background representing player color in netgame again.
* Berserk pack no longer appearing on status bar with a background while active automap.

### Cheat codes

* Added `BUDDHA` cheat code (thanks Roman Fomin).
* Added `KILLEM` cheat code, which kills every monster on the level. `TNTEM` still here and doing the same thing, but it explodes monsters.
* Reimplemented `VERSION` cheat code (by Dasperal).

### Intermission screen

* Improved text skipping: double pressing of <kbd><b>ATTACK</b></kbd>/<kbd><b>USE</b></kbd> button no longer needed once the text is fully printed.

### Automap

* Redrawing of map lines while player movement, panning and zooming now interpolated (thanks Roman Fomin).
* Fixed possible automap lines overflow/disappearing near the edges of huge maps (thanks Andrey Budko).
* Things drawn by `IDDT` cheat now have their actual radius.

[**Previous versions**](https://github.com/JNechaevsky/inter-doom/wiki/Changelog-(previous-versions))
