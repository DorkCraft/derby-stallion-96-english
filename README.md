# Derby Stallion 96: English translation

An English patch for *Derby Stallion 96* (Super Famicom, 1996), the horse breeding and racing sim by Hiroyuki Sonobe and ASCII. You breed foals, train them, enter them in races, and try not to go broke.

**Version 0.15 beta, December 30, 2026.** A fan translation by DorkCraft Games.

![Title screen](screenshots/01-title.png) ![Farm](screenshots/04-farm.png) ![Stallion page](screenshots/05-stallion.png)

![Paddock](screenshots/02-paddock.png) ![Podium](screenshots/07-podium.png) ![Winner's photo](screenshots/08-winner.png)

## This translation was made with AI

An AI, Anthropic's Claude, did both the translation and the ROM hacking. DorkCraft Games dumped the cartridge, made the decisions, and is play-testing it.

No fluent Japanese speaker has checked the text yet. If you read Japanese, your corrections are very welcome.

## What's translated

- Menus, messages, dialogue and race commentary
- About 3,600 horse names, 237 jockeys and 604 race names
- Race cards, odds, betting, results, the calendar and the gallery
- Breeders' Cup, Turbo File and Satellaview screens, and the ending
- Naming farms (6 letters) and horses (12 letters), with an English keyboard
- Horse registration codes, which now use A-Z, a-z, 0-9, ! and ?

The decorative crowd banners at the paddock are still in Japanese on purpose.

## How to apply the patch

You need your own copy of the Japanese game. **No ROM is included, so please don't ask for one.**

1. Get a patcher that supports BPS, such as [Floating IPS](https://github.com/Alcaro/Flips).
2. Choose the `.bps` file from this release, then your Japanese ROM.
3. Open the new file in your emulator.

The patch only works on this exact file, with no header:

| | Japanese original | After patching |
| --- | --- | --- |
| Size | 3,145,728 bytes | 3,145,728 bytes |
| CRC32 | `19BDCB19` | `1782B01E` |
| SHA-1 | `24af9a5a78635ec493bbbc2540ab98bd161c5798` | `4f9c183d96d68b4ece34244bfaa57e9378473d39` |

**To update,** apply the new patch to the original Japanese ROM, not to an already patched one. In-game saves should carry over. Emulator save states from an older version may not work properly.

## Known issues

- It has been tested in Snes9x only, not on a real console or a flash cart.
- Nobody has played a full career yet, so later seasons are the least tested.
- Most Turbo File and Satellaview messages have not been seen on screen.
- Some horse and jockey spellings are uncertain.
- Registration codes from the Japanese version can't be typed in, because the characters are different.
- If you start from a Japanese save, horses and records already stored in it stay in Japanese.

## Secret farm names

The Japanese secret names can't be typed on the English keyboard, so each has a replacement.

| Type this | Original | Effect |
| --- | --- | --- |
| Mohmed | モハめど | Start with about 10 billion yen |
| Broke | ハコテン | Start with a 500 million yen loan |
| Quiet | おとなし | No music or sound effects |

## Reporting a problem

Please open an issue with:

- the version number
- your emulator
- a screenshot
- what you did just before it happened

For a translation mistake, tell us where the text appears and what it should say.

## Legal

This is an unofficial fan project with no connection to the game's makers or publishers. *Derby Stallion* belongs to its owners. The patch is free and must not be sold, on its own or on a cartridge.
