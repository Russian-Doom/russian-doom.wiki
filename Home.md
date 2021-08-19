Welcome to the russian-doom wiki!


Table of contents:

    1.  Most important
    1.1 Support for English language
    2.  About this project
    3.  Setup and startup
    4.  New command line parameters
    4.1 New keybindings
    5.  Project background
    6.  Acknowledgments
    7.  What was used in project
    8.  Authors


1. Most important
-----------------

Dear reader! I do hope you'll forgive my poor English. My native language is 
Russian, and this is Russian translation project. Thanks for your understanding.

The project is based on Chocolate Doom by Simon Howard and Crispy Doom by 
Fabian Greffrath, with significant additions from Doom Retro by Brad Harding, 
and distributes with their approval.

Project source codes and translation materials are available
under the terms and conditions of GNU General Public License v2.0.


1.1 Support for English language
--------------------------------

English language can be set back by following ways:

1) Choosen in game Options menu on "Язык/Language" section.
2) Choosen in Setup executable.
3) By setting "english_language" to "1" in configuration file.

The language is chosen individually for each game.


2. About this project
---------------------

Project contains maximum possible Russian translation of following games:

    - Doom Press Beta*
    - DOOM Shareware
    - DOOM 1 
    - The Ultimate DOOM
    - DOOM II: Hell on Earth
    - DOOM II: No Rest for the Living
    - Master Levels for DOOM II
    - Final DOOM: TNT Evilution 
    - Final DOOM: The Plutonia Experiment
    - SIGIL
    - Doom for Atari Jaguar**

    - Freedoom: Phase 1
    - Freedoom: Phase 2

    - Heretic Shareware (Beta)
    - Heretic Shareware
    - Heretic
    - Heretic: Shadows of the Serpent Riders

    - Hexen Shareware
    - Hexen
    - Hexen: Deathkings of the Dark Citadel

* Translation and restoration. No need to download anything, Beta is available
"from the box" with command line parameter: russian-doom.exe -beta

** As a total conversion with preserving and emulating important assets.
Available "from the box" with command line parameter: russian-doom.exe -jaguar


3. Setup and startup
--------------------

Minimal system requirements:

    * OS Microsoft Windows 7 / 8.1 / 10 (32 and 64 bit)
    * CPU: Intel Celeron/Pentium III, AMD Athlon or higher
    * RAM: 256 MB or more
    * Free disk space: 64 MB or more

IWAD required to run games:

    * Doom Shareware ................................ DOOM1.WAD
    * Doom / Ultimate DOOM .......................... DOOM.WAD
    * DOOM II: Hell on Earth ........................ DOOM2.WAD
    * DOOM II: No Rest for the Living ............... DOOM2.WAD + NERVE.WAD
    * Final DOOM: TNT Evilution ..................... TNT.WAD
    * Final DOOM: Plutonia Experimant ............... PLUTONIA.WAD
    * Freedoom: Phase 1 ............................. FREEDOOM1.WAD
    * Freedoom: Phase 2 ............................. FREEDOOM2.WAD
    * Heretic Beta / Shareware ...................... HERETIC1.WAD
    * Heretic / Shadows of the Serpent Riders ....... HERETIC.WAD
    * Hexen Demo / Hexen ............................ HEXEN.WAD
    * Hexen: Deathkings of the Dark Citadel ......... HEXEN.WAD and HEX-DD.WAD
	
Note that HACX, Strife and Chex Quest are not translated and not supported.

- Where to get official IWADs? -
Since these games may not be classificated as "Abandonware", they may be 
purchased legally in following stores:

    * Steam: http://store.steampowered.com
    * GOG.com: https://www.gog.com

- Where to place IWADs? -
IWADs is necessary to be placed in root folder with executable files.

- Beforehand game setup -
Use the setup.exe executable to set up game parameters, controls, sound, screen
resolution and to configure network game.

- How to start game? -
There are few ways to start:

    1) Command line parameter "-iwad". Example of launching DOOM II:
       russian-doom.exe –iwad DOOM2.WAD
    2) Creation of batch files according the analogy of the order above.
    3) To use specially made Launcher executable, which will 
       run game with the simple button click.

No need to use "-file" for loading Russian resources, port will load them by 
itself, according to launched game and it's version.

