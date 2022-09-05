## Command line interface

### Usage

```shell
inter-doom [options]
inter-heretic [options]
inter-hexen [options]
```

### Options
| Option | Description | Available in |
| ------ | ----------- |--------------|
| -h, --help | Show this help message | Doom, Heretic, Hexen |
| --Version     | Show version information | Doom, Heretic, Hexen |
| -lang &lt;lang&gt; | Force specified language before config file is loaded and ignoring the value from it. Language can be changed later in the Options menu. Valid values are: `en`, `ru` | Doom, Heretic, Hexen |
| -iwad &lt;path&gt; | Specify an IWAD file. &lt;path&gt; can be absolute or relative to one of the WAD search locations | Doom, Heretic, Hexen |
| -file &lt;path&gt; ... | Load the given PWAD(s). &lt;path&gt; can be absolute or relative to one of the WAD search locations | Doom, Heretic, Hexen |
| -deh &lt;path&gt; ... | Load the given dehacked patch(es). &lt;path&gt; can be absolute or relative to one of the WAD search locations | Doom, Heretic |
| -nocheats | Ignore cheats in dehacked files | Doom, Heretic |
| -nodeh, -nodehlump | Don`t load DEHACKED lumps from WADs | Doom |
| -nwtmerge &lt;path&gt; ... | Simulates the behavior of NWT`s -merge option. Multiple files may be specified | Doom, Heretic, Hexen |
| -af &lt;path&gt; ... | Simulates the behavior of NWT`s -af option, merging flats into the main IWAD. Multiple files may be specified | Doom, Heretic, Hexen |
| -as &lt;path&gt; ... | Simulates the behavior of NWT`s -as option, merging sprites into the main IWAD. Multiple files may be specified | Doom, Heretic, Hexen |
| -aa &lt;path&gt; ... | Equivalent to `-af &lt;paths&gt; -as &lt;paths&gt;` | Doom, Heretic, Hexen |
| -scripts &lt;path&gt; | Specify &lt;path&gt; to level scripts. Development option | Hexen |
| -response &lt;path&gt; | Load extra command line arguments from the given response file | Doom, Heretic, Hexen |
| -gus_patches &lt;dir&gt; | Specify GUS patches location | Doom, Heretic, Hexen |
| -config &lt;path&gt; | Load configuration from the specified file, instead of the default | Doom, Heretic, Hexen |
| -savedir &lt;dir&gt; | Specify directory for savegames | Doom, Heretic, Hexen |
| -cdrom | Save configuration data and savegames in C:\\doomdata, allowing play from CD | Doom (Только на Windows) |
| -cdrom | Save configuration data and savegames in C:\\heretic.cd, allowing play from CD | Heretic (Только на Windows) |
| -cdrom | Save configuration data and savegames in C:\\hexndata, allowing play from CD | Hexen (Только на Windows) |
| -loadgame &lt;slot&gt; | Load the game in savegame &lt;slot&gt; | Doom, Heretic, Hexen |
| -skill &lt;skill&gt; | Set the game skill, 1-6 (1: easiest, 6: hardest). A skill of 0 disables all monsters | Doom, Heretic, Hexen |
| -class &lt;n&gt; | Specify player class: `0` - Fighter, `1` - Cleric, `2` - Mage, `3` - Pig | Hexen |
| -map, -warp {&lt;x&gt; [&lt;y&gt;] &#124; E&lt;x&gt;M&lt;y&gt;} | Start a game immediately, warping to level E&lt;x&gt;M&lt;y&gt; (Doom 1) (default y = 1) | Doom |
| -map, -warp {&lt;x&gt; &#124; MAP&lt;x&gt;} | Start a game immediately, warping to level MAP&lt;x&gt; (Doom 2) | Doom |
| -map, -warp {&lt;x&gt; &lt;y&gt; &#124; E&lt;x&gt;M&lt;y&gt;} | Start a game immediately, warping to level E&lt;x&gt;M&lt;y&gt; | Heretic |
| -map, -warp [&lt;x&gt;] | Start a game immediately, warping to level with hxvisit &lt;x&gt; (default `1`) | Hexen |
| -map, -warp MAP&lt;x&gt; | Start a game immediately, warping to level with map number &lt;x&gt; | Hexen |
| -episode &lt;n&gt; | Start playing on episode &lt;n&gt; (1-3, 1-4 for "The Ultimate Doom", episode 5 available if non-compat version of SIGIL.WAD is loaded) | Doom |
| -episode &lt;n&gt; | Start playing on episode &lt;n&gt; (1-3, 1-5 for "Shadow of the Serpent Riders") | Heretic |
| -nomonsters | Disable monsters | Doom, Heretic, Hexen |
| -respawn | Monsters respawn after being killed | Doom, Heretic, Hexen |
| -fast | Monsters move faster | Doom, Heretic, Hexen |
| -turbo [&lt;x&gt;] | Turbo mode. The player`s speed is multiplied by [x]%%. If unspecified, &lt;x&gt; defaults to 200. Values are rounded up to 10 and down to 400 | Doom |
| -vanilla | Activate vanilla gameplay mode. All optional enhancements will be disabled without modifying configuration files | Doom, Heretic, Hexen |
| -beta | Emulate Press Beta Doom version | Doom |
| -jaguar | Emulate Atari Jaguar Doom version | Doom |
| -pack &lt;pack&gt; | Explicitly specify a Doom II "mission pack" to run as, instead of detecting it based on the file name. Valid values are: `doom2`, `tnt` and `plutonia` | Doom |
| -gameversion &lt;version&gt; | Emulate a specific version of Doom. Valid values are `1.2`, `1.666`, `1.7`, `1.8`, `1.9`, `ultimate`, `doomse`, `final`, `final2` | Doom |
| -complevel &lt;n&gt; | Toggle various bug fixes and enhanced features for maximum compatibility with other (related) source ports. Valid values are: `0` - Doom v1.2, `1` - Doom v1.666, `2` - Doom v1.9, `3` - Ultimate Doom, `4` - Final Doom | Doom |
| -v10override | Disable the check for the v1.0 IWAD file, even though it will almost certainly cause the game to crash | Hexen |
| -hhever &lt;version&gt; | Select the Heretic version number that was used to generate the HHE patch to be loaded. Patches for each of the Vanilla Heretic versions (`1.0`, `1.2`, `1.3`) can be loaded, but the correct version number must be specified | Heretic |
| -mb &lt;size&gt; | Specify the heap &lt;size&gt;, in MiB (default `16`) | Doom, Heretic, Hexen |
| -setmem &lt;version&gt; | Specify DOS version to emulate for NULL pointer dereference emulation. Supported versions are: `dos622`, `dos71`, `dosbox`. The default is to emulate DOS 7.1 (Windows 98) | Doom, Heretic, Hexen |
| -donut &lt;x&gt; &lt;y&gt; | Use the specified magic values when emulating behavior caused by memory overruns from improperly constructed donuts. In Vanilla Doom this can differ depending on the operating system. The default is to emulate the behavior when running under Windows 98 | Doom |
| -reject_pad_with_ff | Pad remaining space of the REJECT lump with 0xff | Doom, Heretic |
| -blockmap | (re-)create BLOCKMAP if necessary | Doom, Heretic, Hexen |
| -mmap | Use the OS`s virtual memory subsystem to map WAD files directly into memory | Doom, Heretic, Hexen |
| -fullscreen | Run in fullscreen mode | Doom, Heretic, Hexen |
| -window, -nofullscreen | Run in a window | Doom, Heretic, Hexen |
| -width &lt;W&gt; | Specify the screen width, in pixels. Height is determent automatically. Implies `-window` | Doom, Heretic, Hexen |
| -height &lt;H&gt; | Specify the screen height, in pixels. Width is determent automatically. Implies `-window` | Doom, Heretic, Hexen |
| -geometry &lt;W&gt;x&lt;H&gt; | Specify the dimensions of the window. Implies `-window` | Doom, Heretic, Hexen |
| -1 | Don`t scale up the screen. Implies `-window` | Doom, Heretic, Hexen |
| -2 | Double up the screen to 2x its normal size. Implies `-window` | Doom, Heretic, Hexen |
| -3 | Double up the screen to 3x its normal size. Implies `-window` | Doom, Heretic, Hexen |
| -devparm | Show console window and log more debug info | Doom, Heretic, Hexen |
| -nogui | Don`t show error message dialog box | Doom, Heretic, Hexen |
| -nosound | Disable all sound output | Doom, Heretic, Hexen |
| -nosfx | Disable sound effects | Doom, Heretic, Hexen |
| -nomusic | Disable music | Doom, Heretic, Hexen |
| -noblit | Disable blitting the screen | Doom, Heretic, Hexen |
| -nomouse | Disable the mouse | Doom, Heretic, Hexen |
| -nograbmouse | Don`t grab the mouse when running in windowed mode | Doom, Heretic, Hexen |
| -ravpic | Take screenshots when F1 is pressed | Heretic, Hexen |
| -playdemo &lt;demo&gt; | Play back the demo named &lt;demo&gt;.lmp. Demo lumps in working directory have priority over ones from wad files | Doom, Heretic, Hexen |
| -timedemo &lt;demo&gt; | Play back the demo named &lt;demo&gt;.lmp with uncapped tic rate. Demo lumps in working directory have priority over ones from wad files | Doom, Heretic, Hexen |
| -nodraw | Disable rendering the screen entirely in -timedemo mode | Doom |
| -record &lt;demo&gt; | Record demo to file &lt;demo&gt;.lmp stored into working directory | Doom, Heretic, Hexen |
| -recordfrom &lt;slot&gt; &lt;demo&gt; | Load the game in savegame &lt;slot&gt; and start recording demo to file &lt;demo&gt;.lmp stored into working directory. Equivalent to `-loadgame &lt;slot&gt; -record &lt;demo&gt;` | Heretic, Hexen |
| -maxdemo &lt;size&gt; | Specify the demo buffer size (KiB) | Doom, Heretic, Hexen |
| -strictdemos | When recording or playing back demos, disable any extensions of the vanilla demo format - record demos as vanilla would do, and play back demos as vanilla would do | Doom, Heretic, Hexen |
| -demoextend | Record or playback a demo without automatically quitting after either level exit or player respawn | Heretic, Hexen |
| -statdump &lt;file&gt; | Dump statistics information of the levels that were played to the specified &lt;file&gt;. The output from this option matches the output from statdump.exe. If `-` provided as &lt;file&gt; argument, statistics will be printed to console | Doom |
| -longtics | Record or playback a demo with high resolution turning | Doom, Heretic, Hexen |
| -shorttics | Play with low turning resolution to emulate demo recording | Doom |
| -shortticfix | Smooth out low resolution turning when recording a demo | Heretic, Hexen |
| -autojoin | Automatically search the local LAN for a multiplayer server and join it | Doom, Heretic, Hexen |
| -connect &lt;address&gt; | Connect to a multiplayer server running on the given &lt;address&gt; | Doom, Heretic, Hexen |
| -drone | Join the server as an observer client | Doom, Heretic, Hexen |
| -solo-net | Start the game playing as though in a netgame with a single player. This can also be used to play back single player netgame demos | Doom, Heretic, Hexen |
| -server | Start a multiplayer server, listening for connections | Doom, Heretic, Hexen |
| -privateserver | When running a server, don`t register with the chocolate-doom global master server. Implies -server | Doom, Heretic, Hexen |
| -dedicated | Start a dedicated server, routing packets but not participating in the game itself | Doom |
| -port &lt;port&gt; | Use the specified UDP &lt;port&gt; for communications (default `2342`) | Doom, Heretic, Hexen |
| -servername &lt;name&gt; | When starting a network server, specify a &lt;name&gt; for the server | Doom, Heretic, Hexen |
| -nodes &lt;n&gt; | Autostart the netgame when &lt;n&gt; clients have joined the server | Doom, Heretic, Hexen |
| -ignoreversion | When running a netgame server, ignore version mismatches between the server and the client. Using this option may cause game desyncs to occur, or differences in protocol may mean the netgame will simply not function at all | Doom, Heretic, Hexen |
| -newsync | Use new network client sync code rather than the classic sync code. This is disabled by default because it has some bugs | Doom, Heretic, Hexen |
| -extratics &lt;n&gt; | Send &lt;n&gt; extra tics in every packet as insurance against dropped packets | Doom, Heretic, Hexen |
| -dup &lt;n&gt; | Reduce the resolution of turning by a factor of &lt;n&gt;, reducing the amount of network bandwidth needed | Doom, Heretic, Hexen |
| -cmdfrag | Sent out a frag count packet on every kill | Hexen |
| -avg | Austin Virtual Gaming: Levels will end after 20 minutes | Doom |
| -deathmatch | Start a deathmatch game | Doom, Heretic, Hexen |
| -altdeath | Start a deathmatch 2.0 game. Weapons do not stay in place and all items respawn after 30 seconds | Doom |
| -dm3 | Start a deathmatch 3.0 game. Weapons stay in place and all items respawn after 30 seconds | Doom |
| -randclass | In deathmatch mode, change a player`s class each time the player respawns | Hexen |
| -timer &lt;n&gt; | For multiplayer games: exit each level after &lt;n&gt; minutes | Doom, Heretic, Hexen |
| -left | Run as the left screen in three screen mode | Doom |
| -right | Run as the right screen in three screen mode | Doom |
| -search | Query the chocolate-doom Internet master server for a global list of active servers | Doom |
| -query &lt;address&gt; | Query the status of the server running on the given IP &lt;address&gt; | Doom |
| -localsearch | Search the local LAN for running servers | Doom |
