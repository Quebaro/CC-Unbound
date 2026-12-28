<p align="center">
<a href="https://github.com/Quebaro/CC-Unbound/releases/latest"><img src="pictures/banner.jpg" alt="Crystal Chronicles: Unbound" width="100%"></a>
</p>

<p align="center"><b>The GameCube game on PC, with online play and without needing four GBAs.</b></p>

<p align="center">
<a href="https://github.com/Quebaro/CC-Unbound/releases/latest"><img src="pictures/download.png" alt="Download the newest version" width="360"></a>
</p>

<p align="center">
<a href="#how-to-start">How to start</a> &nbsp;·&nbsp; <a href="#the-modes">Modes</a> &nbsp;·&nbsp; <a href="#playing-online">Online</a> &nbsp;·&nbsp; <a href="#how-it-looks">How it looks</a> &nbsp;·&nbsp; <a href="#mods">Mods</a> &nbsp;·&nbsp; <a href="#controls-and-options">Controls</a> &nbsp;·&nbsp; <a href="#what-hasnt-been-tested-yet">What hasn't been tested yet</a>
</p>

So this is Final Fantasy Crystal Chronicles from the GameCube, running on PC as its own program. It's not an emulator with the game inside it. The game's own code has been rebuilt for Windows, and then I added the things this game always needed. Mainly online play, and not having to own four GBAs and four cables to play it with your friends.

You need your own disc image of the game. I don't supply the game or any of its files, and nothing from the disc is in the download.

## The short version

- **Built in GBAs**, so nobody needs a GBA and a cable anymore.
- **Up to four players**, at the same PC or online, and up to eight in Unbound 8. For online you just send your friends a code.
- **Four modes.** Original is the original game mode untouched, Chaliceless is without the chalice, in Unbound everyone can be on different maps, and Unbound 8 is the same thing with up to eight people.
- **Widescreen, up to 8K and 30, 60 or 120 fps.**
- **Bigger textures** made from your own disc, or your own texture pack.
- **Short loading.** Going between places takes about 2 to 3 seconds on my PC, and most of that is the game's own fades.
- **Mods**, with twelve of them already in there. One of them adds thirteen harder dungeons and a tower for after the final boss.
- **It updates itself.** You just press "Update".