Note No. 1: Addon No Rest for the Living is starting throug "-file", i.e.:
russian-doom.exe -file nerve.wad

Note No. 2: Addon Hexen: Deathkings is starting throug "-file", i.e.:
russian-hexen.exe -file hexdd.wad


4. New command line parameters
------------------------------

In addition to the parameters inherited from Chocolate Doom, few new ones 
has beed added to this project:

-vanilla
Similarry to DOS version, this will disable all optional enhancements, making 
the game feeling more original-like. Parameter does not affect config file. 
Note: this mode will not bring back any vanilla-specific bugs.

-beta
Start Doom Press Beta emulation.

-jaguar
Start Doom for Atari Jaguar emulation.


4.1 New keybindings
-------------------

 ~ .......... toggle mouse look.
 CapsLock ... toggle always run.
 X .......... toggle crosshair.

 O .......... toggle automap overlay mode.
 R .......... toggle automap rotation mode.

5. Project background
---------------------

My first translation attempt was in 2001. Back then I was a teen without much 
knowledge, and overall quality of translation of original DOS executable was not
very good. But I with my colleague, Sergey "Disctrich" Ivanov were the first who
figured out how to do this.

15 years have passed, a lot of experience gained, both technical and 
informational, and only one question appeared: "What if I apply all my current 
knowledge and redone that project from long time gone youth from scratch?".

Chocolate Doom as code base was choosen because of it is one only modern source 
port with interpretation of original DOS executable, that good old game.

Simon Howard, author of Chocolate Doom kindly accepts my request to work with 
his code, and four months of hard work with code, graphics, design, translation 
and information searching was started.

As result - all ingame content was translated in whole, and I think I have done
it well.

I'm not sure, if my translations of Heretic and Hexen games are first, but I am
totally sure that these translation are first, which are done in such whole
measure. 

Anyway, history will judge.

...And history is judged deservedly. The project and it's author are honored to
have own pages on Worldwide resource DoomWiki:

    * https://doomwiki.org/wiki/Russian_Doom
    * https://doomwiki.org/wiki/Julian_Nechaevsky


6. Acknowledgments
------------------

Project's author would like to thank everyone for code, technical, linguistic, 
informative, moral and spiritual support:

Chocolate Doom source port collective

    * Simon Howard
    * Thomas "CapnClever" Birkel
    * Mike "chungy" Swanson
    * Jonathan "jmtd" Dowland
    * Alex "AlexMax" Mayfield

Crispy Doom source port

    * Fabian Greffrath

BOOM and PrBoom+ source port families

    * Lee Killough
    * Rand Phares
    * Colin Phipps
    * Andrey Budko
    * and other respected Authors

DOOM Retro source port

    * Brad Harding

Russian GZDoom project

    * theleo_ua
    * Nemrtvi
    * Invisible Warrior
    * NormanSeven

ACS script enhancement for Russian translation

    * Dasperal

RiscOS Doom source port

    * Jeff Doggett

RUDE source port

    * drfrag    

PCDoom source port

    * Alexey Khokholov

Doom Vanille source port

    * Alexandre-Xavier "AXDOOMER" Labonte-Lamoureux

Chocorenderlimits and Strawberry Doom source ports

    * RestlessRodent aka GhostlyDeath

SDL, SDL_mixer and SDL_net

    * Sam Lantinga

DOSBox emulator

    * The DOSBox Team
    * SDL2 patch by NY00123

Gravis Ultrasound synth by Advanced Gravis Computer Technology
    * GUS patches provided by Simon Howard
    * Optimized mapping file for Doom by Simon Howard
    * Optimized mapping file for Heretic by Tom Klok
    * Optimized mapping file for Hexen by Colin Caird

Doom 21:9 widescreen assets based on WidePix, created by

    * Nash Muhandes

GENMIDI sound bank for Atari Jaguar TC

    * Hisymak

Korax Russian voiceover

    * Andrew Grischenko
    * Nemrtvi

