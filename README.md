[README.md](https://github.com/user-attachments/files/35570613/README.md)
# Ice Blue Avatar Maker

A tiny 32x32 pixel avatar maker with a retro Game Boy look, drawn in just four shades of ice blue.

![Ice Blue Avatar Maker screenshot](screenshot.png)

**[Try it live](https://thepixelsensei.github.io/ice-blue-avatar-maker/)**

## Features

- 32x32 pixel portrait, shown large and at actual size
- 8 customizable parts: skin, hair, hair hue, eyes, mouth, outfit, extra and backdrop
- RANDOM button for a surprise avatar
- START screen that shows your finished avatar
- Keyboard controls: up and down pick an option, left and right change it
- Responsive layout that stacks on small screens
- Custom pixel font (PixelSensei), embedded in the page
## Palette

| Shade    | Hex       |
| -------- | --------- |
| Lightest | `#c4f0ff` |
| Light    | `#7eb6d9` |
| Dark     | `#325c80` |
| Darkest  | `#0f233c` |

## Run it

It's a single self-contained file. Download `index.html` and open it in any browser, no build step or dependencies needed.

The pixel font (Press Start 2P) loads from Google Fonts. Offline, it falls back to a standard monospace font.

## Customize it

All the drawing code lives in the script at the bottom of `index.html`:

- Add choices to the `OPTIONS` list.
- Each sprite part has its own function, such as `drawHair` or `drawFace`.
- Colors are indexed 0 to 3 in `PALETTE`, from lightest to darkest.
- 
## Credits

Font: PixelSensei, a custom pixel font by The Pixel Sensei. It is drawn on a 16-pixel grid and embedded in the page as base64 WOFF2.
Art and code: made with Claude.
## License

MIT. Use it, remix it, make it yours.
