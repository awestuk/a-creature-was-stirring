# A Creature Was Stirring

A small 3D Christmas game for the browser. A field mouse in a red scarf has found the right tree, and now he has to carry it home across the winter fields before the light goes.

It is drawn like an old book illustration: a hand-tinted plate by day, soaking into lantern-lit scraperboard at night. A journey takes about four minutes, through a wood, a lamplit town and open fields, and the weather gets worse nearly all the way.

## Play

Serve the folder and open it in a browser with WebGL 2:

```bash
python3 -m http.server 8000
```

Then go to <http://localhost:8000>. It needs an internet connection, because three.js and the typeface load from the web.

| | Keyboard | Touch |
|---|---|---|
| Steer | Left and right arrows, or A and D | Drag |
| Jump | Space, up arrow or W (hold to jump higher) | Tap or swipe up |
| Pause | P or Esc | Pause button |
| Sound | M | Sound button |

In a clearing he stops and can walk in any direction: arrows, WASD or drag to walk, Space or a tap to take hold of something, or to jump when there is nothing in reach. If the hawk comes, jump close to it to frighten it off. Out in the dark, follow what your lantern shows you.

By day a stumble only slows him down. Once night falls, his lantern lasts five. If a hawk or an owl comes, get under cover, or jump and jump again in the air to startle it when there is none. Where the path divides, choose a way, or the wind will choose for you.

## How it is made

Everything is in [`index.html`](index.html): the models, drawing style, animation and sound are all generated in code, with no image or audio files and no build step. [`DESIGN.md`](DESIGN.md) records how the game is meant to work and which numbers to change.

## License

[MIT](LICENSE). The game loads [three.js](https://threejs.org) (MIT) and the Old Standard TT typeface (SIL Open Font License). The closing tune is the opening line of Gustav Holst's 1906 setting of "In the Bleak Midwinter". The carol in the town square is the traditional "God Rest Ye Merry, Gentlemen".
