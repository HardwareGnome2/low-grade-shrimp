# Prawn to Be Wild

A darkly comic exploration platformer with RPG levelling, set in a neglected aquarium. You start as a see-through C-grade crystal shrimp. Eat, pinch, molt and rise until somebody finally notices.

May contain traces of horse.

**Live:** https://hardwaregnome2.github.io/low-grade-shrimp/

## Play

Use the link above, or open `index.html` in a browser. There is nothing to install or build, and it works offline.

| Key | Action |
|---|---|
| Arrows or A / D | Walk. Push into a wall and press up or down to climb |
| Space | Jump, then two swim kicks |
| J or X | Pinch |
| K or Shift | Tail-flick, once learned |
| L | Secret art, once learned and the spirit gauge is full. L again skips the show |
| Hold L | Super Shellfish at SS grade, two-minute cooldown |
| E | Talk, rest, molt |
| Q | Wear your old shell, once found |
| Esc or P | Pause |
| M | Sound on, music off, sound off |

Old Takeshi turns up along the way, a while after each molt, with one new claw technique at a time. Combos grow from three to six strikes, the claw changes shape with every grade, and each grade has its own secret art. The pause menu lists the ones you know. He brings Steven, his best student, to try it on. Steven is a moss ball. Nobody has noticed. Gary sells better goods, at worse prices, the higher your grade.

Gamepads work too: plug one in and press any button on it. If a button does the wrong thing, open **Options**, choose **Set up gamepad** and press the buttons you want. The layout is remembered for that gamepad.

A PS5 DualSense is recognised by name. On-screen tips show its own buttons (Cross, Square, R1), the touchpad opens the world map, and it rumbles in browsers that support that, such as Chrome and Edge. Rumble can be turned off in **Options**.

Touch screens get a floating joystick and on-screen buttons. Phones get a smaller display and play best sideways. Progress is saved in the browser every few seconds and when you leave.

## Options

In the main and pause menus: 30 or 60 frames a second, sharpness, frame counter, full screen, screen shake, flashes, less movement, bigger text, volumes, special attack cutscenes, manga between levels, joystick size and side, and which keys do what.

## Two players

Choose **Two players** in the main menu for split screen on one device. Online play with a code only works in the version hosted on claude.ai.

## Bosses

Every boss and level guardian has three stages and its own battle music. Hits only count while its guard is down, and each of the fifteen level guardians has its own trick for getting there: ring a bell for the blind one, freeze when Grandmother looks, pull the chain on Linda, and so on. The game tells you the trick when you meet them.

## Chapters

Pick where to go on the world map. It opens when you continue a saved game, after a boss, and from the pause menu. New stops appear as you find them.

Each map has one gold portal, at its very end, that leads to the next one. Use the world map to go back. A short manga scene plays the first time you reach a new place. Watch them again under **Cutscenes** in the main and pause menus, or switch them off in **Options**.

1. **The neglected tank**, up to Baron Flourish.
2. **The Intake and The Bucket.** Beat the Baron, then look behind his favourite glass. Ride the currents, feed the Impeller until it chokes, and meet Kenneth.
3. **The Carpet and Under the Sofa.** Out of the water, past a devout vacuum cleaner and a bored cat.
4. **The Show Tank.** Velvet, spotlights and three ropes. Step into the light and never do the same thing twice, then win Best in Show against Lord Percival. If you have already beaten the cat, it is stop 13 on the world map.

## The Stock List

Enemies drop cards, elites drop shiny ones, bosses leave one each, and the rest are hidden, handed over in conversation or sold by Gary in plain sleeves. The album is in the main and pause menus and gives a hint for every missing card. Each complete set has a small permanent reward. The collection is stored apart from your progress, so starting over never loses it. Found cards have a short manga backstory, with a speed slider at the top of the album. Shrimp you breed in the shop get cards of their own.

## The Shrimp Shop

A breeding sim in the main and pause menus. Its clock only runs while the game is open. Keep the water clean, breed real Neocaridina and Caridina varieties with recessive colour genes, fill orders, pay the rent and enter Takeshi's weekly show. Drag plants, food and equipment from the shop into the tank and move them about. There are 14 plants and eight grades of food. Shrimp gather to eat while it sinks and stop when they are full, and leftovers foul the water. Some cards from the Stock List help in the shop, and show wins send shiny cards back.

## Minigames

Under **Minigames** in the main and pause menus. Each one has a shiny card for the Stock List that can only be won there, and the full set of eight comes with a small horse.

| Game | What you do |
|---|---|
| Horse Racing | Bet crumbs on six horses. One of them is a worm |
| Whack-a-Kenneth | Pinch Kenneth when he pops out of a pipe. Not Takeshi |
| Strongly Worded | Pick the rudest polite reply before the time runs out. Five rivals: Gary, Takeshi, Cressida, Barry and Kenneth |
| Barry's Getaway | Jump the rocks, take the cash, stay out of the shadow |
| Shrimp Idol | A rhythm game, sung by the best shrimp in your shop |
| Moon Defence | Send the moon's rocks back until it apologises |
| Keeper's Hand | Eat crumbs and act natural among forty shrimp. One or two players |
| Steven Bowling | Five frames. Steven is the ball |

Only Horse Racing uses crumbs. The tunes in Shrimp Idol are traditional or by Beethoven, and in the public domain.

## Changing things

Everything is in `index.html`: drawing, sound and game rules, with no libraries.

| What | Where |
|---|---|
| Sizes, food needed, movement, enemy health | `SIZE`, `NEED`, `MOVE`, `FOES` |
| Enemy species and how long they stay dead | `SPECIES`, `BACK` |
| Combat techniques | `LESSONS`, `attack()` |
| Secret arts and claws | `ARTS`, `ACTS` (the letter, the horse, the cardboard dragon, the cousin, the headband), `RESTING` (unused ones), `claw()` |
| Level layout | `solids`, `ROOMS`, `SPAWNS`, `FILM`, `CRUMB` |
| World map | `STOPS`, `BENDS`, `drawMap()` |
| Currents and blades | `flows`, `fans` |
| Bosses | `stepBaron()`, `stepImp()`, `stepKen()`, `stepPercy()` |
| The Show Tank and the ending | `ROPES`, `stepShow()`, `applaud()`, `stepSill()`, `drawSill()` |
| Cards, set rewards and hidden cards | `CARDS`, `SETS`, `PICTURE`, `STASH` |
| Dialogue | `SNOB`, `PEOPLE`, `WARES`, `EPITAPH` |
| Maps between the main ones, and the order of the road | `WINGS`, `LOOK`, `ROAD`, `LAND` |
| Manga between levels | `SCENES`, `showScene()` |
| Card backstories | `STORY` |
| Secret art cutscene and its sounds | `drawSigns()`, `POSE`, `kabuki()` |
| The Shrimp Shop | `Farm` |
| Minigames | `Arcade` |
| Exploration music | `SONGS` |
| Guardian music | `THEMES` |
| Boss music | `WAR_CH`, `WAR_TUNE`, `TRACKS` (`duelImp`, `duelKen`) and `score()` |

## Credits

Fonts: Grenze and Grenze Gotisch by Omnibus-Type, SIL Open Font License 1.1. Recorded sounds are CC0 samples, listed in `index.html`.
