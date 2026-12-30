# Shadowrun (Sega CD / Mega-CD) in English

**The Japan-only Mega-CD Shadowrun, playable in English.** v1.4 by RetchERezzed.

This is the Shadowrun most of us never got to play. It came out on the Mega-CD and never left Japan. This patch translates it into English, for Japanese, US and European consoles.

**[Download the latest version](https://github.com/RetchERez/Shadowrun-MegaCD-SegaCD-English/releases/latest)**

## Features

- **English dialogue:** a machine-assisted translation, reviewed across all 5,993 dialogue pages
- **Two text styles:** MixedCase with normal capital letters, or AllCaps
- **Every region:** separate patches for the Japanese, US and European BIOS
- **Same game underneath:** text timing, box sizes and scene order are unchanged

## Which patch is yours?

| Your BIOS | Normal letters | All capitals |
| --- | --- | --- |
| US Sega CD | `MixedCase_US` | `AllCaps_US` |
| European Mega-CD | `MixedCase_EU` | `AllCaps_EU` |
| Japanese Mega-CD | `MixedCase_JP` | `AllCaps_JP` |

Take MixedCase if you are not sure. The region must match your BIOS, or the CD player opens instead of the game.

## Installation

1. Get your own clean copy of the Japanese disc as three tracks and a CUE file
2. Apply one BPS patch to `Shadowrun (Japan) (Track 1).bin` with [Flips](https://github.com/Alcaro/Flips/releases)
3. Save the result under the same name in a new folder
4. Put the original Track 2, Track 3 and CUE beside it
5. Open the CUE in an emulator that supports the Sega CD

Always patch the original Track 1, never a file that is already patched. The clean Track 1 has this SHA-256: `13a8a2c028fd7ef41eddade9a16848b03e7dce2580e80a539ad349e7bc7e7e34`

## If something goes wrong

| Problem | Fix |
| --- | --- |
| The CD player opens instead of the game | Use the patch that matches your BIOS region |
| The CUE does not load | The file names must be exactly the ones in the CUE |
| The patch is refused | Your Track 1 is not the clean Japanese one, compare the SHA-256 |
| No music | Keep the original Track 2 and Track 3 beside the patched track |
| Odd text in a scene | Open an issue with the scene, the version, your BIOS and a screenshot |

## What was tested

- **All six patches:** start up and reach the English prologue with their matching BIOS, in PicoDrive
- **Played further:** the Japanese MixedCase version, through the opening scenes, the briefing, the Nat call and Shibuya
- **Not tested yet:** the whole story to the end, Kega Fusion, ares and real hardware

Checksums, CHD conversion, all test results and the full changelog are in the [full notes](FULL_NOTES.txt).

---

Unofficial, machine-assisted fan translation. Shadowrun and related trademarks belong to their respective owners. Ownership, reuse and warranty: [legal notice](LEGAL.md)

*AI-Directed by Retch
