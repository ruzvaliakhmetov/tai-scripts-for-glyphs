# Tai Yo for Glyphs

Tai Yo glyph set and Unicode mappings for Glyphs 3.

The **Tai Yo** entry groups 55 characters into **Consonants**, **Vowels**, **Finals**, and **Symbols**.

![Tai Yo in the Glyphs sidebar](images/screenshot.png)

## Installation

1. In Finder, open `~/Library/Application Support/Glyphs 3/` and create an `Info` folder if needed. You can also get there from **Script → Open Scripts Folder** in Glyphs. The `Info` folder goes next to `Scripts`.
2. Copy `Groups-TaiYo.plist` into `Info` and `taiYoTemplate.pdf` into `Info/Icons`. Create the `Icons` folder if needed.
3. For use across all projects, copy `GlyphData-TaiYo.xml` into `Info` as `GlyphData.xml`. If you already have a `GlyphData.xml` there, add the Tai Yo `<glyph>` entries inside its existing `<glyphData>` element. For use in one project, keep `GlyphData-TaiYo.xml` next to the `.glyphs` source instead.
4. Quit and reopen Glyphs.

## Glyph names

The `laitay.*` glyph names come from `NotoSerifTaiYo-Regular.ttf`, the font listed in the [LaiTaiKeyboard](https://lichsuvanhoathai.com/laitaikeyboard-bo-go-chu-thai-do-he-lai-tay-unicode-cho-may-tinh-khong-can-cai-dat/) installation instructions.
