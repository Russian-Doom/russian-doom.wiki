# About

This project contains the maximum possible Russian translation of the following games:

**Doom**

* Doom Press Beta <sup>[1](#1)</sup>
* DOOM Shareware
* DOOM 1
* The Ultimate DOOM
* DOOM II: Hell on Earth
* DOOM II: No Rest for the Living
* Master Levels for DOOM II
* Final DOOM: TNT Evilution
* Final DOOM: The Plutonia Experiment
* SIGIL
* Doom for Atari Jaguar <sup>[2](#2)</sup>
* Freedoom: Phase 1
* Freedoom: Phase 2

**Heretic**

* Heretic Shareware (Beta)
* Heretic Shareware
* Heretic
* Heretic: Shadows of the Serpent Riders

**Hexen**

* Hexen Shareware
* Hexen
* Hexen: Deathkings of the Dark Citadel

Additionally, the port has numerous vanilla bug fixes, enhanced 640x400 and 1280x800 rendering resolutions,
improved game palettes, removed limits and offers many optional aesthetic game enhancements.

<a name="1"></a><sup>[1](#1)</sup> Translation and restoration.
No need to download anything, Beta is available "from the box" with command line parameter: `inter-doom -beta`  
<a name="2"></a><sup>[2](#2)</sup> As a total conversion, with preserving and emulating important assets.
Available "from the box" with command line parameter: `inter-doom -jaguar`


## Port specifics

| Feature                                                                 |                                               Doom                                                | Doom<br>(DOS) |     Heretic      |                     Hexen                      |
|-------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------:|:-------------:|:----------------:|:----------------------------------------------:|
| Static engine limits removed                                            |                                                ✔️                                                 |      ✔️       |        ✔️        |                       ✔️                       |
| Support for extended nodes                                              |                                         DeePBSP<br>ZDBSP️                                         |       ❌       | DeePBSP<br>ZDBSP |                DeePBSP<br>ZDBSP                |
| Support for custom sprites<br>and flats in PWAD                         |                                                ✔️                                                 |      ✔️       |        ✔️        |                       ✔                        |
| Support for custom texture<br>animations and switches                   | [ANIMATED](https://doomwiki.org/wiki/ANIMATED),<br>[SWITCHES](https://doomwiki.org/wiki/SWITCHES) |       ❌       |        ❌         | [ANIMDEFS](https://doomwiki.org/wiki/ANIMDEFS) |
| Support for DeHackEd<sup>[3](#3)</sup><br>or HeHackEd in Heretic        |                                                ✔️                                                 |       ❌       |        ✔️        |                      N/A                       |
| [Vanilla bugs](https://doomwiki.org/wiki/Engine_bug) fixed (mostly all) |                                                ✔️                                                 |      ✔️       |        ✔️        |                       ✔️                       |
| Support for [`TRANMAP`](https://doomwiki.org/wiki/TRANMAP)  lump        |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Support for [`UMAPINFO`](https://doomwiki.org/wiki/UMAPINFO) lump       |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Support for [`LANGUAGE`](https://zdoom.org/wiki/LANGUAGE) lump and CSV  |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Support for BOOM/MBF<br>and it's extensions                             |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Vanilla Demo compatibility                                              |                                                ✔️                                                 |      Low      |        ✔         |                      Low                       |

<a name="3"></a><sup>[3](#3)</sup> _Lump or `-deh` parameter, including BEX extensions and extended states range from
[Doom Retro](https://github.com/bradharding/doomretro/wiki/INFORMATION-FOR-MAPPERS#DEHACKED-LUMPS)._
