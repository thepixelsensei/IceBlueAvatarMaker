# Ice Blue Avatar Maker

A tiny 32x32 pixel avatar maker with a retro Game Boy look, built from hand-drawn layers in just four shades of ice blue.

![Ice Blue Avatar Maker screenshot](screenshot.png)

**[Try it live](https://thepixelsensei.github.io/IceBlueAvatarMaker/)**

## Features

- 32x32 pixel portrait, shown large and at actual size
- 7 parts to mix and match: skin, hair, eyes, mouth, extra, outfit and backdrop
- 4 hand-drawn options for each part (5 for extras), over 20,000 possible avatars
- RANDOM button for a surprise avatar, including the odd and strange ones
- START screen that shows your finished avatar
- Keyboard controls: up and down pick a part, left and right change the option
- Custom pixel font, embedded in the page
- Works fully offline, with no outside requests
- Responsive layout that stacks on small screens

## The parts

| Part     | Options                              |
| -------- | ------------------------------------ |
| Skin     | Frost, Mist, Slate, Ink              |
| Hair     | Short, Spiky, Long, Bun              |
| Eyes     | Dot, Happy, Shades, Sleepy           |
| Mouth    | Smile, Open, Smirk, Flat             |
| Extra    | Blush, Freckles, Bandage, Headset, None |
| Outfit   | Tee, Hoodie, Armor, Stripes          |
| Backdrop | Snow, Sunray, Peaks, Dungeon         |

Every part is drawn separately and stacked, so any combination is possible. Some mixes line up perfectly and some come out strange. That's part of the fun.

## Palette

| Shade    | Hex       |
| -------- | --------- |
| Lightest | `#c4f0ff` |
| Light    | `#7eb6d9` |
| Dark     | `#325c80` |
| Darkest  | `#0f233c` |

## Run it

It's a single self-contained file. Download `index.html` and open it in any browser. No build step or dependencies are needed.

## Add new art

Each part is a 32x32 PNG with a transparent background, drawn in its final position on the canvas so the layers line up.

1. Use only the four palette colors above, with fully opaque or fully transparent pixels (no anti-aliasing).
2. Draw the layers back to front: backdrop, outfit, head (with ears, neck and neckline), eyes, mouth, extra, hair.
3. Convert each PNG to a grid of 32 rows of 32 characters, where `.` is transparent and `0` to `3` are the palette shades from lightest to darkest.
4. Add the grid as a new entry in that part's `options` list in the `PARTS` array, inside the script at the bottom of `index.html`:

```js
{ name: 'NEWNAME', rows: [ '................................', /* 31 more rows */ ] }
```

The menu and the RANDOM button pick up new options automatically. A part can use `rows: null` for an empty layer, which is how NONE works.

## Credits

- **Art:** all the pixel art layers are drawn by Pixelsensei ([The Pixel Sensei](https://github.com/thepixelsensei)).
- **Font:** PixelSensei, a custom pixel font by The Pixel Sensei. It is drawn on a 16-pixel grid and embedded in the page as base64 WOFF2.
- **Code:** made with Claude.

## License

MIT. Use it, remix it, make it yours.
