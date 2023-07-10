## 1. О проекте

Проект представляет собой максимально возможный русскоязычный перевод игр:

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

Помимо перевода, в порте исправлено множество оригинальных багов, улучшено разрешение рендера до 640x400 и 1280x800,
улучшены игровые палитры, убраны статические лимиты и добавлены различные опциональные визуальные улучшения.

<a name="1"></a><sup>[1](#1)</sup> Осуществлены перевод и реставрация.
Дополнительно скачивать ничего не нужно, достаточно запустить игру с параметром: `inter-doom -beta`  
<a name="2"></a><sup>[2](#2)</sup> Как тотальная конверсия, с сохранением и эмуляцией важных ресурсов.
Дополнительно скачивать ничего не нужно, достаточно запустить игру с параметром: `inter-doom -jaguar`


## 1.1. Спецификация

| Фича                                                                                   |                                               Doom                                                | Doom<br>(DOS) |     Heretic      |                     Hexen                      |
|----------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------:|:-------------:|:----------------:|:----------------------------------------------:|
| Убраны статические лимиты                                                              |                                                ✔️                                                 |      ✔️       |        ✔️        |                       ✔️                       |
| Поддержка расширенных нодов                                                            |                                         DeePBSP<br>ZDBSP️                                         |       ❌       | DeePBSP<br>ZDBSP |               DeePBSP<br>ZDBSP️                |
| Поддержка кастомных спрайтов<br>и полов в PWAD'ах                                      |                                                ✔️                                                 |      ✔️       |        ✔️        |                       ✔                        |
| Поддержка кастомных анимаций<br>текстур и переключателей                               | [ANIMATED](https://doomwiki.org/wiki/ANIMATED),<br>[SWITCHES](https://doomwiki.org/wiki/SWITCHES) |       ❌       |        ❌         | [ANIMDEFS](https://doomwiki.org/wiki/ANIMDEFS) |
| Поддержка DeHackEd<sup>[3](#3)</sup><br>или HeHackEd в Heretic                         |                                                ✔️                                                 |       ❌       |        ✔️        |                      N/A                       |
| Исправление [Оригинальных багов](https://doomwiki.org/wiki/Engine_bug)<br>(почти всех) |                                                ✔️                                                 |      ✔️       |        ✔️        |                       ✔️                       |
| Поддержка лампа [`TRANMAP`](https://doomwiki.org/wiki/TRANMAP)                         |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Поддержка лампа [`UMAPINFO`](https://doomwiki.org/wiki/UMAPINFO)                       |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Поддержка лампа [`LANGUAGE`](https://zdoom.org/wiki/LANGUAGE) и CSV                    |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Поддержка BOOM/MBF<br>и их расширений                                                  |                                                 ❌                                                 |       ❌       |        ❌         |                       ❌                        |
| Совместимость с оригинальными<br>демо записями                                         |                                                ✔️                                                 |    Низкая     |        ✔         |                     Низкая                     |

<a name="3"></a><sup>[3](#3)</sup> _Ламп или параметр командной строки `-deh`, включая расширения BEX и дополнительные стейты из
[Doom Retro](https://github.com/bradharding/doomretro/wiki/INFORMATION-FOR-MAPPERS#DEHACKED-LUMPS)._


## 2. Установка и запуск

**Минимальные системные требования:**

* Операционная система:
  * Microsoft Windows: XP / Vista / 7 / 8.1 / 10 / 11 (32-х и 64-х битные издания)
  * Linux
* Процессор:
  * Intel Celeron/Pentium III или выше
  * AMD Athlon или выше
* Оперативная память: не ниже 256 MB
* Дисковое пространство: не ниже 64 MB

**Необходимые IWAD-файлы для запуска:**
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

_Игры HACX, Strife и Chex Quest не поддерживаются, и работа по их переводу не велась._

**Где найти официальные файлы IWAD?**

Серия этих игр не характеризуется как "Abandonware", и может быть легально приобретена в игровых магазинах:

* Steam: http://store.steampowered.com
* GOG.com: https://www.gog.com

**Куда помещать файлы IWAD?**

Файлы IWAD необходимо помещать в корневую папку с исполняемыми файлами.

**Как запустить игру?**

Предусмотрено несколько вариантов:

1) Штатная команда `-iwad`. Пример запуска DOOM II: `inter-doom –iwad DOOM2.WAD`
2) Создание пакетных bat-файлов по аналогии команды выше.

Указывать `-file` для подгрузки русскоязычных ресурсов не нужно, порт самостоятельно загрузит их в зависимости от запущенной игры.

**Уточнения:**
* Вад "Sigil" запускается через `-file`, то есть: `inter-doom -file sigil.wad`.
* Дополнение "No Rest for the Living" запускается через `-file`, то есть: `inter-doom -file nerve.wad`.
* Дополнение "Hexen: Deathkings of the Dark Citadel" запускается через `-file`, то есть: `inter-hexen -file hexdd.wad`.


## 2.1. Автозагрузка на базе директорий

Укажите в параметре конфигурации `autoload_root` путь к корневой директории автозагрузки
или задайте его с помощью параметра командный строки `-autoloadroot <dir>`.  
В заданной директории создайте директорию с именем вада (например `doom.wad`, `nerve.wad`, т.д.)
и поместите в неё PWADы и/или Dehacked патчи, которые вы хотите автоматически загружать после этого вада.  
Автозагрузка работает только для явно указанных вадов (то есть для IWADа или PWADов,
загруженных с помощью параметра командной строки `-file <path> ...`).  
Чтобы отключить автозагрузку, используйте параметр командной строки `-noautoload`.

Порядок загрузки:
1) Явно указанный wad
2) Ассоциированные внутренние ресурсы
3) Ассоциированные автоматически загруженные файлы в не специфицированном порядке
4) Следующий явно указанный wad


## 3. Параметры командной строки

Полный список поддерживаемых параметров командной строки можно найти на [странице CLI](https://github.com/Russian-Doom/russian-doom/wiki/CLI-(Rus)).

Наиболее интересны следующие:

`-vanilla`

По аналогии версии для DOS, режим единовременно отключит все визуальные улучшения, однако без каких-либо изменений в конфигурационном файле  
**Уточнение**: баги оригинальной игры данный режим не возвращает.

`-beta`

Запуск эмуляции Doom Press Beta.

`-jaguar`

Запуск эмуляции Doom для Atari Jaguar.

`-complevel <n>`

Включает различные баг-фиксы и улучшения для максимальной совместимости с другими (связанными) портами Doom.
В Поддерживаемые значения: `0` - Doom v1.2, `1` - Doom v1.666, `2` - Doom v1.9, `3` - Ultimate Doom, `4` - Final Doom


## 4. Привязки клавиш и поддержка контроллера

Все привязки клавиш можно настроить в меню "Настройки управления".
Любая функция может быть привязана к любой клавише клавиатуры, любой кнопке мыши или любой кнопке контроллера.
Функция может быть привязана к нескольким клавишам, но одна клавиша может быть привязана только к одной функции,
за исключением некоторых функций, которые не пересекаются в игровом процессе.

Некоторые новые привязки по умолчанию:
```
 ~ .......... переключение обзора мышью
 CapsLock ... переключение режима постоянного бега
 X .......... переключение прицела

 O .......... переключение режима наложения карты
 R .......... переключение режима поворота карты
```

Поддержка контроллера реализована с использованием SDL Controller API
и основываться на подобных геймпаду Xbox привязках кнопок контроллера.
Если ваш контроллер не поддерживается в SDL, вы можете использовать [SDL2 Gamepad Tool](https://generalarcade.com/gamepadtool/),
чтобы добавить привязку для вашего контроллера через переменную окружения.

В меню "Настройки геймпада" вы можете найти настройки для каждого контроллера (контроллеры различаются по их GUID):
* Назначение для каждой оси:
  * Движение
  * Движение боком
  * Поворот
  * Вертикальный обзор
  * Нет (кнопка)
* Чувствительность и мертвая зона для каждой оси.
* Инверсия каждой оси.


## 5. Игровые улучшения

Существует множество настроек игрового процесса, которые можно переключать в меню опций.
Некоторые из них являются визуальными улучшениями, которые делают игру более привлекательной,
в то время как другие могут изменить игровой процесс (будьте осторожны, это может привести к поломке некоторых карт!)

**Игровая механика**

* **Строгий оригинальный режим:** Существует множество мелких исправлений ошибок,
  которые иногда в большей или меньшей степени влияют на игровую механику.
  Установив эту опцию в положение "Вкл", все исправления будут отключены для сохранения 100% оригинальной игровой механики.
  Значения "небезопасных" опций игрового процесса изменены не будут, они просто будут затемнены, чтобы указать на их не активность.

**Графика**

* **Брайтмаппинг:** Эта опция включает брайтмапы для игровых текстур, что заставляет яркие области на некоторых текстурах светится в темноте.
  Отключите эту опцию если вы играете в вад, который заменяет текстуры, чтобы избежать проблем с брайтмапами.
  Значение по умолчанию - "Вкл".
* **Имитация контрастности:** При отключении этого параметра стены больше не будут казаться светлее под определенными углами,
  что имитирует то, как их обычно отображают консольные порты Doom.
  Значение по умолчанию - "Выкл".
* **Прозрачность объектов:** Включите это, чтобы некоторые снаряды казались до определенной степени прозрачными.
  Значение по умолчанию - "Вкл".
* **Эффект шума:** Спектры и игроки, находящиеся под воздействием Сферы Размытия, используют эффект,
  придающий им нечеткий вид, из-за которого их трудно разглядеть.
  * "Оригинальный" - это то, как оригинальный Doom отображает эффект.
  * Значение "Оригинальный (Ч/Б)" окрашивает все, что находится за эффектом, в оттенки серого.
  * Значение "Улучшенный" и "Улучшенный (Ч/Б)" работают аналогично,
    только вместо оригинального эффекта из Doom используется эффект International Doom,
    который исправляет ошибки, связанные с эффектом.
  * "Полупрозрачный" придает эффекту размытости тот же визуальный эффект, что и опция "Полупрозрачность".
  
  Значение по умолчанию - "Улучшено".
* **Разноцветная кровь и трупы:** Включение этого параметра позволяет некоторым монстрам
  истекать кровью других цветов, отличных от обычного красного.
  Значение по умолчанию - "Вкл".
* **Анимация жидкостей:** Если для этого параметра установлено значение "Улучшенная", жидкие текстуры, такие как вода, кислота
  или кровь, будут слегка завихрятся, придавая им более живой вид.
  Значение по умолчанию - "Улучшенная".
* **Неуязвимость окрашивает небо:** В оригинальном Doom получение сферы неуязвимости
  окрасит всю геометрию уровня в инвертированные оттенки серого, за исключением неба.
  С включенной опцией она также повлияет на небо.
* **Режим отрисовки неба:** "Оригинальный" отображает небо как в оригинале,
  в то время как при "Линейном" небо больше не "растягивается" по горизонтали (это более заметно при широкоэкранном разрешении),
  что предотвращает эффект "рыбьего глаза", который может беспокоить некоторых игроков.
* **Зеркальное отражение трупов:** Этот параметр позволяет мёртвым монстрам и трупам на карте быть отраженными со случайным шансом,
  что может обеспечить визуальное разнообразие на уровне, особенно на карте, где убито много монстров.
* **Зеркальное отражение оружия:** Включение этого параметра горизонтально отразит оружие.
  Это не имеет особого практического применения, кроме как сделать игру более приятной для левшей.

WIP


## 6. Предыстория проекта

Авторами первых русскоязычных версий переводов игр DOOM являлись я (Юлиан Нечаевский, в те года известный под псевдонимом "Andrew SheparD")
и Сергей "Districh" Иванов. Это было в далёких 2000-2001 годах, и общее качество оставляло желать лучшего.
Но здесь нужно сделать поправки как на возраст, а тогда мы были пятнадцатилетними подростками, так и на средства для работы.
В те года не было ни общедоступной информации, в нынешнем понимании, ни готовых литературных переводов текстов и названий уровней,
ни знания программы Adobe Photoshop и иже с ней.

Зато был юношеский энтузиазм и обилие свободного времени!

Исторически принято считать, что над переводом мы работали вместе.
Это не совсем так – над переводами мы работали не совместно, а параллельно, помогая и советуясь друг с другом.
Но так или иначе, отношения мы всегда поддерживали дружеские и никогда не конкурировали.
Да, это факт, что качество той работы было не на достаточном уровне, но мы были действительно первыми, кто смог это сделать.
Настоящими пионерами в области перевода игры DOOM на русский язык, и этого из истории не вычеркнуть.

И вот, спустя достаточно много лет, мне стало интересно довести мой проект до логического завершения и должного уровня качества,
в полной мере применив все свои навыки, полученные за столь большое количество прожитых лет.

Порт Chocolate Doom был выбран не случайно – это единственный порт, максимально точно интерпретирующий ту самую, настоящую версию игры для DOS.
В первую очередь меня интересовал перевод контента игры, но в последствии появился своего рода "азарт", желание перевести не только игру,
но и программу настройки (setup.exe) и документы, упоминаемые в финальных экранах ENDOOM.

Удалось перевести и выпустить версию проекта для DOS, созданную, практически, по полной аналогии "тем самым" версиям,
выпущенным в далеких 1993-1994 годах. Наконец-то, Священный Грааль!

Я не уверен, первые ли сделанные мной переводы игр (не текстов) Heretic и Hexen в принципе, но я более чем уверен,
что это первые переводы выполненные в столь полном объёме.

Так или иначе, пусть рассудит история.

...И история рассудила по достоинству. Проект и его автор удостоились собственных страниц на всемирном ресурсе DoomWiki:

* https://doomwiki.org/wiki/International_Doom
* https://doomwiki.org/wiki/Julian_Nechaevsky


## 7. Благодарности

Автор проекта хочет выразить свою благодарность за техническую, лингвистическую, информационную, моральную и духовную поддержку:

**[Chocolate Doom](https://www.chocolate-doom.org) source port collective**
* Simon Howard, Thomas "CapnClever" Birkel, Mike "chungy" Swanson, Jonathan "jmtd" Dowland, James "Quasar" Haley

**[Crispy Doom](https://www.chocolate-doom.org/wiki/index.php/Crispy_Doom) source port**
* Fabian Greffrath

**[BOOM](https://doomwiki.org/wiki/Boom), [MBF](https://doomwiki.org/wiki/MBF) and [PrBoom+](http://prboom-plus.sourceforge.net/) source port families**
* Lee Killough, Rand Phares, Colin Phipps, Andrey Budko and other respected Authors

**[DOOM Retro](http://doomretro.com/) source port**
* Brad Harding

**[Russian GZDoom](https://i.iddqd.ru/viewtopic.php?t=1492) project and theleo_ua collective**
* theleo_ua, Nemrtvi, Invisible Warrior, NormanSeven, RICALHO MILOS, Kenon

**Significant development and technical assistance**
* Dasperal

**[RiscOS Doom](https://github.com/jeffdoggett/Doom) source port**
* Jeff Doggett

**[RUDE](https://github.com/drfrag666/RUDE) source port**
* drfrag

**[PCDoom](https://github.com/nukeykt/PCDoom-v2) source port**
* Alexey Khokholov

**[Doom Vanille](https://github.com/AXDOOMER/doom-vanille) source port**
* Alexandre-Xavier "AXDOOMER" Labonté-Lamoureux

**[Chocorenderlimits](https://doomwiki.org/wiki/Chocorenderlimits) and [Strawberry Doom](http://remood.org/) source ports**
* RestlessRodent aka GhostlyDeath

**[SDL](https://www.libsdl.org/), [SDL_mixer](https://www.libsdl.org/projects/SDL_mixer/) and [SDL_net](https://www.libsdl.org/projects/SDL_net/)**
* Sam Lantinga

**[DOSBox](http://www.dosbox.com/) emulator**
* The DOSBox Team, SDL2 patch by NY00123

**Render interpolation code**
* Alex "AlexMax" Mayfield

**Gravis Ultrasound synth by Advanced Gravis Computer Technology**
* GUS patches provided by Simon Howard ([dgguspat.zip](https://www.doomworld.com/idgames/music/dgguspat))
* Optimized mapping file for Doom by Simon Howard ([gusgonna.zip](https://www.doomworld.com/idgames/sounds/gusgonna))
* Optimized mapping file for Heretic by Tom Klok ([ht_gus1m.zip](https://www.doomworld.com/idgames/sounds/ht_gus1m))
* Optimized mapping file for Hexen by Colin Caird

**Doom, Heretic and Hexen 21:9 widescreen assets based on [WidePix](https://github.com/nashmuhandes/WidePix), created by**
* Nash Muhandes

**[GENMIDI](https://www.doomworld.com/forum/topic/97388-update-hisymaks-genmidi-an-enhanced-genmidi-lump-for-opl-synth/) sound bank for Jaguar Doom TC**
* Hisymak

**Korax Russian voiceover**
* Andrew Grischenko, Nemrtvi

**And also:**
* Maxim "MaxLeon" Pyanov, Oleg Zik, Oleg “Kai” Sudarikov, [LeD] Jake Crusher, Dmitry D. Chernov aka Black Doomer, Manul12, PVS, Alex, VlaDMiR, Shadowman, Y-Dr. Now, MAJOR93MOREAU, Sergey "Districh" Ivanov, Zodomaniac, David Carlier, Tamás "BlooD2oo1" Mélykuti, Pavel "Corak" Zegelman, Michael Francis, Danfun64, Sabhotep, mykola-ambar, hfc2x, Daniil Petrov, Manuel Alfayate Corchete, Orfeus94, Artyom "Allard" Andreyev, Dwars, mtvile666, Wells Lu, Terry Hearst, CthulhuInACan, Michael Day, NightFright, autreart, Roman Fomin, Gibbon, Paul Haeberli, Peter Porai-Koshits

- Heretic widescreen HUD by Hellser, Neoworm, TerminusEst13 and PSTrooper

* Gameplay features documentation and significant suggestions by [cubebert](https://github.com/cubebert-github)
