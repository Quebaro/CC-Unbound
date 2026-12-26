<p align="center">
<a href="https://github.com/Quebaro/CC-Unbound/releases/latest"><img src="pictures/banner.jpg" alt="Crystal Chronicles: Unbound" width="100%"></a>
</p>

<p align="center"><b>The GameCube game on PC, with online play and without needing four GBAs.</b></p>

<p align="center">
<a href="https://github.com/Quebaro/CC-Unbound/releases/latest"><img src="pictures/download.png" alt="Download the newest version" width="360"></a>
</p>

<p align="center">
<a href="#how-to-start">How to start</a> &nbsp;·&nbsp; <a href="#the-modes">Modes</a> &nbsp;·&nbsp; <a href="#playing-online">Online</a> &nbsp;·&nbsp; <a href="#how-it-looks">How it looks</a> &nbsp;·&nbsp; <a href="#mods">Mods</a> &nbsp;·&nbsp; <a href="#controls-and-options">Controls</a> &nbsp;·&nbsp; <a href="#what-doesnt-work-yet">What doesn't work yet</a>
</p>

So this is Final Fantasy Crystal Chronicles from the GameCube, running on PC as its own program. It's not an emulator with the game inside it. The game's own code has been rebuilt for Windows, and then we added the things this game always needed. Mainly online play, and not having to own four GBAs and four cables to play it with your friends.

You need your own disc image of the game. We don't supply the game or any of its files, and nothing from the disc is in the download.

## The short version

- **Built in GBAs**, so nobody needs a GBA and a cable anymore.
- **Online with a code.** Copy it, send it to your friends and that's it. You don't need an Epic account.
- **Three modes.** The game as it was, one without the chalice, and one where everyone can be on different maps.
- **Widescreen, up to 8K and 30, 60 or 120 pictures a second.** It holds 120 at 8K on my RTX 3060 Ti in the places I measured, so if your card is weaker just pick a lower resolution.
- **Short loading.** Going between places takes about 2 to 3 seconds on my PC, and most of that is the game's own fades.
- **Bigger textures** made from your own disc, or your own texture pack.
- **Mods**, with ten of them already in there. One of them is thirteen harder dungeons and a tower for after the final boss.
- **It updates itself.** You just press "Update".

