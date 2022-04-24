> ⚠️ This page is a WIP, expect more detail soon

## Selecting a mod
1. Open settings
2. Click the arrow by the "Mod" option
3. Select the mod you want to use

## Mod folder
A mod folder is any folder inside of `sd:/_nds/WordleDS`. These can have any name, but using ASCII characters only is recommended so that it displays correctly with the default font.

## Words
- `mod.json` controls the word lists, emoji to write, win messages, keyboard layout, etc (anything left out of this file will use the default, anything invalid should throw an assert explaining what's wrong on load) ([examples](https://github.com/Epicpkmn11/WordleDS/tree/main/resources/mod%20examples))

## Music
- `music.msl`, same as before, if you had custom music you now need to move it here

## Graphics
- All [images](https://github.com/Epicpkmn11/WordleDS/tree/main/gfx) can be replaced using GRF files with the same names and conversion settings as they are in the repo
- If you do not have the ability to run grit, you can upload your images and GRIT files to [this web app](https://grit.ピケ.コム) for conversion

## Fonts
- [Fonts](https://github.com/Epicpkmn11/WordleDS/tree/main/data) are the same names as in the repo
- They can be edited with [an NFTR editor](https://pk11.us/nftr-editor/)

## Other info
- Stats are stored individually for each mod at `sd:/_nds/WordleDS/mod/stats.json`