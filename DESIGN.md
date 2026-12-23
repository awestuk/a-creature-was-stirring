# Design notes

A field mouse carries a small fir home across winter fields. Earnest, natural and warm; not silly or cloying. About four minutes, always running forward, seen from behind.

## Look
- A hand-tinted plate by day, soaking into scraperboard at night. The scarf stays red throughout.
- The opening shot lasts 14 seconds and can be skipped: him from the front, round to the storm, up over the wood to his oak on the horizon, then down into the run without a cut.
- The wood closes every view at the start (`deepWood`). It draws apart as he leaves it, and only then do the village and the oak with its lit door stand on the horizon.

## The journey
- Six stretches (`LEGS`): leaving the wood, the open field, dusk, the town, night, the last field. It never gets easier: every stretch is about as busy as the end of the wood or busier, and each field is faster than the last. `fillIn` closes any long empty gap outside the town.
- `fury(d)` is the one curve behind the weather. It rises from a breeze through driving rain and sleet to a blizzard, peaks on the last field, and drops only among the houses and in the lee of the oak. Wind, sound, visibility, lantern flicker and gust strength all follow it.
- He speeds up over 30 seconds of clean running, by up to 36% (`QUICKEST`, `STRIDE`; the earlier stretches start quicker and gain less, set by `q` in `LEGS`). A stumble resets it.

## Things in the way
- The wood brings its own in a few at a time (`WOOD`): twigs and stones first, then toadstools and pine cones, then roots and a hedgehog, and last the tree stumps. A cone falls from the trees ahead with its shadow already on the snow, and the hedgehog trundles slowly across. Stumps have to be passed; the rest can be jumped.
- Falling things carry on nearly all the way, except in the open country. After the town it is icicles (`ICICLES`), from the strings of lights and from frozen boughs at night. An icicle shivers, lets go and sticks in the ground where it lands.
- The open country between the clearing and the town has its own things (`wild` keeps their ground clear of everything else): a brook to cross on stepping stones, and later a half-frozen one with a stone gone (`BROOKS`, one soaking each at most); three sheep ambling across, always with room behind them (`EWES`); and moles that heave up the path ahead.
- Foxes are neighbours, not a threat (`FOXES`, `prowl`). They trot past with their own trees roped on and lanterns lit, look round at him, and turn off across the fields: a fox and a cub in the open field, one crossing far ahead at dusk, and a family of three at night. They never touch the path he is on.
- The hedgehog has snow on his back once it starts to settle. When it is properly down he is asleep, and a white stoat with a dark tail tip runs there instead.
- The wood's frost stays on the ground until the real snow comes.

## Stumbles
- Until he has freed the robin a stumble only slows him, and the lantern's flames are not shown.
- From then on each stumble dims the lantern (`dark_`). Five put it out (`STUMBLES`). It is filled again when he leaves the town and when he leaves the reindeer.
- Between her rescue and the town the robin flies down now and then with a light and rekindles one lost flame, sooner when he is nearly out (`tend`, `relit`). She never does it after the town.
- A lost flame shows: it flares, goes out in smoke, the lantern gutters and the edges of the picture close in for a moment (`hud`, `#dim`). On the last one the edges stay dark, the flame pulses, and the words say so.
- If it goes out he starts again from the robin, with a full lantern (`relight`).
- The reindeer is the last safe place. He leaves her with a full lantern, and after that no flame ever comes back. If it goes out he starts again from just past her, not from the wood.
- Brambles count as stumbles. Blown leaves only bat at him.

## Forks
- Three (`FORKS`), in the open field, at dusk and at night. The right way is drawn at random each journey and is not marked, but the robin he freed perches on that side.
- With no steering he is blown down the wrong way, which has about double the obstacles and more frequent gusts.
- Hazel tunnel or open furrows; frozen brook or sheep behind a wall; fir spinney or shepherd's hut.

## Hunters
- A hawk three times by day and an owl twice after dark (`HUNTS`).
- The shadow finds him, follows him, then commits. Being caught is one stumble.
- Each shelter is closed at the sides and dark inside, with one pale round mouth facing him and a trodden track leading in (`dock`, `log`, `trod`).
- Three kinds, dealt afresh each journey (`setHunts`): a tunnel of dock leaves, a hollow log, or open ground with nowhere to hide. By day there is one of each in any order, and at night two different ones.
- He can jump again in mid-air anywhere (`again`). On open ground that startles it away. Sidestepping once it commits works everywhere, and on open ground it commits sooner to leave time.

## Home
- A furnished room seen through the open door, with three mice waiting. He goes in, the tree comes off his back and is lit, and the carol plays. The candles and the hearth warm the room (`uCosy`), the little ones chase each other about in front of him, and his lantern goes out. After a good look the view draws back into the snow and the door swings shut (`home.door`), with "Merry Christmas" lettered on it. There is no score.
- Then the storm clears to stars and everyone he helped comes quietly to the door (`guests`): the vole choir with a parcel, the little vole with her candle, the reindeer and her calf, and last the robin, who settles on the antlers. Something small crosses the moon, once.

## Words
- Captions and cards speak to the player as "you". The robin and the vole are "she".

## Clearings
- The run is always forwards. At a clearing he has to stop: the camera swings round to the side and he can walk freely in any direction. Clearings cannot be skipped.
- He cannot lose the journey in one, except to the robin's hawk, but the storm keeps building while he works (`late`).