What changed in each version is under [Releases](https://github.com/Quebaro/CC-Unbound/releases).

## What you need

- 64-bit Windows and a graphics card that can do Direct3D 11, which is basically anything from the last ten years.
- Your own disc image of the US version, first pressing. The European and Japanese ones don't work, and neither does the later US pressing.
- The image can be .iso, .gcm, .ciso or .rvz, so you don't have to convert anything.
- A controller is nice but you don't need one. I play with an 8BitDo Ultimate 2 and the controls work completely fine.

## How to start

1. Download `FFCC-Unbound-Setup.exe` from [Releases](https://github.com/Quebaro/CC-Unbound/releases/latest) and run it. It doesn't need admin rights. Windows might warn you since it doesn't know the program yet, and then you press "More info" and "Run anyway".
2. Open the game from the Start menu or the desktop. There is no separate launcher, it's all built right into the game.
3. Choose your disc image. You only do that once. It only asks again if the game can't find it, like if you move or delete it.
4. Pick your mode, how many players, resolution, widescreen or not, GBAs on or not and so on. The rest is under "Options".
5. Press Start and pick a new game or one of your saves. You're then right in it, the game doesn't ask you about singleplayer or multiplayer and loading a second time. It remembers what you picked for next time.

The start screen uses the actual GBA menu textures from the game, and it reads those from your disc too. So before you've chosen a disc it looks a bit plainer.

## The modes

<img src="pictures/original.jpg" alt="Original" width="100%">

**Original** is the original game mode untouched. So it's the same dungeons, enemies, story and rules as on the GameCube, and you have to stay together and carry the chalice. Nothing in how it plays is changed unless you turn something on yourself. You can play it alone, with up to four people at the same PC, or online.

<img src="pictures/chaliceless.jpg" alt="Chaliceless" width="100%">

**Chaliceless** is without the chalice, so you don't have to worry about staying inside the circle. You can play it alone or online.

Some bridges and gates only open when something stands on a plate in the ground, and alone you would normally put the chalice on it. So here you can drop something heavy from your bag on it instead, like magicite, metal, a barrel of something to drink or an artifact. An apple is too light obviously. What lies on the ground also stays there now instead of disappearing after a few minutes. There's room for more than 100 things on a map, and only after that the oldest one goes. It's the same in Unbound.

- Alone Mog still comes with you, he just doesn't have anything to carry. If you don't want him there at all, turn on Mogless and it's really just you.
- Online everybody sees their own character on their own screen.
- When you need to get through a miasma stream the host has the ring.

<img src="pictures/unbound.jpg" alt="Unbound" width="100%">

**Unbound** is the big one. It's also without the chalice, but here everyone can be on different maps at the same time if they want to. It's online only, since alone it would be the same thing as Chaliceless.

- You can go do your own thing and then come to where the others are, even if they are midway through something. If they're in a boss fight you come in at the start of the map, it doesn't teleport you into the fight.
- You always see on screen where the others are, also on the world map. You only see the picture and hearts of those who are on the same map as you.
- Each player gets their own ring for the miasma streams.
- If a boss is beaten while you're somewhere else you still get your mail. You open it on your GBA whenever you want to and take the reward.

<img src="pictures/unbound-four.jpg" alt="Four players on four different maps in Unbound" width="100%">

<p align="center"><i>One game in Unbound with everybody on their own map. You only see your own screen when you play, I put all four together here. All four ran on my PC, so it's not from a real online game between people.</i></p>

**Unbound 8** is Unbound with up to eight players. It's a mode of its own, so the normal Unbound is still there for four.

- The game itself only has room for four people in one place, so four is the most you can be on the same map. If a map is full you get one of your own instead, and you can go to the others as soon as somebody leaves.
- Player 5 to 8 have their own colors: pink, orange, turquoise and white.
- Everybody has one character, and all eight are in the same save.

## Whose character is it

Every character belongs to the player who made it, and the save remembers that no matter who hosts.

- **With four players** everybody has their own column when you pick a character, so the top and the bottom one. Player 1 has the first column, player 2 the second and so on. That's the same in all modes. At the same PC it goes by which controller you have, so player 2 always has the second column.
- **In Unbound 8** everybody has one place. The top row is player 1 to 4 and the bottom row is player 5 to 8.
- Characters from older saves don't belong to anybody yet, so whoever picks one first gets it.
- If all eight belong to other people, somebody new can't join that save.

## The GBAs

<img src="pictures/gba.jpg" alt="The built in GBAs below the game" width="100%">

The original needed a real GBA for every player, and that's probably the reason most people never got to play this properly. Here they're built in. They show up below the game and never cover the game screen. At the same PC you see everyone's GBA, online you only see your own.

You can't play with others without the GBAs ticked on the start screen, since the game needs them. Alone you can play with or without. If you have it on it's like a second screen, so it shows your map, your stats, the bonus goal and the radar. What the radar shows depends on how you painted Mog, just like on the GameCube. The menus are still on the big screen when you're alone, and Tab hides the GBA. You can also play the minigame in the moogle nests alone that way, against the computer.

## Playing online

1. Everybody needs the same version of the game, and everybody needs their own disc image.
2. The host picks a mode, then which save to play or a new game, and presses "Host a game". For Original you also set Players to "Online".
3. The host presses "Copy code" and sends it to the others.
4. The others paste it with Ctrl+V and press "Join a game". They get whatever mode the host picked.
5. The host starts the game. You don't have to wait for everyone, people can join later too.

**You all have the same save.** When you play online the save is yours together, so whenever somebody saves it's updated for everyone who's there. That means it doesn't have to be the same person hosting every time. Whoever starts next time just picks that save in the list and hosts it. Your own singleplayer saves are kept apart from this and never touched. If you play on with a shared save while the others play it too, you both keep your version, so nothing gets overwritten.

**You can join and leave whenever you want.** If the game is already running you use the same code and press "Join a game". Then you pick a character on your GBA, or make a new one. Everybody gets to see "X has joined" on their screen.

- In Original and Chaliceless you stand next to the others right away if they're in a town. If they're in a dungeon you come in at the next part of it.
- In Unbound you start in the home town and then make your way to where the others are. If you go to a map somebody is already on, you come in at the start of it.

If somebody leaves, the others just keep playing.

**If your game crashes** you can come back the same way. Use the same name and the same code and your character is as it was when you left. The game remembers the last code you used, and the host can press F6 to copy it again. It has to be the host's game that's still running though. If the host leaves, everyone else can keep playing on their own, and next time one of you hosts the save again.

**Connection** can be Online or LAN. Online uses Epic Online Services, and you don't need an Epic account for it. LAN is for when you're all on the same network. It works the same way, but there the host copies an address instead of a code.

**It's streamer friendly.** IP addresses are never shown anywhere in the game, and the code stays hidden until you press "Show code". Whoever has the code can join, so don't show that one on stream.

**If somebody gets out of step** with the others, the game fixes it on its own and you keep playing. They might see things jump for a moment, but nobody has to restart.

**Only play with people you trust.** In Unbound the PCs have to copy the running game from each other, and in the other two modes the host sends you theirs if you get out of step. If you don't want that last part, set repair=0 in settings.ini. Then you can still play, but nothing gets fixed in Original and Chaliceless.

## How it looks

<img src="pictures/compare.jpg" alt="The same moment in 640x448 like on the GameCube and in 8K with bigger textures" width="100%">

<p align="center"><i>Left is 640x448 like on the GameCube, right is 8K with bigger textures. I zoomed in on both so it's easier to see.</i></p>

Both are the exact same moment in River Belle Path, and the bigger textures are made from my own disc. It's all up to you though, so you can also play it exactly like it was.

<img src="pictures/boss.jpg" alt="A boss fight" width="100%">

It holds 120 fps at 8K on my RTX 3060 Ti in the places I measured. If your card is weaker just pick a lower resolution.

<details>
<summary><b>Everything I added to how it looks and plays</b></summary>

**Picture**

- **Widescreen** that really shows more of the game at the sides instead of stretching it. Enemies spawn properly for it too, so they don't pop in like you're playing in 4:3.
- **Resolution up to 8K.** It doesn't change the size of the window, it just draws the game a lot sharper.
- **60 or 120 fps** instead of 30, so everything moves a lot smoother. The game itself still runs at the same speed as always, so nothing gets faster or easier. You need a screen that can do 120 to see any difference between 60 and 120. If your PC can't keep up with 120 somewhere it goes down to 60 by itself until it can.
- **Bigger textures and texture packs.** How they work is under [Options](#controls-and-options).
- **Borders** that fit the game instead of black bars.

**Everything else**

- **Panels at the sides** that track your progress. Myrrh, which trees are ready, what element the chalice has, how long you've played and so on. No character stats, since you've got those on the GBA. They work with any number of players and online too, and you can turn them off. The right one can also show which spells make which when you put them together, so you don't have to look it up. F7 switches between them.
- **Stats at the blacksmith.** You see how strong the thing will be, how much better or worse that is than what you're wearing and what it does, before you pay for it.
- **Skip the opening** of a new game with Start. It's super long and one of the major things people complain about with this game.
- **Volume** for music, sounds and voices, so you can turn down just the one that annoys you. The + and - keys change the whole volume while you play.
- **Spell keys.** So instead of scrolling through your whole command list in the middle of a fight, you pick a place in it directly with 1 to 8 on the keyboard or the right stick.
- **The opening film** plays if you leave the title screen alone for a minute and a half, just like on the GameCube. It looks like it does on the disc, since it's an old compressed film and it only looked worse when I tried to sharpen it. In widescreen it fills the whole screen without getting stretched, and Start skips it.

</details>

## Changing how the game plays

These are under "Gameplay" in Options. Everything is off from the start, so if you just want the original game mode untouched you don't have to do anything. Online it's the host's choice that counts for everybody.

<details>
<summary><b>Show what you can change</b></summary>

- **Artifact Cloner.** If someone takes the artifact you wanted after a boss, it's still there for you. So no more fighting over them.
- **Caravan Banker.** A chest for the whole caravan where you can put items and gil for each other. Press L and R together on your GBA, in Tipa or on the world map. In Unbound it only works in Tipa.
- **Helper Mog.** If you're less than four in Original, Mog carries the chalice like he does in single player, so nobody has to be the one who's stuck with it. Press L and R together to call him.
- **Mage Mog.** In the original Mog only casts along every now and then. With this on he joins every spell and focus attack you do, like another player would. So Fire becomes Firaga, he makes it Gravity if you aim at something that flies and Holy if it's a ghost, and your focus attacks get an element. If he has the chalice he puts it down, casts and then picks it up again. Works alone in Original and Chaliceless, and together with Helper Mog if you're two or three.
- **Mogless.** When you play Chaliceless alone Mog stays at home. Then there's nobody to cast with, so instead you can fuse up to three magicite yourself in the command list, and you always have room for three. That way you can still make spells like Thundaga, and also Curaga, Clearaga, Graviga, Holyra and Slowga, which you normally need others for.
- **Full Village.** If you play alone Tipa is pretty empty, since every family there belongs to a character you made. With this on the other seven families live there too, so you don't have to make 8 characters just for that. You still pick your own family when you make your character, and those are the ones who write you letters. The neighbours have their shops, and whoever runs one always stands where the moogle of that house stands in the original, so you know where to go. At the festival some of them dance with you. If you make another character later, it just takes the place of one of them.
- **Magicite Collector.** Normally the magicite you picked up is gone when you leave a dungeon. With this on you keep it. You can't sell magicite though, since otherwise you'd be rich after one dungeon and money wouldn't mean anything anymore.
- **Food Glutton.** What you eat makes you stronger for 5 minutes, but in the US and European versions that's gone as soon as a new map loads. In the Japanese version it carries over. So with this on it does here too.
- **Enemy Scaler.** Enemies get tougher the more of you there are, and only the players who are actually on that map count. So in Unbound it changes when somebody comes or leaves.
- **New Game+.** When you've finished the game, press A at The End. Then you start over in the first year with everything you have, and the enemies are stronger each time. Dungeons also keep getting harder after the third time.
- **Randomizer.** Other things in the chests, and if you want to other artifacts after bosses and other elements in the miasma streams. You can always get through the streams, it never locks you out. Magicite stays where it is since you need it for some doors.
- **Randomizer Seed.** The code that decides what the randomizer does. Same seed, same game, so you can send it to a friend and get exactly the same thing.

</details>

## Mods

Every mod is a folder in `mods`, next to the game, and you turn them on under Mods in Options. A mod can replace textures and files from the game, change how strong things are, and make things happen when something else does, like giving everyone gil when a boss dies.

Twelve of them come with the game, and they are all off until you turn them on.

<img src="pictures/endgame.jpg" alt="Endgame Challenger" width="100%">

**Endgame Challenger** is for when you've beaten the final boss. The remaster has thirteen hard dungeons, and this is my version of them with only what's on your own disc. They have about one and a half times the monsters. The Tower has as many as I can fit, which is almost 200 on the biggest maps, and the original could only do 64. There's always a safe area where you come in though, so you don't get jumped right away. The normal dungeons keep the monsters they always had.

- It's the same maps and bosses in other colors, the land too, with more enemies that take more and hit harder.
- Each one has its own thing to prepare for, like hits that stop you or enemies that don't care about fire.
- The bosses give new weapons, armor and materials.
- When you've beaten all thirteen you can go into **The Tower**, where you play all of them again in a row without a stop, with other monsters in them. It's very long, so the game warns you before you go in. You can leave, but then you have to start over from the first dungeon the next time, and it's the same if you lose.
- After The End you can go home, and then your **endgame year** starts. The hard dungeons are on the world map now, so you just go there like you always do, in any order you want. When you've beaten all thirteen, Mount Vellenge turns into The Tower.
- If you want the original dungeon back for a bit, hold L and R together in your village or on the world map and turn the hard one off. You can also start the endgame year there if you finished the game before I made this.
- New Game+ is in the same list, so you can start over before the dungeons, before the tower or after it. That ends the endgame year, however what you've opened stays open.

| Falling Leaves Path | Rainy Ruins |
|:---:|:---:|
| <img src="pictures/leaves.jpg" alt="Falling Leaves Path" width="100%"> | <img src="pictures/rain.jpg" alt="Rainy Ruins" width="100%"> |
| **Frozen Sluice** | **Moonlit Desert** |
| <img src="pictures/frozen.jpg" alt="Frozen Sluice" width="100%"> | <img src="pictures/desert.jpg" alt="Moonlit Desert" width="100%"> |

<details>
<summary><b>The other eleven</b></summary>

- **Pain Seeker**: monsters take more to beat and hit a lot harder.
- **Speed Caster**: you choose how long you have to charge a spell. It goes from instant, so the ring is there right away, all the way to 3x slower if you want it harder. Instant makes the game a lot easier obviously, so that goes well with Pain Seeker. You can do the same for focus attacks, but that one you change in the mod's rules.txt.
- **Jackpot Hunter**: beating a boss gives everybody 1000 gil and a design.
- **Monster Grower**: giant monsters, or tiny ones, if you change the number in it.
- **Bighead**: big heads for everybody, monsters too.
- **Monster Rush**: twice as many monsters. The game can only have 64 on a map though, so on maps that are already full the rest come later, when you've beaten others.
- **Night Walker**: every dungeon and every map is super dark outside of the chalice ring. So stay close to whoever carries it. In Chaliceless and Unbound there is no chalice, so there every player has the same circle of light around them.
- **Light Modernizer**: in the original the shine on metal is a small picture that hangs on the camera, so it looks the same wherever you stand. With this one metal actually looks like metal, and the shine on it comes from where the light really is. There are real shadows now, with proper dark and light colors, and spells, lamps and the chalice light up the ground around them. You can turn each of the three parts off or make it stronger. It's still a work in progress, so it doesn't look right everywhere yet. It needs a bit more from your graphics card, so if it gets slow turn it off.
- **Clan Painter**: every tribe wears its own color.
- **GBA Polisher**: the GBA screens without the jagged edges.
- **Skin Changer**: wear a suit or look like the people you meet on the way. Every tribe has two suits you can wear right away: Knight and Dark Knight for Clavat, Dragoon and Samurai for Lilty, Black Mage and White Mage for Yuke, Ninja and Corsair for Selkie. Then there are the people from the game. There are 18 of those, like Sol Racht, the Black Knight, Fiona, Amidatty and Bal Dat, and you can only wear those from your own tribe.
  - You unlock the people by meeting them, so for caravans you have to run into them on the road. If you've already played for a while it looks in your diary to see which caravans you've met.
  - Hold L and R together in your village or on the world map to pick one, and you wear it from the next map on.
  - It only changes how you look, not your stats or weapons. The small face next to your hearts and the character screens still show your own look.

</details>

**Making your own:** they are just text files, so open one, change a number and see what happens. How it all works is in `mods/READ ME.txt`, and you don't need to be able to program.

**Online** everybody needs the same mods. If you don't have them it tells you, instead of just breaking. The ones that only change how it looks don't count, so Night Walker, Light Modernizer, Clan Painter and GBA Polisher you can turn on just for yourself.

## Controls and options

<details>
<summary><b>Controls</b></summary>

This is how it is from the start. You can change all of it under "Keys" and "Controller" in Options.

| Game | Keyboard | Controller |
|---|---|---|
| Move | WASD | Left stick |
| D-pad | Arrow keys | D-pad |
| A | X | A |
| B | Z | X |
| X | V | B |
| Y | F | Y |
| L / R | Q / E | Triggers |
| Z | C | Right bumper |
| Start | Enter | Start |

With the GBAs you play on GBA buttons instead:

| GBA | Keyboard | Controller |
|---|---|---|
| Move | WASD or arrow keys | Left stick or D-pad |
| A / B | X / Z | A / B or X |
| L / R | Q / E | Bumpers or triggers |
| Select | C or Backspace | Back |
| Start | Enter | Start |

- **F1 to F4** choose which player the keyboard controls. Every controller you plug in is a player as well.
- **Tab** changes the size of the GBAs. Without GBAs it makes room for the side panels instead, or takes them away again.
- **F5** switches between widescreen and 4:3, just not online.
- **F6** copies the code again if you're the host online, for somebody who dropped out.
- **F7** switches the right panel between the myrrh trees and which spells make which.
- **F11** is full screen. If you have an ultrawide and don't want the game to take all of it, set "Full screen" to 21:9, 16:9 or 4:3 on the start screen. Then the window itself only gets that big, in the middle of your screen.

</details>

<details>
<summary><b>Options</b></summary>

There is an "Options" button on the first page of the start screen. That's where you find the volumes, the spell keys, 60 and 120 fps, HD textures, the gameplay settings and the mods.

**Dolphin save** takes a save you made in Dolphin and puts it on your memory card here. It reads both a single save (`.gci`) and a whole memory card (`.raw`). It has to be from the US version, and it never writes over a save you already have.

**Spell keys** has three choices. "Choose" jumps to that place in your command list, so then you use it with A like you always do. "Choose and use" does it right away as well. And if you don't want it at all you just turn it off.

**Bigger textures** takes the textures from your own disc and makes them 4 times bigger. You press it once, it takes a few minutes and about 2 GB, and then HD textures gets turned on for you. If you close the game in the middle of it, it continues where it was next time you press it. The biggest ones only get 2 times bigger, and the letters are made the first time they show up in the game. So it's sharper and cleaner, however it can't invent details that were never there. They end up in `textures/bigger`, and if you delete that folder everything is back to how it was.

**HD textures** turns them on, or a texture pack if you have one. If you want the bigger textures but don't like how smooth the text gets, pick "On, text as it was". Then the world and the characters are upscaled and the letters look exactly like they do on the disc. However text that is really a picture, like "New Game" on the title screen, still gets upscaled.

**Texture packs** go in a folder called `textures` next to the game. I don't have a pack to give you, however packs that use the usual names (they start with `tex1_`) should work, both PNG and DDS. Whatever you put in there yourself always wins over the ones the game made, so you can replace them one at a time.

**Making your own pack:** turn on "Save the originals" under Mods and play for a bit. Every texture you come across ends up in `textures/originals` with the right name. Then you just change the ones you want and put them in `textures`.

</details>

## What hasn't been tested yet

I'd rather just tell you than have you find out yourself.

- **The whole game from start to end.** Every dungeon and boss has been played by a test player that I built for it, and they all work. However that one cheats a bit, so obviously it's not the same as real people playing the whole game, and nobody has done that yet.
- **Online between two PCs over the internet.** It has been tested a lot, but only with several copies on one PC. The same goes for Unbound 8, no eight real people have played it yet.
- **How hard the hard dungeons are.** Only the test player has played them, so that's my best guess. The remaster's own models, maps and gear looks aren't on your disc either, so the new gear looks like gear from the original.
- **New Game+ and the randomizer all the way through.** Only the test player has played them, so there might be something odd in there.
- **Slower PCs.** 60 fps needs a bit more from your PC, and 120 a bit more than that. If it gets uneven, turn it down.
- **Saves from a real GameCube or from Dolphin.** I've only tried it with saves I made myself, so keep a backup of yours.
- **Coming back after you dropped out** over the internet. It works between copies on one PC.

If something breaks, tell me under [Issues](https://github.com/Quebaro/CC-Unbound/issues) here on GitHub. Write what you were doing, which mode you played and if it was online, and add the `log.txt` that's next to the game. If it was online, the `log.txt` from the others helps too.

## Updates and saves

When there is a new version the game gets it by itself, and you get a button on the start screen that says "Update". Press it and the game restarts with the newest version, no matter how many you've missed. Your saves and settings stay as they are.

Your saves are in the `saves` folder where you installed the game. If you uninstall the game they are left there, so you don't lose anything.

If the game says online needs Microsoft's Visual C++ runtime, get it [straight from Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe). The installer asks about it if you don't have it, and most people already do.

## Credits

This is built on the [Final Fantasy Crystal Chronicles decompilation](https://github.com/zcanann/FFCC-Decomp) by zcanann and everyone who worked on it, which is free for anyone to use. None of this would have been possible without them.

This is a fan project. It has nothing to do with Square Enix or Nintendo, and the game belongs to them. You need your own copy.
