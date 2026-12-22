# A Creature Was Stirring

**[Play it here](https://awestuk.github.io/a-creature-was-stirring/)**

![A field mouse in a red scarf carries a little fir tree on his back through a snowy wood, past red toadstools, with a lantern glowing at his side.](preview.jpg)

A small 3D Christmas game for the browser. A field mouse in a red scarf has found the right tree, and now he has to carry it home across the winter fields before the light goes.

It is drawn like an old book illustration: a hand-tinted plate by day, soaking into lantern-lit scraperboard at night. A journey takes about four minutes, through a deep wood and out across open fields, and the weather gets worse nearly all the way.

## Play

Play it at <https://awestuk.github.io/a-creature-was-stirring/>. To run it yourself, serve the folder and open it in a browser with WebGL 2:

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

In a clearing he stops and can walk in any direction: arrows, WASD or drag to walk, Space or a tap to take hold of something, or to jump when there is nothing in reach. If the hawk comes, jump close to it to frighten it off. If it flies away with your tree, you start again. Out in the dark, follow what your lantern shows you.

In the wood a stumble only slows him down. After the first clearing his lantern lasts five (for a while, a friend will relight one now and then), and if it goes out you go back to the last place you reached: the robin, the square, the edge of the town or the reindeer. If a hawk or an owl comes, get under cover, or jump and jump again in the air to startle it when there is none. Cross the brooks on the stones. Where the path divides, choose a way, or the wind will choose for you.

## How it is made

The game is in [`index.html`](index.html): the models, drawing style and animation are all generated in code, with no image files in the game itself and no build step. The music and most of the sound effects are in [`audio`](audio), and were made with ElevenLabs. If a sound does not load, a simpler one made in code plays instead. `preview.jpg` is only the picture shown when the page is shared. [`DESIGN.md`](DESIGN.md) records how the game is meant to work and which numbers to change.

## Counting

The live page counts how many journeys are begun and how many reach home, using [GoatCounter](https://www.goatcounter.com). It sets no cookies. Copies hosted anywhere else send nothing.

## License

[MIT](LICENSE) for the code. The files in `audio` were generated with [ElevenLabs](https://elevenlabs.io) for this game and are not covered by the MIT license; their use is subject to ElevenLabs' terms. The game loads [three.js](https://threejs.org) (MIT) and the Old Standard TT typeface (SIL Open Font License). The closing tune is the opening of Gustav Holst's 1906 setting of "In the Bleak Midwinter". The carol in the town square is the traditional "God Rest Ye Merry, Gentlemen".
