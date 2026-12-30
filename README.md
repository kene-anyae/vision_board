# 2027 Vision Board

An interactive collage of five goals for 2027: tech and innovation, grit, funded travel, social life, and achievements.

**See it live:** https://kene-anyae.github.io/vision_board/

## What you can do

| Action | How |
|---|---|
| Flip a card to read the goal behind it | Click or tap it, or press Tab to reach it and then Enter |
| Arrange the board | Drag the cards. Your browser remembers where you left them |
| Put everything back | **Reset Layout** |
| See the cards in tidy rows | **Clean Grid** |
| Look at one theme | Use the buttons above the board |

On a phone, the cards stand in one column and you scroll through them.

## How it is made

One file, `index.html`, with plain HTML, CSS and JavaScript. There is nothing to install: download the file and open it in a browser. The photos are stored inside the file, so it is about 5 MB. Only the fonts come from the internet.

Some parts worth a look in the code:

- **The flip** is CSS only. Both sides of a card lie on top of each other, the back one turned by 180 degrees, and `backface-visibility: hidden` hides the side that faces away.
- **Dragging** uses pointer events, which cover mouse, pen and touch with the same code.
- **The layout** is saved in `localStorage`. It stays in your own browser and is never sent anywhere.

## Change a card

Each card is one entry in the `CARDS` list in `index.html`:

```js
{
  id: "tech",                      // also used by the filter buttons
  theme: "Tech & Innovation",      // the label on the photo
  title: "Ship What Matters",
  sub: "Late-night builds, clean systems, real prototypes.",
  quote: "...",                    // the back of the card
  detail: "...",
  yearTag: "BUILD · 2027",
  img: "data:image/jpeg;base64,...",  // or a path, such as "photos/tech.jpg"
  pos: { x: 32, y: 28, rot: -2.2 }    // the starting place on a wide screen, and the tilt
}
```
