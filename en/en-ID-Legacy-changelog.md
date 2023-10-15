[**Modern RD versions**](en-Changelog.md)


## International Doom 6.2.1, Heretic 6.1.1, Hexen 6.0.1 (2023-01-17)

* Fixed broken color translation indexes, causing colored blood and menu sliders using wrong colors (by @Dasperal, thanks @Meerschweinmann).


## International Doom 6.2 (2023-01-15)

**Rendering**

* Implemented support for "quad resolution" which represents 1280x800 screen resolution. Can be set in Rendering / Rendering Resolution, values are:
	* Low: classic 320x200
	* Middle: crispy 640x400
	* High: new 1280x800

  Note: in-game detail toggling by pressing `F5` no longer available and was replaced with "Background detail level",
  which toggling detail level of tiled graphics like status bar and intermission/finale text backgrounds.

**Technical improvements**

* Updated SDL library to 2.26.2.

**Gameplay**

* Added support for `-coop_spawns` command line parameter, which will spawn items and enemies from netgame in single player game (thanks AwesomeSphere).

**Bug fixes**

* Fixed floating powerups hopping for 1st tic at level or save game loading.


## International Heretic 6.1 (2023-01-15)

**Rendering**

* Implemented support for "quad resolution" which represents 1280x800 screen resolution. Can be set in Rendering / Rendering Resolution, values are:
	* Low: classic 320x200
	* Middle: crispy 640x400
	* High: new 1280x800

  Note: in-game detail toggling by pressing `F5` no longer available and was replaced with "Background detail level",
  which toggling detail level of tiled graphics like status bar and finale text backgrounds.

**Technical improvements**

* Updated SDL library to 2.26.2.
* Internal resources now installed to `/usr/(local/)/share/inter-heretic` on Linux.
* Removed `MAX_MACE_SPOTS` limit (By Dasperal, Thanks theleo_ua).

**Gameplay**

* Added support for `-coop_spawns` command line parameter, which will spawn items and enemies from netgame in single player game (thanks AwesomeSphere).


## International Hexen 6.0 (2023-01-15)

Clean installation of the distribution is recommended. You can still use your old config files and saves.

Please note: this version doesn't provide full support for demos and optional 100% original game mechanics.

**Directory based wad autoload**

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

**Rendering**

* Implemented support for "quad resolution" which represents 1280x800 screen resolution. Can be set in Rendering / Rendering Resolution, values are:
	* Low: classic 320x200
	* Middle: crispy 640x400
	* High: new 1280x800

  Note: in-game detail toggling by pressing `F5` no longer available and was replaced with "Background detail level",
  which toggling detail level of tiled graphics like status bar and intermission/finale text backgrounds.

**New screen renderer: OpenGL ES 2.0**

Or blitter, or backend, or scaling api, or whatever you prefer, available in the Rendering menu.
In practice, it is faster than usual Direct 3D and may give more FPS in both common usage and `-timedemo` benchmarking.
To make sure is it better for your system, you can try to run `-timedemo` benchmark with both renderers
and see which one is giving more average FPS.
Example of benchmarking command:
```
inter-hexen.exe -timedemo demo1
```

However, it has a notable limitation on Windows OS – it's not very friendly with screen capturing software.