### The robin (`GLADE`, in the wood)
- He runs for a little over half a minute before he meets her, so the steering and jumping are familiar first (`START`).
- She is caught in brambles across the path. He stands the tree in the snow, takes hold of each of five loose ends and pulls it away, then fetches the tree.
- A hawk circles while he works (`raid`). Its shadow slides towards him or towards the standing tree. A jump close by frightens it off, so he has to break away to guard the tree. It comes three times, then gives up.
- If it catches him he is knocked back and loses his hold. If it lifts the tree there are about three and a half seconds to jump and pull it back. After that it flies off with it, and the journey starts again from the wood.
- She shows him the right way at the forks afterwards.

### The lost vole (`SQUARE`, in the town)
- A little vole by the big tree, whose candle has blown out. He shares his lantern flame and walks her back to the carol singers, and the carol grows fuller.
- The wind gets up about twice on the way, from a new direction each time (`gale`). She stops, and he has to stand between her and it or her candle goes out and he must light it again. The warning grows a little longer each time it does.
- While the choir sings, somebody makes off with the tree (`thief`). A trail of needles leads from where it stood to one of four hiding places (`HIDES`), and its tip shivers behind them.
- He bolts once when found, and can be headed off. The second time he is out of breath, so the hunt always ends.
- First the words are only "Fetch the tree." The view moves to where it stood, and only then does he learn it is gone.
- The thief dashes through two or three places before he hides, zigzagging and changing his mind (`bolt`, `scurry`). The view follows him, so he is never out of the picture.
- He is a rat who only wanted a tree for his own house. He is given a branch, and the tree goes home.
- One steady view over the whole square, which never swings round. It comes down close only when the two of them meet.

### The lost reindeer (`FOLD`, in the night field)
- A calf is stuck in one of four snowdrifts, a different one each journey (`SPOTS`). Her mother calls from a stone wall, with bells on her collar.
- The calf's hoofprints lead away from her mother. They come up one after another, always a few strides ahead of him, and then stay.
- Her sledge lies broken near the fold. Once dug out she is wound up in its string of dead lights. He runs round her to unwind it (`f.wind`); one way loosens it and the other tightens it, different each journey.
- She trails the string home. They have a moment together first. Then the bulbs light one by one, and only then do they fly to his tree, which stays dark until they land (`string`). It stays lit across the last field and in the room at home.
- He digs her out, then leads her back. She keeps to his light: when the flame dips she needs him close, and if he runs ahead she stops until he comes back for her.
- Her mother has antlers because female reindeer keep theirs through winter. Her nose is red and glows a little, so she can be found in the dark.
- The storm eases a little in the hollow, and the owls wait until he is well past it.

## The town
- At the end of dusk the path bends into a town lit for Christmas (`TOWN`): a street, a square with a great tree, and a clocktower with the road running under its arch.
- The church tolls every so often on the way: three slow strokes far off, a single softer one near the town, and none in the streets (`toll`). Wind and choir dip a little under each stroke.
- Effects and music are files in `audio` (`BANK`, `LOOPS`), several takes of most, never played quite the same twice (`snd.play`). Each still has its version made in code, which plays if the file has not loaded (`snd.fx`).
- The music is orchestral, festive and driving, a little fuller and brighter for each friend helped. It gives way to the choir in the town, drops when something hunts him, and stops for the carol at home (`mix`).
- The closing carol is a new tune for a small wordless choir over strings and harp (`gathering`). It starts as he reaches the house, is muffled once the door is shut, and comes clear again as his friends gather outside.
- On the last field the same tune comes back faster, lower and more dangerous (`snd.storm`, `music-night.mp3`, made from the journey piece), swells towards the oak and falls away at the door. The church bell tolls behind him all the way across, one slow stroke at a time, and the wind and music dip under each.
- The clock strikes twice, softly, as he enters the square. It stays dusk until he leaves the last houses, and night falls there.
- The houses shelter him, so the storm drops there and returns beyond the last lamp.
- Its own obstacles, seen from mouse height: walkers' boots, dropped parcels, rolling barrels, sledges with somebody pulling them, a cat, and ice that he slides on without stumbling.

## Snow underfoot
- Snow is slippery: he slides on after every turn, further as it deepens (`slip`). Ice hardly answers at all, and spins him. There are icy patches from dusk onwards, and the frozen brook is ice all the way.
- He leaves a trail of pawprints, except in the town, where the fallen needles are the trail to follow. The vole's own prints go once she is found.

## Kindness returned
- On the last field two voles wait with lanterns. They light his way, but give back no flames.

## Counting journeys
- Two anonymous counts, `set-off` and `reached-home` (`tally`), sent to GoatCounter from the live page only. No cookies and no player details in what the game sends. Going back to a checkpoint is not a new journey.
- `COUNT` holds the GoatCounter site code. Empty it to switch counting off.

## His charm
- A softer face, a busy nose, ears that flop, a shake after a stumble, and now and then a glance back to check the tree (`charm`, `habits`). All of it is in one block, so it can be taken out whole.

## Testing
- `TEST` adds a "Skip to after the town" button to the title and rest cards. It is off, and stays off in the public game.

## Night, latest round
- The darker version of the tune (`music-night.mp3`, two takes joined on the beat) starts as soon as you leave the town, hushes for the reindeer and is fullest on the last field.
- The string of lights is painted glass in four colours (`GLASS`), so it is never mistaken for the lantern flames that count your lives. `uTree` carries its glow: at night a surface's own colour is unused, so the shader keeps coloured light there instead.
- Set `visible` to a real `false`. three.js still draws a thing whose `visible` is `0`.
- The calf stands on the far side of her mother (`FOLD`); nearer the presents she closes the way back to the tree.
- Fireflies (`flies`) are only for show: pale green, off the path, thinning as the blizzard closes in.
- The stoat has one smooth `skin` bent along a spine each frame, with the head held level.