And also:

    * Maxim "MaxLeon" Pyanov, Oleg Zik and Oleg “Kai” Sudarikov
    * [LeD] Jake Crusher
    * Dmitry D. Chernov aka Black Doomer
    * Manul12
    * Hexen-game.ru portal: PVS, Alex, VlaDMiR and Shadowman
    * Y-Dr. Now
    * MAJOR93MOREAU
    * Sergey "Districh" Ivanov
    * Zodomaniac
    * David Carlier
    * Tamas "BlooD2oo1" Melykuti
    * Pavel "Corak" Zegelman
    * Michael Francis
    * Danfun64
    * Sabhotep
    * mykola-ambar
    * hfc2x
    * Heretic widescreen HUD by Hellser, Neoworm, TerminusEst13 and PSTrooper
    * Hexen widescreen HUD and weapons by Neoworm
    * Daniil Petrov
    * Manuel Alfayate Corchete
    * Orfeus94
    * Artyom "Allard" Andreyev
    * Dwars
    * mtvile666
    * Wells Lu
    * cubebert
    * Terry Hearst


7. What was used in project
---------------------------

Dictionaries and references:
    * English-Russian Muller's dictionary
    * Explanatory Dictionary of the Living Great Russian Language by V.I. Dal
    * Dictionary of the Russian Language by S.I. Ozhegov
    * translate.academic.ru online dictionaries 
    * Google Translate online dictionary 
    * Google search engine
    * Yandex search engine

Software:
    * MSYS2 (20180531)
    * GCC (10.2.0)
    * Adobe Photoshop (CC 2020)
    * Total Commander (9.51)
    * Notepad++ (7.9.5)
    * SLADE (3.1.12)
    * 7-Zip (19.00)
    * DOSbox SVN-Daum
    * Endoomer (1.1)
    * Descript (1.40)
    * ACC (1.55)


8. Authors
----------

id Software
-----------
www.idsoftware.com

Programming .................... John Carmack, John Romero, 
                                 Dave Taylor, Mike Abrash
Art ............................ Adrian Carmack, Kevin Cloud
Level Design ................... Sandy Petersen, John Romero
                                 American McGee, Shawn Green
Sound and Music ................ Robert "Boddy" Prince
Technical Support .............. Shawn Green, American McGee
Special Thanks ................. Tim Willits, John Anderson
BIZ ............................ Jay Wilbur
BizAssist ...................... Donna Jackson


Raven Software
--------------
www.ravensoft.com

Programming .................... Ben Gokey, Chris Rhinehart
Artists ........................ Shane Gurno, Brian Pelletier, Brian Raffel
Additional Artists ............. Jim Sumwalt, Scott Rice, Matia Wagabaza,
                                 Steve Raffel, Rebecca Rettenmund, Brian Frank
Level Design ................... Michael Raymond-Judy, Eric C. Biessman
                                 Chris Foster, Colin Caird
Sound / Music .................. Kevin Schilder
Project Director ............... Brian Raffel
Executive Producer ............. John Romero
3-D Engine ..................... John Carmack
DMX Sound Drivers .............. Paul Radek


TeamTNT
-------
www.teamtnt.com

Andre Arsenault      Christopher Buteau   Dario Casali
Milo Casali          Jim Dethlefsen       Andrew Dowswell
Jonathan El-Bizri    Ty Halderman         David Hill
Dean Johnson         Brian Kidby          Jim Lowell
Josh Martel          Steve McCrea         John Minadeo
Tom Mustaine         Drake O'Brien        Robin Patenall
Jimmy Sieben         L.A. Sieben          Mark Snell
Paul Turnbull        John Wakelin         William Whitaker

Additional support: Dan Ireland, Steve Davies and Tom Heverly


Authors of the Master-Levels
----------------------------

John Anderson (Dr. Sleep)
Jim Flynn
Christen Klie
Sverre Andre Kvernmo (Cranium)
Tom Mustaine
Tim Willits


Chocolate Doom source port
--------------------------
www.chocolate-doom.org

Authors:
Simon Howard      James Haley       Samuel Villarreal
Fabian Greffrath  Jonathan Dowland  Alexey Khokholov


Crispy Doom source port
-----------------------
www.chocolate-doom.org/wiki/index.php/Crispy_Doom

Author: Fabian Greffrath


DOOM Retro source port
----------------------
www.doomretro.com

Author: Brad Harding


Russian Doom source port
------------------------
https://jnechaevsky.github.io/rusdoom/

Author: Julian Nechaevsky