**Technical improvements**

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
* More performance improvements have been made to rendering and drawing functions.
* Added bash completion and Man pages on Linux (by Dasperal).
* Added component-based install when building from sources
  (See [CCOMPILING.MD](https://github.com/Russian-Doom/russian-doom/blob/master/COMPILING.md)) (by Dasperal).
* Updated SDL library to 2.26.2.
* Fixed renderer freeze after playing about ~30 consecutive hours.
* Fixed Antivirus false positives (by Dasperal).
  If your antivirus still detects viruses, report it to your antivirus maintainers as false positive.
* Updated `libsamplerate` to version 0.1.9-2 (by Dasperal).
* Replaced `libpng` and `zlib` libraries with the `miniz` library (by Dasperal).
* Removed no longer needed `libgcc_s_dw2-1.dll` from windows distribution (by Dasperal).
* Internal resources now installed to `/usr/(local/)/share/inter-hexen` on Linux.

**Bug fixes**

* Disabled interpolation for instant-raising/lowering sectors (Thanks mikeday0 and OpenRift412).
* Fixed broken triggers on MAP48 "Constable's Gate" of "Hexen: Deathkings of the Dark Citadel" (Thanks xX_Lol6_Xx at DoomWorld forums).

**Cheat codes**

* Reimplemented `VERSION` cheat code (by Dasperal).

**Menu**

* Added the "Skip artefact on 'use' while running" option in the "Controls" menu replacing removed `-artiskip` command line parameter (by Dasperal).
* Keybinding for "Detail level" was separated from "Suicide" and works as intended (by Dasperal).
* Added back "Sampling frequency" menu item in the "Sound system" menu (by Dasperal).

**Gameplay**

* Added "Assembled Weapon Widget" feature, which will show fourth weapon pieces in a transparent status bar.
  Available in the Gameplay / Status Bar section (thanks @WhiteMagicRaven).


## International Doom 6.1 (2022-12-31)

Clean installation of the distribution is recommended. You can still use your old config files and saves.

**Directory based wad autoload**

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

**Technical improvements**

* Updated SDL library to 2.26.1.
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

**Bug fixes**

* Fixed incorrect distance calculation in extreme heights for X/Y/Z sound attenuation axises.
* Bullet puffs no longer "slippering" from the floor to the closest wall in strict vanilla mode.
* To provide maximum compatibility with complicated mapping tricks, the following improvements have been removed from improved "Collision Physics":
	* Hexen-style collision with things.
	* Smooth sliding along diagonal two-sided blocking linedefs.
	* Removed wallrunning on S-N walls.
* Disabled interpolation for instant-raising/lowering sectors (Thanks mikeday0 and OpenRift412).
* Fixed internal demos playback didn't start while the user in a menu.

**Visual**

* Blood now colorized via HSV if custom PLAYPAL is loaded.
* Weapon bobbing is now always interpolated.

**Menu**

* Added back "Sampling frequency" menu item in the "Sound system" menu (by Dasperal).

**Physical**

* Floating powerups feature now safe for demos and available in Strict mode.
* Renamed "Weapon bobbing while firing" feature to "Weapon attack alignment", added "Centered" option (thanks nickxcom).

**Automap**

* Added option to select position of the statistics widget: "Top" or "Bottom".


## International Heretic 6.0 (2022-12-31)

Clean installation of the distribution is recommended. You can still use your old config files and saves.

**Directory based wad autoload**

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

**Demo compatibility restored**

Full compatibility with "vanilla" demos now restored.
Demos recorded under Inter-Heretic are also playable in respective engines.

**Optional 100% vanilla game mechanics**

There are numerous small bug fixes which sometimes affect game mechanics more or less.
Some of them are optional, but many are not, and previously was disabled only in `-vanilla` game mode.
Having dozens of micro-switches for all possible fixes was a no-go, so I've added one simple menu item,
available in the Gameplay section: "Game Mechanics: Strict vanilla mode".
By setting it to "on", all fixes will be disabled for retaining 100% original game mechanics.
No changes will be made to the values of "unsafe" gameplay options, they just be shaded to indicate their inactivity.

In more simple words: if you prefer accurate gameplay, set this option to "on".
If you prefer casual gameplay, then leave this option as "off".

Note: while demo playing or recording, all fixes are always disabled for compatibility reasons.

**New screen renderer: OpenGL ES 2.0**

Or blitter, or backend, or scaling api, or whatever you prefer, available in the Rendering menu.
In practice, it is faster than usual Direct 3D and may give more FPS in both common usage and `-timedemo` benchmarking.
To make sure is it better for your system, you can try to run `-timedemo` benchmark with both renderers
and see which one is giving more average FPS.
Example of benchmarking command:
```
inter-heretic.exe -timedemo demo1
```

However, it has a notable limitation on Windows OS – it's not very friendly with screen capturing software.

**Technical improvements**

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
  (See [CCOMPILING.MD](https://github.com/Russian-Doom/russian-doom/blob/master/COMPILING.md)) (by Dasperal).
* Updated SDL library to 2.26.1.
* Fixed renderer freeze after playing about ~30 consecutive hours.
* Fixed Antivirus false positives (by Dasperal).
  If your antivirus still detects viruses, report it to your antivirus maintainers as false positive.
* Sounds no longer played in `-nodraw` mode.
* Removed INTERCEPTS and SPECHIT limits.
* Updated `libsamplerate` to version 0.1.9-2 (by Dasperal).
* Replaced `libpng` and `zlib` libraries with the `miniz` library (by Dasperal).
* Removed no longer needed `libgcc_s_dw2-1.dll` from windows distribution (by Dasperal).

**Bug fixes**

* [Linux] Fixed possible framebuffer overflow when drawing the automap background (thanks hfc2x).
* Fixed glitched translucency of Shadow Sphere pickup fog.
* Limited bonus palette time to 4 seconds.
  Game screen no longer stands yellow for a huge amount of time if a player picks up hundreds of items in a short time period.
* Disabled interpolation for instant-raising/lowering sectors (Thanks mikeday0 and OpenRift412).
* Fixed internal demos playback didn't start while the user in a menu.

**Demos**

* Added demo fast-forward feature from Crispy Doom.
* Added demo progress bar and timer features from Crispy Doom.
* Spy mode (`F12`) now showing status bar and messages of chosen player.
* Command line parameter `-demoextend` no longer mandatory for demo playback.
* Added ability to pause demo playback. And unfortunately, internal demo playback is now unable to start while the menu is active.

**Multiplayer**

* Fixed incorrect prayers coloring in netgame.
* Players who left the game no longer interpolated.
* Added missing "Player № left the game" message.
* Fixed wrong font in coop tally screen.
* Updated chat code:
	* Sent message is replicated locally, instead of "-message sent-" text.
	* Chat line no longer overlapped by level stats widgets.

**Gameplay**

* Added "Default Skill Level" option (Thanks mikeday0).

**Visual**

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

**Cheat codes**

* Reimplemented `VERSION` cheat code (by Dasperal).

**Menu**

* Added the "Skip artefact on 'use' while running" option in the "Controls" menu replacing removed `-noartiskip` command line parameter (by Dasperal).
* The main Menu behavior is now the same as in Doom; toggleables no longer opening the menu while playing demos.
* Fixed menu lock-up by pressing the mouse button.
* Fixed coloring of the gold strings broken after transition to HSV.
* Page numbers now colored gray.
* Added back "Sampling frequency" menu item in the "Sound system" menu (by Dasperal).

**Physical**

* Renamed "Weapon bobbing while firing" feature to "Weapon attack alignment", added "Centered" option (thanks nickxcom).

**Automap**

* Redrawing of map lines while player movement, panning and zooming now interpolated (thanks Roman Fomin).
* Fixed possible automap lines overflow/disappearing near the edges of huge maps (thanks Andrey Budko).
* `RAVMAP` cheat code working again, added extended colors and things now have their actual radius.
* Fixed player arrow jerking and wrong angle in netgame.
* Added option to select position of the statistics widget: "Top" or "Bottom".
* Added option to show level name in the statistics widget.


## International Doom 6.0.1 (2022-09-24)

**Bug fixes**

* Fixed broken hitscan attacks in non-strict gameplay mode (thanks @nesper8).

**Improvements**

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

**Demo compatibility restored**

Full compatibility with "vanilla" demos now restored.
This includes complevel-standards, recorded under original DOS executables
and famous demo-friendly source ports like Crispy Doom, PrBoom+ and DSDA Doom:
* **`0`** – Doom v1.2
* **`1`** – Doom v1.666
* **`2`** – Doom v1.9
* **`3`** – Ultimate Doom
* **`4`** – Final Doom

Demos recorded under Inter-Doom are also playable in respective engines.

**Optional 100% vanilla game mechanics**

There are numerous small bug fixes which sometimes affect game mechanics more or less.
Some of them are optional, but many are not, and previously was disabled only in `-vanilla` game mode.
Having dozens of micro-switches for all possible fixes was a no-go, so I've added one simple menu item,
available in the Gameplay section: "Game Mechanics: Strict vanilla mode".
By setting it to "on", all fixes will be disabled for retaining 100% original game mechanics.
No changes will be made to the values of "unsafe" gameplay options, they just be shaded to indicate their inactivity.

In more simple words: if you prefer accurate gameplay, set this option to "on".
If you prefer casual gameplay, then leave this option as "off".

Note: while demo playing or recording, all fixes are always disabled for compatibility reasons.

**New screen renderer: OpenGL ES 2.0**

Or blitter, or backend, or scaling api, or whatever you prefer, available in the Rendering menu.
In practice, it is faster than usual Direct 3D and may give more FPS in both common usage and `-timedemo` benchmarking.
To make sure is it better for your system, you can try to run `-timedemo` benchmark with both renderers
and see which one is giving more average FPS.
Example of benchmarking command:
```
inter-doom.exe -timedemo demo1
```

However, it has a notable limitation on Windows OS – it's not very friendly with screen capturing software.

**Technical improvements**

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
  (See [CCOMPILING.MD](https://github.com/Russian-Doom/russian-doom/blob/master/COMPILING.md)) (by Dasperal).
* Added `-complevel <0-4>` command line parameter.

**Bug fixes**

* Fixed bug when the status bar background was turned into Tutti-Frutti effect. It was causing rare silent crashes as well.
* Fixed incorrect monster movement speeds provided in Dehacked patches. Notably in REKKR's Jackalope monsters.
* Fixed possible crash on drawing fuzzy sprites as translucent sprites. Notably in STRAIN's BFG ball explosion with enabled translucency. (thanks Daniil Petrov).
* Negative health is showing correctly when a player dies by voodoo doll kill.
* Fixed non-working brown/red color translation.

**Demos**

* Restored full compatibility with Doom 1.2/1.25, 1.6/1.666, 1.9, Ultimate Doom and Final Doom demos (a.k.a. complevels 0, 1, 2, 3 and 4).
* Spy mode (`F12`) now showing status bar and messages of chosen player.
* Demo recording/playback timer now using HH:MM:SS.MS values.
* Fixed incorrect demo timer value and demo bar length for multiplayer demos (thanks Fabian Greffrath and Roman Fomin).
* Fixed incorrect length of demo progress bar in emulated 4:3 screen of wide screen mode.

**Multiplayer**

* Level Time widget will be replaced with Timer if `-timer <n>` parameter is present.
* In Deathmatch mode full automap is revealed initially.
* Added interpolation and fixed incorrect angles for all players.
* Added support for color translation of "translucent" fuzz effect. Players with partial invisibility are now colored properly.

**Gameplay**

* Level fixes: kept only small texture fixes and removed all others. Enabled feature now safe for demos and network games.
* Added an option to display disk icon activity on top of the screen.
* Dead monsters placed on maps now also can be randomly flipped.
* The blue and red Wolfenstein background is now shown only in original Doom II upon entering MAP31 and MAP32 respectively.
* Removed "Aggressive Lost Souls" features as an obscure.
* Added "Default Skill Level" option.

**Visual**

* Further improvements have been made to animated glowing brightmaps (Flaming Barrel, Evil Eye and Floating Skull Rock objects):
	* Animation is now smoother.
	* Objects no longer unlit sometimes while wipe animation of game loading.
	* Safer code.
* Crushed monsters resurrected by Arch-Vile (a.k.a. "Ghost monsters")
  now more translucent and having less color saturation for more "ghostly" effect if "Colored blood and corpses" feature is enabled.
* Status bar weapon is no longer "shaking" for one frame while bobbing and toggling automap on/off.
* Improved contrast of CR_GREEN coloring translation table for better matching up of other colors.

**Status Bar**

* Transparent sign FRAGS will appear in Deathmatch instead of ARMS.
* Face background representing player color in netgame again.
* Berserk pack no longer appearing on status bar with a background while active automap.

**Cheat codes**

* Added `BUDDHA` cheat code (thanks Roman Fomin).
* Added `KILLEM` cheat code, which kills every monster on the level. `TNTEM` still here and doing the same thing, but it explodes monsters.
* Reimplemented `VERSION` cheat code (by Dasperal).

**Intermission screen**

* Improved text skipping: double pressing of <kbd><b>ATTACK</b></kbd>/<kbd><b>USE</b></kbd> button no longer needed once the text is fully printed.

**Automap**

* Redrawing of map lines while player movement, panning and zooming now interpolated (thanks Roman Fomin).
* Fixed possible automap lines overflow/disappearing near the edges of huge maps (thanks Andrey Budko).
* Things drawn by `IDDT` cheat now have their actual radius.


## International Doom 5.3 (2022-06-12)

**Technical improvements**

* Upgraded brightmaps to use colors from game palette to provide better mod compatibility
  with custom COLORMAPs (thanks Brad Harding and Fabian Greffrath).
  Additionally, animated brightmaps of light sources.
* Fixed bug with MIDI music still playing when music volume is set to 0 (by Dasperal).
* Fixed bug with mouse acceleration slider can exit min/max limit (by Dasperal).
* Fixed bug with value of `libsamplerate_scale` being set to 0 due to locale mishap (by Fabian Greffrath).
* Enabled sound precaching when `libsamplerate` is disabled or not compiled.
  This prevents nasty hick-ups during playing (by Fabian Greffrath, thanks vanfanel).
* Upgraded graphical patches coloring to HSV algorithm (thanks Fabian Greffrath and Paul Haeberli).
* Completely rewritten status bar and messages system for simpler and hopefully faster implementation
  (thanks Raven Software for general idea and bits of code).
* Updated SDL library to version 2.0.22.
* Removed support of legacy config format used in versions before 5.1.
  If you previously used legacy version firstly update to one of the intermediate versions (by Dasperal).
* Enhanced keybindings system (by Dasperal).
	* Added support for all scancodes available in SDL. This should add ability to bind every possible button.
	* Changed config representation of the NumPad Del key. **Check your settings**.
	* Allowed to input characters from numpad in `vanilla_keyboard_mapping` mode.
	* Added key bindings for previously hardcoded shortcuts.
	* Implemented sections for keybindings previously present in Setup.
	  This allows to bind different functions to one key if those functions aren't simultaneously available in game.
		* Due to the initial error in the selection of default bindings, this update may cause changes
		  in the bindings of map functions and multiplayer chat functions if you used them. **Check your settings**.
	* Added "Reset controls..." menu item on the last page of "Customize controls" menu.
	  Two default control schemas available: Recommended and Original.
	* Added default key bindings for gamepad.
* Windows 11: Disabled rounding of game window corners (thanks Dasperal, Roman Fomin, kmeaw).
* Fixed crash on shutdown under Linux if fullscreen was enabled (by Dasperal).
* Fixed capitalization of result message of `-timedemo` (by Dasperal).

**Gameplay Features**

* Added new various crosshair types and ability to set translucency.
* Shortened "Kills/Items/Secret" HUD widget to "K/I/S", skill level showing now optional (thanks NightFright).
  Additionally, coloring logic improved and coloring is now on by default.
* Renamed "Swirling liquids" feature to "Liquids animation", added flowing and scrolling effect to liquids
  on vanilla maps of Doom 1, Doom 2, TNT and Plutonia.
* Specters no longer bleeds fuzzy blood by default, but fuzzy blood can be set back by setting "on+fuzz" in Colored Blood feature.
* Extended thing colors by `IDDT` cheat code:
	* Alive monsters now colored red.
	* Lost Souls and explosive barrels are colored yellow.
	* Consumables are colored green.
	* The rest of things are colored gray.

**Bug fixes**

* Fixed pickup inability in `-vanilla` mode in some rare instances.


## International Heretic 5.2 (2022-06-12)

* Upgraded brightmaps to use colors from game palette to provide better mod compatibility
  with custom COLORMAPs (thanks Brad Harding and Fabian Greffrath).
* Scrolling of floor textures now interpolated. Engine now can scroll even 64x64 floor textures properly.
* Removed ambient sound limit (thanks Fabian Greffrath).
* Fixed bug with MIDI music still playing when music volume is set to 0 (by Dasperal).
* Fixed bug with mouse acceleration slider can exit min/max limit (by Dasperal).
* Fixed bug with value of `libsamplerate_scale` being set to 0 due to locale mishap (by Fabian Greffrath).
* Enabled sound precaching when `libsamplerate` is disabled or not compiled.
  This prevents nasty hick-ups during playing (by Fabian Greffrath, thanks vanfanel).
* Upgraded graphical patches coloring to HSV algorithm (thanks Fabian Greffrath and Paul Haeberli).
* Updated SDL library to version 2.0.22.
* Removed support of legacy config format used in versions before 5.1.
  If you previously used legacy version firstly update to 5.1 (by Dasperal).
* Enhanced keybindings system (by Dasperal).
	* Added support for all scancodes available in SDL. This should add ability to bind every possible button.
	* Changed config representation of the NumPad Del key. **Check your settings**.
	* Allowed to input characters from numpad in `vanilla_keyboard_mapping` mode.
	* Added key bindings for previously hardcoded shortcuts.
	* Implemented sections for keybindings previously present in Setup.
	  This allows to bind different functions to one key if those functions aren't simultaneously available in game.
		* Due to the initial error in the selection of default bindings, this update may cause changes
		  in the bindings of map functions and multiplayer chat functions if you used them. **Check your settings**.
	* Added "Reset controls..." menu item on the last page of "Customize controls" menu.
	  Two default control schemas available: Recommended and Original.
	* Added default key bindings for gamepad.
* Fixed bug with gamepad axes wasn't scaled (by Dasperal).
* Windows 11: Disabled rounding of game window corners (thanks Dasperal, Roman Fomin, kmeaw).
* Fixed crash on shutdown under Linux if fullscreen was enabled (by Dasperal).
* Fixed capitalization of result message of `-timedemo` (by Dasperal).
* Fixed potential crash while drawing some sprites with "Extra Translucency" feature disabled (thanks hfc2x).

**Gameplay Features**

* Shortened "Kills/Items/Secret" HUD widget to "K/I/S", skill level showing now optional (thanks NightFright).
  Additionally, added coloring feature.


## International Hexen 5.1 (2022-06-12)

**Technical improvements**

* Upgraded brightmaps to use colors from game palette to provide better mod compatibility
  with custom COLORMAPs (thanks Brad Harding and Fabian Greffrath).
* Fixed potential crash while drawing some sprites with "Extra Translucency" feature disabled (thanks hfc2x).
* Reduced startup time if no custom `PLAYPAL` is loaded.
* Added mouse movement smoothing while running uncapped framerate mode (thanks Michael Day).
* Removed `MAX_ANIM_DEFS` (amount of defined textures in `ANIMDEFS` lump) vanilla limit (thanks Fabian Greffrath).
* Removed `MAX_FRAME_DEFS` (amount of texture animation frames in `ANIMDEFS` lump ) vanilla limit.
* Fixed bug with MIDI music still playing when music volume is set to 0 (by Dasperal).
* Fixed bug with value of `libsamplerate_scale` being set to 0 due to locale mishap (by Fabian Greffrath).
* Enabled sound precaching when `libsamplerate` is disabled or not compiled.
  This prevents nasty hick-ups during playing (by Fabian Greffrath, thanks vanfanel).
* Upgraded graphical patches coloring to HSV algorithm (thanks Fabian Greffrath and Paul Haeberli).
* Updated SDL library to version 2.0.22.
* Removed support of legacy config format used in versions before 5.0.
  If you previously used legacy version firstly update to 5.0 (by Dasperal).
* Enhanced keybindings system (by Dasperal).
	* Added support for all scancodes available in SDL. This should add ability to bind every possible button.
	* Changed config representation of the NumPad Del key. **Check your settings**.
	* Allowed to input characters from numpad in `vanilla_keyboard_mapping` mode.
	* Added key bindings for previously hardcoded shortcuts.
	* Implemented sections for keybindings previously present in Setup.
	  This allows to bind different functions to one key if those functions aren't simultaneously available in game.
		* Due to the initial error in the selection of default bindings, this update may cause changes
		  in the bindings of map functions and multiplayer chat functions if you used them. **Check your settings**.
	* Added "Reset controls..." menu item on the last page of "Customize controls" menu.
	  Two default control schemas available: Recommended and Original.
	* Added default key bindings for gamepad.
* Fixed bug with gamepad axes wasn't scaled (by Dasperal).
* Windows 11: Disabled rounding of game window corners (thanks Dasperal, Roman Fomin, kmeaw).
* Fixed crash on shutdown under Linux if fullscreen was enabled (by Dasperal).

**Rendering**

* Scrolling of sky textures now interpolated.
* Scrolling of wall textures now interpolated.
* Scrolling of floor textures now interpolated. Engine now can scroll even 64x64 floor textures properly.
* Moving polyobjects now interpolated (thanks Michael Day).
* Earthquake now properly interpolated, fixed missing effect in capped (35 fps) mode (thanks Michael Day).
* Glitter bridge orbit now much smoother.
* Wooden spike raising/lowering animation now interpolated.

**Game Mechanics**

* Player now fly up by pressing jump key while active Wings of Wrath (thanks Dasperal).
* Improved falling leafs (id 113) physics. Now they:
	* Can fly down from tall ledges.
	* No longer stuck in non-shootable objects.
	* Flowing and sinking in water/sludge, disappearing in lava floors.

**Menu**

* Implemented messages colorization.
* Implemented random player class selection.
* Added Mouse acceleration and threshold adjustment sliders into Controls menu (thanks RICALHO MILOS).

**Gameplay Features**

* Implemented "Fix errors on vanilla maps" feature, which will fix various texture misalignments on original Hexen and Death Kings maps.
* Added "Swirling liquids" feature.
* Implemented "Imitate player's breathing" feature.
* Implement various crosshairs types.

**Automap**

* Crosshair now appearing in the center of the screen when automap isn't following player.
* Implemented variable grid size.
* Implemented variable marks color.


## International Doom 5.2.1 (2022-03-08)

* Fixed incorrect distance calculation for sound volume, which was causing sounds always play in full volume.
* Reduced startup time if no custom `PLAYPAL` is loaded.
* Implemented new feature "Imitate player's breathing" (available in Gameplay Features / Gameplay menu).
* Added mouse movement smoothing while running uncapped framerate mode (thanks Michael Day).


## International Heretic 5.1.1 (2022-03-08)

* Fixed potential crash while drawing some sprites with "Extra Translucency" feature disabled (thanks hfc2x).
* Crosshair now appearing in the center of the screen when automap isn't following player.
* Reduced startup time if no custom `PLAYPAL` is loaded.
* Implemented new feature "Imitate player's breathing" (available in Gameplay Features / Gameplay menu).
* Added mouse movement smoothing while running uncapped framerate mode (thanks Michael Day).


## International Doom 5.2 (2022-02-26)

**Attention:** save games from previous versions aren't compatible with this version.

* FPS Limit slider can be scrolled faster by holding the "Run" button.
* Music set by `IDMUS` cheat code now written into saved game.
* Improved Automap functions:
	* Removed marks limit.
	* Marks are now stored in saved game.
	* Panning/zooming speed can be increased by holding the "Run" button.
	* Replaced "Clear all marks" action with "Clear last mark" action. To clear all marks use the "Clear last mark" action while holding the "Run" button.
	* Added option for changing marks color in Automap options menu.
	* Added option for changing background opacity of overlay mode in Automap options menu.
	* Fixed broken line drawing after starting the game in non-widescreen mode and bordered view.
* Resurrected or respawned monsters are no longer counted as killed monsters but appear in kills statistics counter as extra kills.
* Save/Load slots can again be chosen by pressing a number key.
* The sound behavior of the Save/Load menu now more corresponds to the original game.
* Updated Level Brightness feature with new brightness levels (thanks Fabian Greffrath).
* Fixed potential crash upon exit on macOS with Retina displays (thanks Gibbon).
* The default language on non-Windows OSes is changed to English. On Windows, it is still determined by the system locale.
* Updated SDL library to version 2.0.20.
* Updated SDL_Mixer library to revision [6845d9f](https://github.com/libsdl-org/SDL_mixer/commit/6845d9f3cb3f35542f1ec7e74dba6b30bf968959).
* Fixed a bug when GUS music was not able to play if a full port path was containing spaces.
  Linux distros with the old SDL_Mixer library still have this problem.
* Added support for UTF-8 characters in paths. **Any paths in the config file must be in UTF-8.**


## International Heretic 5.1 (2022-02-26)

**Attention:** save games from previous versions aren't compatible with this version.

**Technical improvements**

* **For Linux users:** Changed Cmake option for building portable version,
  see [COMPILING.MD](https://github.com/Russian-Doom/russian-doom/blob/heretic-5.1/COMPILING.md#step-21-building-with-cmake-1) for more information.
* Removed graphical startup.
* Fixed a bug when MIDI and GUS music was not able to play if a full port path was containing spaces.
  Linux distros with the old SDL_Mixer library still have this problem.
* Equalized music volume of all available synthesizers (by Dasperal).
* Added `-response <path>` command line parameter as alternative to `@<filename>` syntax for specifying response file (by Dasperal).
* Added support for autoloading GOG.com release of Heretic.
* Removed CPU renderer from menu and config, but it's still available as a fallback.
* Removed `-extraconfig <path>` command line parameter, `-config <path>` should be used instead (by Dasperal).
* Changed config file format. Config in the old format will be converted to the new one automatically.
  **Support of the old format will be removed in the next version** (by Dasperal).
* Fixed bug with some actions weren't working when bound to mouse wheel scroll (by Dasperal).
* Extended gamepad support (by Dasperal).
	* Analog value of an axis now represents the percentage of the player's max speed applied on this game tick.
	* Added sensitivity slider for each gamepad axis. The analog value of an axis is multiplied by the number
	  based on the value of the sensitivity slider. Sensitivity 8 means multiplication by 1.0 and sensitivity 16 means multiplication by 2.0.
	* Added dead zone slider for each gamepad axis. It determines the percentage of the analog value range around 0 treated as 0.
	* Axes now can be treated as buttons and used in keybinds.
	* Added support for simultaneous use of multiple controllers. Controllers are distinguished based on their GUID.
	* If your controller is not supported by SDL you can use [SDL2 Gamepad Tool](https://generalarcade.com/gamepadtool/)
	  to add mapping for your controller via an environment variable.
* Added ability to resize the window by changing only its width or height (by Dasperal).
* Midiproc program for playing MIDI and digital music is no longer needed (thanks Roman Formin).
* The default language on non-Windows OSes is changed to English. On Windows, it is still determined by the system locale.
* Fixed potential crash upon exit on macOS with Retina displays (thanks Gibbon).
* Slightly improved window resizing: it's content now redrawing while resizing, not after mouse button release.
* Updated SDL library to version 2.0.20.
* Updated SDL_Mixer library to revision [6845d9f](https://github.com/libsdl-org/SDL_mixer/commit/6845d9f3cb3f35542f1ec7e74dba6b30bf968959).
* Improved compatibility with Windows 11.
* Implemented simple speaker test, available in Sound System menu.
* The hot switching of Sound effects, Music, and Sampling Rate was removed, as it led to a distortion of the sound.
* Added support for UTF-8 characters in paths. **Any paths in the config file must be in UTF-8.**

**Renderer**

* An improved, darker palette no longer using custom palette lump (thanks Brad Harding).
* Implemented Color Options menu (available in Display Options), where is possible to adjust brightness, gamma, saturation and color intensity values.
* The frame rate change item in the rendering menu has been replaced with a full-fledged limiter. You can set any value from 35 to 999.
  In order to change the value of the slider faster hold the "Run" button.
	* _Note: To get an FPS limit above the refresh rate of the monitor, you need to turn off vertical synchronization._
* Updated Level Brightness feature with new brightness levels (thanks Fabian Greffrath).
* Add flipped weapons feature.
* Improved crosshair highlighting color logic.

**Gameplay**

* Amplitude of floating powerups can now be selected from low (default) / middle / high.
* Slightly improved distance formula for calculating Z axis sound attenuation.
* Following fixes has been consolidation into one optional feature "Collision physics" (available in "Gameplay/Physical" menu)
  and will be applied if feature is set to "Improved":
	* BLOCKMAP bug fix.
	* No wall-running on horizontal walls.
	* Fireballs no longer fly trough walls sometimes.
	* Speed drop after impact on solid map objects.
	* Smooth sliding and speed dropping after impact on two-sided blocking lines.
* Added `RAVMUSxx` and `IDMUSxx` cheat codes where `xx` is episode and map number e.g. E3M7 => 37.
* Music set by `RAVMUSxx` or `IDMUS` cheat code now written into saved game.
* Improved Automap functions:
	* Removed marks limit.
	* Marks are now stored in saved game.
	* Panning/zooming speed can be increased by holding the "Run" button.
	* Replaced "Clear all marks" action with "Clear last mark" action. To clear all marks use the "Clear last mark" action while holding the "Run" button.
	* Added option for changing marks color in Automap options menu.
	* Added option for changing background opacity of overlay mode in Automap options menu.
	* Fixed broken line drawing after starting game in non wide screen mode and bordered view.
* Amount of save slots increased to 7.
* Quick saving/loading no longer requires confirmation.
* Saved games can be deleted by pressing Added ability to delete savegame by pressing <kbd>DEL</kbd>.
* Sound behaviour of Save/Load menu now more corresponds to the original game.
* Resurrected or respawned monsters are no longer counted as killed monsters, but appearing in kills statistics counter as extra kills.


## International Hexen 5.0 (2022-02-26)

This is a new major version with significantly improved port functions, performance, and stability.

**Attention:** save games from previous versions aren't compatible with this version.

**Renderer**

* Add Masterpiece widescreen assets by Nash Muhandes.
* Applied various optimizations and improved overall stability.
* Fixed appearing of odd sprites in extreme heights.
* Local time and Performance widgets are drawing on top of everything.
* Reduced possibility of slime trail appearing.
* The frame rate change item in the rendering menu has been replaced with a full-fledged limiter. You can set any value from 35 to 999.
  In order to change the value of the slider faster hold the "Run" button.
	* _Note: To get an FPS limit above the refresh rate of the monitor, you need to turn off vertical synchronization._
* Implement LOW graphics detail mode.
* Any kind of brightmapped textures are no longer applied on foggy maps.
* Fixed Tutti-Frutti effect on sky textures.
* Added interpolation for weapon bobbing.
* Upgraded FPS counter to Performance counter: now it is able to show the amount of rendered visplanes, segments, and sprites.
* The status bar is now mod-friendly, the same as the original one.
* Fixed "black lines" in wall rendering, especially notable on foggy maps.
* Implemented new brightmaps for mana cubes, Reaver and Heresiarch.
* Blue Heresiarch mana cube now exploding with blue color.
* Fixed vanilla bug of incorrectly lit sectors when game was saved/loaded while active lightning effect.
* Disabled save/load/travel graphics as no longer needed on fast modern CPUs.
* Removed CPU renderer from menu and config, but it's still available as a fallback.
* Changing pixel smoothing in the Rendering menu and setting reset no longer may randomly crash the game.
* Implemented Color Options menu (available in Display Options), where is possible to adjust brightness, gamma, saturation and color intensity values.
* An improved, darker palette no longer using custom palette lump (thanks Brad Harding).
* Updated Level Brightness feature with new brightness levels (thanks Fabian Greffrath).

**Technical improvements**

* Added support for extended nodes. Port is now able to load more complex maps, but nodes like ZDBsp are not supported.
* Removed `BLOCKMAP` limit, it will be recreated if necessary.
* Added intercepts overflow guards.
* Fixed crush at startup on Linux (thanks Fabian Greffrath).
* Added support for autoloading GOG.com release of Hexen.
* Implemented autoloading up to 4 PWAD files via config file.
* Fixed missing pickup strings and possible crash when the game was started with `-playdemo`.
* **For Linux users:** Changed Cmake option for building portable version,
  see [COMPILING.MD](https://github.com/Russian-Doom/russian-doom/blob/hexen-5.0/COMPILING.md#step-21-building-with-cmake-1) for more information.
* Midiproc program for playing MIDI and digital music is no longer needed (thanks Roman Formin).
* Fixed a bug when MIDI and GUS music was not able to play if a full port path was containing spaces.
  Linux distros with the old SDL_Mixer library still have this problem.
* Equalized music volume of all available synthesizers (by Dasperal).
* Added `-response <path>` command line parameter as alternative to `@<filename>` syntax for specifying response file (by Dasperal).
* Slightly improved window resizing: it's content now redrawing while resizing, not after mouse button release.
* Added ability to resize the window by changing only its width or height (by Dasperal).
* Removed `-extraconfig <path>` command line parameter, `-config <path>` should be used instead (by Dasperal).
* Changed config file format. Config in the old format will be converted to the new one automatically.
  **Support of the old format will be removed in the next version** (by Dasperal).
* Fixed bug with some actions weren't working when bound to mouse wheel scroll (by Dasperal).
* Extended gamepad support (by Dasperal).
	* Analog value of an axis now represents the percentage of the player's max speed applied on this game tick.
	* Added sensitivity slider for each gamepad axis. The analog value of an axis is multiplied by the number
	  based on the value of the sensitivity slider. Sensitivity 8 means multiplication by 1.0 and sensitivity 16 means multiplication by 2.0.
	* Added dead zone slider for each gamepad axis. It determines the percentage of the analog value range around 0 treated as 0.
	* Axes now can be treated as buttons and used in keybinds.
	* Added support for simultaneous use of multiple controllers. Controllers are distinguished based on their GUID.
	* If your controller is not supported by SDL you can use [SDL2 Gamepad Tool](https://generalarcade.com/gamepadtool/)
	  to add mapping for your controller via an environment variable.
* Updated SDL library to version 2.0.20.
* Updated SDL_Mixer library to revision [6845d9f](https://github.com/libsdl-org/SDL_mixer/commit/6845d9f3cb3f35542f1ec7e74dba6b30bf968959).
* Improved compatibility with Windows 11.
* The default language on non-Windows OSes is changed to English. On Windows, it is still determined by the system locale.
* Added support for UTF-8 characters in paths. **Any paths in the config file must be in UTF-8.**

**Menu**

* Added "Level select" menu (by Dasperal).
* Chosen artifact now preserved in save game (by Dasperal).
* Added key bindings menu (by Dasperal).
* Implemented Color Options submenu, available in Display Options menu.
* Implemented message fading effect.
* Implemented messages alignment feature.
* Implemented message timeout feature.
* Increased save slot text length.
* Implemented Recommended/Original settings reset.
* Improved skill names positions for both languages.
* Extend save/load slots to 7.
* Music no longer starts over when loading a map with the same music track.
* Rename Russian character class "Клерик" to "Клирик".

**Game Mechanics**

* Cheat code `NRA` now gives pieces of the fourth weapon (by Dasperal)
* Fixed vanilla bug when projectiles may sometimes disappear in ledges.
* Weapon bobbing amplitude is now halved when player is walking (i.e. not running).
* Dropped items no longer jitter on moving platforms.
* Total game time will be shown on the last `CHESS` screen after game completion.
* Implemented interlude text skipping by double pressing attack/use key. Finale screens remain non-skippable.
* Dead player no longer making an "oof" sounds when falling to the ground from heights.
* Added missing translation for the string "The way back is open" on MAP54 of Deathkings of the Dark Citadel.
* Looking direction no longer resets to centered after landing on solid thing.

**Gameplay Features**

* Added linear sky drawing feature.
* Implement improved collision physics:
	* BLOCKMAP bug fix.
	* No wall-running on horizontal walls.
	* Fireballs no longer fly trough walls sometimes.
	* Speed drop after impact on solid map objects.
	* Smooth sliding and speed dropping after impact on two-sided blocking lines.
* Added Flip Weapons feature.
* Added randomly mirrored corpses feature.
* Implemented Torque feature, which making corpses sliding from ledges.
* Implemented variable floating amplitude feature.
* Implemented Colored Health Gem feature.
* Implemented Colored Status Bar feature.
* Implemented Negative Health feature.
* Implemented Extra Translucency feature.
* Implemented Artifacts timer feature.

**Automap**

* Fixed incorrect, limited zoom.
* Implement smooth automap scrolling.
* Changed time format to HHHHH:MM:SS.
* Automap now properly scaled after starting a new game.
* Panning/zooming now faster while holding "run" button.
* Implemented Automap marks.
	* Marks are stored in saved game.
	* To clear all marks use the "Clear last mark" action while holding the "Run" button.
	* On existing config files keys for marks adding/clearing must be bound manually.
* Implemented background opacity in automap overlay mode feature.


[**Legacy RD versions**](en-RD-Legacy-changelog.md)