What changed in each version is under [Releases](https://github.com/Quebaro/CC-Unbound/releases).

## What you need

- 64-bit Windows and a graphics card that can do Direct3D 11, which is basically anything from the last ten years.
- Your own disc image of the US version, first pressing. The European and Japanese ones don't work, and neither does the later US pressing.
- The image can be .iso, .gcm, .ciso or .rvz. Compressed .rvz works too now, so you don't have to convert anything.
- A controller is nice but you don't need one. I play with an 8BitDo Ultimate 2 and the controls work completely fine.

## How to start

1. Download `FFCC-Unbound-Setup.exe` from [Releases](https://github.com/Quebaro/CC-Unbound/releases/latest) and run it. It doesn't need admin rights. Windows might warn you since it doesn't know the program yet. Then you press "More info" and "Run anyway".
2. Open the game from the Start menu or the desktop. There is no separate launcher, it's all built right into the game.
3. Choose your disc image. You only do that once. It asks again if the game can't find it, like if you move or delete it.
4. Pick your mode, how many players, resolution, widescreen or not, GBAs on or not and so on.
5. Press Start. It remembers what you picked for next time.

The start screen uses the actual GBA menu textures from the game, and it reads those from your disc too. So before you've chosen a disc it looks a bit plainer.

## The modes

<img src="pictures/original.jpg" alt="Original" width="100%">

**Original** is the game as it is. You can play it alone, with up to four people at the same PC, or online.

<img src="pictures/chaliceless.jpg" alt="Chaliceless" width="100%">

**Chaliceless** is without the chalice, so you don't have to worry about staying inside the circle. You can play it alone or online. Alone Mog still comes with you, he just doesn't have anything to carry. Online everybody sees their own character on their own screen, and when you need to get through a miasma wall the host has the ring.

<img src="pictures/unbound.jpg" alt="Unbound" width="100%">

**Unbound** is the big one, and it's online only since alone it would be the same thing as Chaliceless. It's also without the chalice, but here everyone can be on different maps at the same time if they want to. You can go do your own thing and then come to where the others are, even if they are midway through something. If they're in a boss fight you come in at the start of the map, it doesn't teleport you into the fight. Each player gets their own ring for the miasma walls. And if a boss is beaten while you're somewhere else you still get your mail. You open it on your GBA whenever you want to and take the reward. You always see on screen where the others are, also on the world map, and you only see the picture and hearts of those who are on the same map as you.

<img src="pictures/unbound-four.jpg" alt="Four players on four different maps in Unbound" width="100%">

<p align="center"><i>One game in Unbound with everybody on their own map. You only see your own screen when you play, I put all four together here. All four ran on my PC, so it's not from a real online game between people.</i></p>

If somebody's game gets out of step with the others, it gets put right on its own and you keep playing. They might see things jump for a moment, but nobody has to restart.

Only play online with people you trust though. In Unbound the PCs have to copy the running game from each other, and in the other two modes the host sends you theirs if you get out of step. If you don't want that last part, set repair=0 in settings.ini. Then you can still play, but nothing gets put right in Original and Chaliceless.

## The GBAs

<img src="pictures/gba.jpg" alt="The built in GBAs below the game" width="100%">

The original needed a real GBA for every player, and that's probably the reason most people never got to play this properly. Here they're built in. They show up below the game and never cover the game screen. At the same PC you see everyone's GBA, online you only see your own.

You can't play with others without the GBAs ticked on the start screen, since the game needs them.

## Playing online

1. Everybody needs the same version, and everybody needs their own disc image.
2. The host picks a mode and presses "Host a game". For Original you also set Players to "Online".
3. The host presses "Copy code" and sends it to the others.
4. The others paste it with Ctrl+V and press "Join a game". You get whatever mode the host picked.
5. When everyone is in the list the host starts the game.

It uses Epic Online Services, and you don't need an Epic account for it. You play on the host's saves and everybody keeps a copy. Nobody can join after the game has started, so make sure everyone is in first.

It's streamer friendly as well. IP addresses are never shown anywhere in the game, and the code stays hidden until you press "Show code". Whoever has the code can join, so don't show that one on stream.

## How it looks

<img src="pictures/compare.jpg" alt="The same spot at the resolution of the GameCube and in 8K with bigger textures" width="100%">

<p align="center"><i>Left is the resolution of the GameCube, right is 8K with bigger textures.</i></p>

Both are the exact same moment in River Belle Path, and the bigger textures are made from my own disc. Everything is up to you though, so you can also play it exactly like it was.

<img src="pictures/boss.jpg" alt="A boss fight" width="100%">

<details>
<summary><b>Everything else we added</b></summary>

- Widescreen that really shows more of the game at the sides instead of stretching it. Enemies spawn properly for it too, so they don't pop in like you're playing in 4:3.
- Resolution up to 8K. It doesn't change the size of the window, it just draws the game a lot sharper. The textures are still the original ones, unless you make them bigger or put in a texture pack.
- The opening film plays if you leave the title screen alone for a minute and a half, just like on the GameCube. In widescreen it fills the whole screen without getting stretched. Otherwise it looks like it does on the disc, since it's an old compressed film and it only looked worse when we tried to sharpen it. Start skips it.
- You can skip the opening of a new game with Start. It's super long and one of the major things people complain about with this game.
- A button that makes all the textures from your own disc 4 times bigger, letters included. More about that below.
- Panels at the sides that track your progress. They work with any number of players and online too, and you can turn them off if you don't want them. Myrrh, which trees are ready, what element the chalice has, how long you've played and so on. No character stats, since you've got those on the GBA.
- Volume for music, sounds and voices, so you can turn down just the one that annoys you. The + and - keys change the whole volume while you play.
- Spell keys. So instead of scrolling through your whole command list in the middle of a fight, you pick a place in it directly with 1 to 8 on the keyboard or the right stick.
- HD texture packs. More about that below.
- 60 or 120 pictures a second instead of 30, so everything moves a lot smoother. The game itself still runs at the same speed as always, so nothing gets faster or easier. You need a screen that can do 120 to see any difference between 60 and 120.
- Things that change how the game plays, like a shared storage, New Game+ and a randomizer. They're all off until you turn them on. More about those below too.
- Mods.
- The black bars are filled with borders that fit the game.

</details>

## Changing how the game plays

These are under "Gameplay" in Options. Everything is off from the start, so if you just want the game as it was you don't have to do anything. Online it's the host's choice that counts for everybody.

<details>
<summary><b>Show what you can change</b></summary>

- **Artifact copies.** If someone takes the artifact you wanted after a boss, it's still there for you. So no more fighting over them.
- **Shared storage.** A chest for the whole caravan where you can put items and gil for each other. Press L and R together on your GBA, in Tipa or on the world map. In Unbound it only works in Tipa.
- **Mog helps.** If you're less than four in Original, Mog carries the chalice like he does in single player, so nobody has to be the one who's stuck with it. L and R together calls him.
- **Enemies by players.** Enemies get tougher the more you are, and only the players who are actually on that map count. So in Unbound it changes when somebody comes or leaves.
- **New Game+.** When you've finished the game, press A at The End. Then you start over in the first year with everything you have, and the enemies are stronger each time. Dungeons also keep getting harder after the third time.
- **Randomizer.** Other things in the chests, and if you want to other artifacts after bosses and other elements in the miasma streams. You can always get through the streams, it never locks you out. Magicite stays where it is since you need it for some doors.
- **Seed.** The code that decides what the randomizer does. Same seed, same game, so you can send it to a friend and get exactly the same thing.

</details>

## Mods

Every mod is a folder in `mods`, next to the game, and you turn them on under Mods in Options. A mod can replace textures and files from the game, change how strong things are, and make things happen when something else does, like giving everyone gil when a boss dies. How to make one is in `mods/READ ME.txt`, you don't need to be able to program.

Ten of them come with the game, and they are all off until you turn them on.

<img src="pictures/endgame.jpg" alt="Endgame Dungeons" width="100%">

**Endgame Dungeons**: for when you've beaten the final boss. So the remaster has thirteen hard dungeons, and this is my version of them with only what's on your own disc. It's the same maps and bosses in other colors, the land too, with more enemies that take more and hit harder. Each one has its own thing to prepare for, like hits that stop you or enemies that don't care about fire. The bosses give new weapons, armor and materials. When you've beaten all thirteen you can go into The Tower, where you play all of them again in a row without a stop, with other monsters in them. Hold L and R together in your village or on the world map to turn them on. New Game+ is in the same list, so you can start over before the dungeons, before the tower or after it, and what you've opened stays open.

| Falling Leaves Path | Rainy Ruins |
|:---:|:---:|
| <img src="pictures/leaves.jpg" alt="Falling Leaves Path" width="100%"> | <img src="pictures/rain.jpg" alt="Rainy Ruins" width="100%"> |
| **Frozen Sluice** | **Moonlit Desert** |
| <img src="pictures/frozen.jpg" alt="Frozen Sluice" width="100%"> | <img src="pictures/desert.jpg" alt="Moonlit Desert" width="100%"> |

<details>
<summary><b>The other nine</b></summary>

- **Hard Mode**: monsters take more to beat and hit a lot harder.
- **Boss Jackpot**: beating a boss gives everybody 1000 gil and a design.
- **Giant Monsters**: or tiny ones, if you change the number in it.
- **Big Heads**: for everybody, monsters too.
- **Monster Rush**: twice as many monsters. The game can only have 64 on a map though, so on maps that are already full the rest come later, when you've beaten others.
- **Night Mode**: dungeons are dark, and everybody carries their own light.
- **Color Clans**: every tribe wears its own color.
- **Clean GBA**: the GBA screens without the jagged edges.
- **Skins**: look like the people you meet on the way. There are 18 of them, like Sol Racht, the Black Knight, Fiona, Amidatty and Bal Dat, and you can only wear those from your own tribe. You unlock them by meeting them, so for caravans you have to run into them on the road. If you've already played for a while it looks in your diary to see which caravans you've met. Hold L and R together in your village or on the world map to pick one, and you wear it from the next map on. It only changes how you look, not your stats or weapons. The small face next to your hearts and the character screens still show your own look.

</details>

They are just text files, so open one, change a number and see what happens.

Online everybody needs the same mods. If you don't have them it tells you, instead of just breaking. The ones that only change how it looks don't count, so Night Mode, Color Clans and Clean GBA you can turn on just for yourself.

## Controls and options

<details>
<summary><b>Controls</b></summary>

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
- **F11** is full screen.

</details>

<details>
<summary><b>Options</b></summary>

There is an "Options" button on the first page of the start screen. That's where you find the volumes, the spell keys, 60 and 120 pictures a second, HD textures and so on. It remembers what you picked.

**Spell keys** has three choices. "Choose" jumps to that place in your command list, so then you use it with A like you always do. "Choose and use" does it right away as well. And if you don't want it at all you just turn it off.

**Bigger textures** takes the textures from your own disc and makes them 4 times bigger. You press it once, it takes a few minutes and about 2 GB, and then HD textures gets turned on for you. If you close the game in the middle of it, it continues where it was next time you press it. The biggest ones only get 2 times bigger, and the letters are made the first time they show up in the game. So it's sharper and cleaner, however it can't invent details that were never there. They end up in `textures/bigger`, and if you delete that folder everything is back to how it was.

**HD textures** shows those, or a texture pack if you have one. Whatever you put in `textures` yourself always wins over the ones the game made, so you can replace them one at a time. I don't have a pack to give you, however packs that use the usual names (they start with `tex1_`) should work, both PNG and DDS. Make a folder called `textures` next to the game, put the pack in there and turn it on. If you want to make your own pack, turn on "Save the originals" under Mods and play for a bit. Every texture you come across ends up in `textures/originals` with the right name. Then you just replace the ones you want and put them in `textures`.

If you want the bigger textures but don't like how smooth the text gets, pick "On, text as it was". Then the world and the characters are upscaled and the letters look exactly like they do on the disc. However text that is really a picture, like "New Game" on the title screen, still gets upscaled.

</details>

## What doesn't work yet

I'd rather just tell you than have you find out yourself.

- Every dungeon and boss has been played by a test player that I built for it, and they all work. However that one cheats a bit, so obviously it's not the same as real people playing the whole game from start to end, and nobody has done that yet.
- Online has been tested a lot with several copies on one PC, but not between two PCs over the internet yet.
- The Endgame Dungeons have only been played by the test player, so how hard they are is my best guess. The remaster's own models, maps and gear looks aren't on your disc, so the new gear looks like gear from the original.
- New Game+ and the randomizer have only been played by the test player and not all the way through, so there might be something odd in there.
- 60 pictures a second needs a bit more from your PC, and 120 a bit more than that. If your PC can't keep up with 120 somewhere it goes down to 60 by itself until it can. If it still gets uneven, turn it off.
- Saves from a real GameCube or an emulator haven't been tried, so keep a backup if you do.

## Updates and saves

When there is a new version the game gets it by itself, and you get a button on the start screen that says "Update". Press it and the game restarts with the new version. Your saves and settings stay as they are.

Your saves are in the `saves` folder where you installed the game. If you uninstall it the saves are left there, so you don't lose anything.

If the game says online needs Microsoft's Visual C++ runtime, get it [straight from Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe). The installer asks about it if you don't have it, and most people already do.

If something breaks there is a `log.txt` next to the game. Send that along when you tell us what happened.

## Credits

This is built on the [Final Fantasy Crystal Chronicles decompilation](https://github.com/zcanann/FFCC-Decomp) by zcanann and everyone who worked on it, which is free for anyone to use. None of this would have been possible without them.

This is a fan project. It has nothing to do with Square Enix or Nintendo, and the game belongs to them. You need your own copy.
