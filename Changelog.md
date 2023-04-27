## International Doom 6.3 (2023-??-??)

### Technical improvements

* Updated `miniz` library to version 3.2.0 (3.0.2) (by Dasperal).
* Updated `SDL2` library to version 2.26.5 (by Dasperal).
* Updated `SDL2_mixer`, `libmodplug`, `libogg`, `libopus`, `libopusfile` libraries to version 2.6.3 (by Dasperal).
* Added support for drag-n-drop of iwad/pwad/deh/bex files and demo lumps into executable.
* Improved console output prints.
* Fixed broken unicode characters in console output (by Dasperal).
* Changes in settings are now saved even if the game was closed with error.
* Added support for compressed ZDBSP nodes (by Dasperal).
* Fixed audio stutters on Windows Vista (by Dasperal). For quick fix on older versions, see
  [#439](https://github.com/JNechaevsky/inter-doom/issues/439#issuecomment-1519145302).

### Bug fixes

* Fixed bug with inability to load savegame while netdemo is playing (thanks Blue Phoenix).
* Fixed bug with no monsters spawns when starting a single-player game after netdemo playback (thanks Blue Phoenix).
* Fixed status bar blinking while demo playback when using Menu shading.
* Fixed window position reset after toggling fullscreen mode.
* Fixed frags counter jumping after one of the players left the game.

### Gameplay

* Visible sectors with secrets now optionally highlighted in automap. Can be disabled in "Display" > "automap and statistics..." menu.

### Automap

* Improved coloring of objects displayed in IDDT cheat mode.
* Wall colors of secret sectors are now palette-independent.

### Menu

* Added "Show last message" feature and key binding (by Dasperal).


## International Heretic 6.2 (2023-??-??)

Savegames may become incompatible with older versions of International Heretic and DOS Heretic.

### Technical improvements

* Updated `miniz` library to version 3.2.0 (3.0.2) (by Dasperal).
* Updated `SDL2` library to version 2.26.5 (by Dasperal).
* Updated `SDL2_mixer`, `libmodplug`, `libogg`, `libopus`, `libopusfile` libraries to version 2.6.3 (by Dasperal).
* Added support for drag-n-drop of iwad/pwad/deh/bex files and demo lumps into executable.
* Improved console output prints.
* Fixed broken unicode characters in console output (by Dasperal).
* Changes in settings are now saved even if the game was closed with error.
* Added support for compressed ZDBSP nodes (by Dasperal).
* Fixed audio stutters on Windows Vista (by Dasperal). For quick fix on older versions, see
  [#439](https://github.com/JNechaevsky/inter-doom/issues/439#issuecomment-1519145302).
* Seeker missile targets now stored in savegames (by Dasperal).

### Bug fixes

* Fixed "Look forward" button not working properly while recording a demo (by Dasperal).
* Fixed bug with vertical look not working on gamepad (by Dasperal, thanks PatrykIBM).
* Fixed bug with minimal vertical movement of the mouse doesn't affect vertical look (by Dasperal, thanks Hanomamoru).
* Fixed typo in Level select menu, "Посоъ ада" -> "Посох ада" (by Dasperal, thanks Lord Taurus).
* Fixed window position reset after toggling fullscreen mode.

### Gameplay

* Visible sectors with secrets now optionally highlighted in automap. Can be disabled in "Display" > "automap and statistics..." menu.

### Menu

* Added "Show last message" feature and key binding (by Dasperal).


## International Hexen 6.1 (2023-??-??)

Savegames may become incompatible with older versions of International Hexen and DOS Hexen.

### Technical improvements

* Updated `miniz` library to version 3.2.0 (3.0.2) (by Dasperal).
* Updated `SDL2` library to version 2.26.5 (by Dasperal).
* Updated `SDL2_mixer`, `libmodplug`, `libogg`, `libopus`, `libopusfile` libraries to version 2.6.3 (by Dasperal).
* Added support for drag-n-drop of iwad/pwad/deh/bex files and demo lumps into executable.
* Improved console output prints.
* Fixed broken unicode characters in console output (by Dasperal).
* Changes in settings are now saved even if the game was closed with error.
* Added support for cumulative `SNDINFO` lumps (by Dasperal).
  Fixes Korax voiceover not working when russian lanruage was selected in wads, that modify `SNDINFO` lump.
* Added support for DeePBSP, ZDBSP and compressed ZDBSP nodes.
* Fixed audio stutters on Windows Vista (by Dasperal). For quick fix on older versions, see
  [#439](https://github.com/JNechaevsky/inter-doom/issues/439#issuecomment-1519145302).

### Bug fixes

* Fixed bug with polyobjects doors spinning wildly with uncapped framerate (by mikeday0).
* Fixed window position reset after toggling fullscreen mode.
* Fixed bug with armor icons on automap screen was drawn incorrectly in "quad resolution" for some values of armor (by Dasperal).
* Fixes possible crashes when loading savegame created in a particular situations (e.g. while Korax spirits flying) (by Dasperal).

### Graphics

* Restored original's transparency of fullscreen inventory bar and armor icons on automap (by Dasperal).

### Gameplay

* The "Hmmm" sound is now played when the player activates a puzzle line without the required puzzle item (by Dasperal).
* Added ability to use puzzle items on things (like Yorick's statue) by pressing the "Use" key (by Dasperal).
  Not available in: demo record / playback, multiplayer game, `-vanilla` mode.
* 6th skill level no longer conflicts with ACS in wads, being defined as the 5th (by Dasperal).

### Menu

* Added "Show last message" feature and key binding (by Dasperal).


## International Doom 6.2.1,  Heretic 6.1.1, Hexen 6.0.1 (2023-01-17)

* Fixed broken color translation indexes, causing colored blood and menu sliders using wrong colors (by @Dasperal, thanks @Meerschweinmann).


## International Doom 6.2 (2023-01-15)

### Rendering

* Implemented support for "quad resolution" which represents 1280x800 screen resolution. Can be set in Rendering / Rendering Resolution, values are:
  * Low: classic 320x200
  * Middle: crispy 640x400
  * High: new 1280x800

  Note: in-game detail toggling by pressing `F5` no longer available and was replaced with "Background detail level",
  which toggling detail level of tiled graphics like status bar and intermission/finale text backgrounds.

### Technical improvements

* Updated SDL library to 2.26.2.

### Gameplay

* Added support for `-coop_spawns` command line parameter, which will spawn items and enemies from netgame in single player game (thanks AwesomeSphere).

### Bug fixes

* Fixed floating powerups hopping for 1st tic at level or save game loading.


## International Heretic 6.1 (2023-01-15)

### Rendering

* Implemented support for "quad resolution" which represents 1280x800 screen resolution. Can be set in Rendering / Rendering Resolution, values are:
  * Low: classic 320x200
  * Middle: crispy 640x400
  * High: new 1280x800

  Note: in-game detail toggling by pressing `F5` no longer available and was replaced with "Background detail level",
  which toggling detail level of tiled graphics like status bar and finale text backgrounds.

### Technical improvements

* Updated SDL library to 2.26.2.
* Internal resources now installed to `/usr/(local/)/share/inter-heretic` on Linux.
* Removed `MAX_MACE_SPOTS` limit (By Dasperal, Thanks theleo_ua).

### Gameplay

* Added support for `-coop_spawns` command line parameter, which will spawn items and enemies from netgame in single player game (thanks AwesomeSphere).


## International Hexen 6.0 (2023-01-15)

Clean installation of the distribution is recommended. You can still use your old config files and saves.

Please note: this version doesn't provide full support for demos and optional 100% original game mechanics.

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

### Rendering

* Implemented support for "quad resolution" which represents 1280x800 screen resolution. Can be set in Rendering / Rendering Resolution, values are:
  * Low: classic 320x200
  * Middle: crispy 640x400
  * High: new 1280x800

  Note: in-game detail toggling by pressing `F5` no longer available and was replaced with "Background detail level",
  which toggling detail level of tiled graphics like status bar and intermission/finale text backgrounds.

### New screen renderer: OpenGL ES 2.0

Or blitter, or backend, or scaling api, or whatever you prefer, available in the Rendering menu.
In practice, it is faster than usual Direct 3D and may give more FPS in both common usage and `-timedemo` benchmarking.
To make sure is it better for your system, you can try to run `-timedemo` benchmark with both renderers
and see which one is giving more average FPS.
Example of benchmarking command:
```
inter-hexen.exe -timedemo demo1
```

However, it has a notable limitation on Windows OS – it's not very friendly with screen capturing software.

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
* More performance improvements have been made to rendering and drawing functions.
* Added bash completion and Man pages on Linux (by Dasperal).
* Added component-based install when building from sources
  (See [CCOMPILING.MD](https://github.com/JNechaevsky/inter-doom/blob/master/COMPILING.md)) (by Dasperal).
* Updated SDL library to 2.26.2.
* Fixed renderer freeze after playing about ~30 consecutive hours.
* Fixed Antivirus false positives (by Dasperal).
  If your antivirus still detects viruses, report it to your antivirus maintainers as false positive.
* Updated `libsamplerate` to version 0.1.9-2 (by Dasperal).
* Replaced `libpng` and `zlib` libraries with the `miniz` library (by Dasperal).
* Removed no longer needed `libgcc_s_dw2-1.dll` from windows distribution (by Dasperal).
* Internal resources now installed to `/usr/(local/)/share/inter-hexen` on Linux.

### Bug fixes

* Disabled interpolation for instant-raising/lowering sectors (Thanks mikeday0 and OpenRift412).
* Fixed broken triggers on MAP48 "Constable's Gate" of "Hexen: Deathkings of the Dark Citadel" (Thanks xX_Lol6_Xx at DoomWorld forums).

### Cheat codes

* Reimplemented `VERSION` cheat code (by Dasperal).

### Menu

* Added the "Skip artefact on 'use' while running" option in the "Controls" menu replacing removed `-artiskip` command line parameter (by Dasperal).
* Keybinding for "Detail level" was separated from "Suicide" and works as intended (by Dasperal).
* Added back "Sampling frequency" menu item in the "Sound system" menu (by Dasperal).

### Gameplay

* Added "Assembled Weapon Widget" feature, which will show fourth weapon pieces in a transparent status bar.
  Available in the Gameplay / Status Bar section (thanks @WhiteMagicRaven).

[**Previous versions**](https://github.com/JNechaevsky/inter-doom/wiki/Changelog-(previous-versions))
