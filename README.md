# Final Fantasy Crystal Chronicles: Unbound

So this is Final Fantasy Crystal Chronicles from the GameCube, running on PC as its own program. It's not an emulator with the game inside it. The game's own code has been rebuilt for Windows, and then we added the things this game always needed. Mainly online play, and not having to own four GBAs and four cables to play it with your friends.

You need your own disc image of the game. We don't supply the game or any of its files, and nothing from the disc is in the download.

## What you need

- 64-bit Windows and a graphics card that can do Direct3D 11, which is basically anything from the last ten years.
- Your own disc image of the US version, first pressing. The European and Japanese ones don't work, and neither does the later US pressing.
- The image can be .iso, .gcm, .ciso or .rvz. If it's an .rvz it has to be saved without compression. If yours is compressed the game tells you, and you just convert it to .iso.
- A controller is nice but you don't need one. I play with an 8BitDo Ultimate 2 and the controls work completely fine.

## How to start

1. Download `FFCC-Unbound-Setup.exe` from [Releases](https://github.com/Quebaro/FFCC-Unbound/releases/latest) and run it. It doesn't need admin rights. Windows might warn you since it doesn't know the program yet. Then you press "More info" and "Run anyway".
2. Open the game from the Start menu or the desktop. There is no separate launcher, it's all built right into the game.
3. Choose your disc image.
4. Pick your mode, how many players, resolution, widescreen or not, GBAs on or not and so on.
5. Press Start. It remembers what you picked for next time.

The start screen uses the actual GBA menu textures from the game, and it reads those from your disc too. So before you've chosen a disc it looks a bit plainer.

## The modes

**Original** is the game as it is. You can play it alone, with up to four people at the same PC, or online.

**Chaliceless** is online without the chalice, so you don't have to worry about staying together inside the circle. Everybody sees their own character on their own screen. When you need to get through a miasma wall, the host has the ring.

**Unbound** is the big one. It's also without the chalice, but here everyone can be on different maps at the same time if they want to. You can go do your own thing and then come to where the others are, even if they are midway through something. If they're in a boss fight you come in at the start of the map, it doesn't teleport you into the fight. Each player gets their own ring for the miasma walls. And if a boss is beaten while you're somewhere else you still get your mail. You open it on your GBA whenever you want to and take the reward.

Only play Unbound with people you trust though. For this to work the PCs have to copy the running game from each other.

## The GBAs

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

## Everything else we added

- Widescreen that really shows more of the game at the sides instead of stretching it. Enemies spawn properly for it too, so they don't pop in like you're playing in 4:3.
- Resolution up to 8K. It doesn't change the size of the window, it just draws the game a lot sharper. The textures are still the original ones though.
- You can skip the opening with Start. It's super long and one of the major things people complain about with this game.
- Panels at the sides that track your progress. Myrrh, which trees are ready, what element the chalice has, how long you've played and so on. No character stats, since you've got those on the GBA.
- The black bars are filled with borders that fit the game.

## Controls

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
- **Tab** changes the size of the GBAs. In single player it turns the side panels on and off.
- **F5** switches between widescreen and 4:3, just not online.
- **F11** is full screen.

## What doesn't work yet

I'd rather just tell you than have you find out yourself.

- The video files on the disc don't play yet. The normal story scenes do.
- Not every dungeon has been played from start to end yet.
- Online has been tested a lot with several copies on one PC, but not between two PCs over the internet yet.
- If the players' games ever stop matching online it says so in the window title, but it can't fix itself yet. You have to start again from the last save.
- You might see a black box at the top left in the myrrh scene, and some streaks at the right edge when a boss dies in widescreen.
- Saves from a real GameCube or an emulator haven't been tried, so keep a backup if you do.

## Updates and saves

When there is a new version the game gets it by itself, and you get a button on the start screen that says "Update". Press it and the game restarts with the new version. Your saves and settings stay as they are.

Your saves are in the `saves` folder where you installed the game. If you uninstall it the saves are left there, so you don't lose anything.

If the game says online needs Microsoft's Visual C++ runtime, get it [straight from Microsoft](https://aka.ms/vs/17/release/vc_redist.x64.exe). The installer asks about it if you don't have it, and most people already do.

If something breaks there is a `log.txt` next to the game. Send that along when you tell us what happened.

## Credits

This is built on the [Final Fantasy Crystal Chronicles decompilation](https://github.com/zcanann/FFCC-Decomp) by zcanann and everyone who worked on it, which is free for anyone to use. None of this would have been possible without them.

This is a fan project. It has nothing to do with Square Enix or Nintendo, and the game belongs to them. You need your own copy.
