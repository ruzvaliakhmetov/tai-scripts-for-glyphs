# Tai Yo and Tai Le for Glyphs

Glyph sets and Unicode mappings for Glyphs 3. Install either script or both.

| Script | Characters | Sidebar groups |
| --- | ---: | --- |
| [Tai Yo](https://www.unicode.org/charts/nameslist/n_1E6C0.html) | 55 | Consonants, Vowels, Finals, Symbols |
| [Tai Le](https://www.unicode.org/charts/nameslist/n_1950.html) | 35 | Consonants, Vowels, Tone letters |

![Tai Yo in Glyphs](images/screenshot.png)

## Installation

1. In Finder, open `~/Library/Application Support/Glyphs 3/`. Create an `Info` folder next to `Scripts` and an `Icons` folder inside `Info` if needed.
2. Copy the files for each script you want to install. Keep their filenames unchanged.
3. Quit and reopen Glyphs.

| Script | Copy to `Info` | Copy to `Info/Icons` |
| --- | --- | --- |
| Tai Yo | `Groups-TaiYo.plist` and `GlyphData-TaiYo.xml` | `taiYoTemplate.pdf` |
| Tai Le | `Groups-TaiLe.plist` and `GlyphData-TaiLe.xml` | `taiLeTemplate.pdf` |

To use custom glyph names in a single project in Glyphs 3.2 or later, put the relevant XML file next to the `.glyphs` source instead of in `Info`. The sidebar entries and icons remain global.

## Glyph names

Glyph names are based on Unicode character names and follow the naming conventions of [GlyphsInfo](https://github.com/schriftgestalt/GlyphsInfo).

- **Tai Le** — `ka-taile`, `nga-taile`, `tone2-taile`
- **Tai Yo** — `koLow-taiyo`, `koHigh-taiyo`, `ueSign-taiyo`
