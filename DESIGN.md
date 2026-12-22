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
- The open country between the clearing and the town has its own things (`wild` keeps their ground clear of everything else): a brook to cross on stepping stones, and later a half-frozen one with a stone gone (`BROOKS`, one soaking each at most); three sheep ambling across, always with room behind them (`EWES`); moles that heave up the path ahead; and a fox (`FOX`, `prowl`).
- The fox paces him in the long grass on one side, crouches, and springs as far as the middle of the path. Three springs, changing sides each time. The far side is always safe, and the words say which side he is on.
- The hedgehog has snow on his back once it starts to settle. When it is properly down he is asleep, and a white stoat with a dark tail tip runs there instead.
- The wood's frost stays on the ground until the real snow comes.

## Stumbles
- Until he leaves the town a stumble only slows him, and the lantern's flames are not shown.
- From nightfall each stumble dims the lantern. Five put it out (`STUMBLES`).
- Carrying on resumes at the same spot with a fresh lantern and the next few yards cleared.
- The reindeer is the last safe place. He leaves her with a full lantern, and after that no flame ever comes back. If it goes out he starts again from just past her, not from the wood.
- Brambles count as stumbles. Blown leaves only bat at him.

## Forks
- Three (`FORKS`), in the open field, at dusk and at night. The right way is drawn at random each journey and is not marked, but the robin he freed perches on that side.
- With no steering he is blown down the wrong way, which has about double the obstacles and more frequent gusts.
- Hazel tunnel or open furrows; frozen brook or sheep behind a wall; fir spinney or shepherd's hut.

## Hunters
- A hawk three times by day and an owl twice after dark (`HUNTS`).
- The shadow finds him, follows him, then commits. Being caught is one stumble.
- Three kinds, dealt afresh each journey (`setHunts`): a run of dock leaves, a hollow log, or open ground with nowhere to hide. By day there is one of each in any order, and at night two different ones.
- On open ground a second jump in mid-air startles it away. Sidestepping once it commits works everywhere, and on open ground it commits sooner to leave time.

## Home
- A furnished room seen through the open door, with three mice waiting. He goes in, the tree comes off his back and is lit, and the carol plays. The candles and the hearth warm the room (`uCosy`), the little ones chase each other about in front of him, and his lantern goes out. After a good look the view draws back into the snow and the door swings shut (`home.door`), with "Merry Christmas" lettered on it. There is no score.

## Words
- Captions and cards speak to the player as "you". The robin and the vole are "she".

## Clearings
- The run is always forwards. At a clearing he has to stop: the camera swings round to the side and he can walk freely in any direction. Clearings cannot be skipped.
- He cannot lose the journey in one, except to the robin's hawk, but the storm keeps building while he works (`late`).

### The robin (`GLADE`, in the wood)
- He runs for a little over half a minute before he meets her, so the steering and jumping are familiar first (`START`).
- She is caught in brambles across the path. He stands the tree in the snow, takes hold of each of five loose ends and pulls it away, then fetches the tree.
- A hawk circles while he works (`raid`). Its shadow slides towards him or towards the standing tree. A jump close by frightens it off, so he has to break away to guard the tree.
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
- He digs her out, then leads her back. She keeps to his light: when the flame dips she needs him close, and if he runs ahead she stops until he comes back for her.
- Her mother has antlers because female reindeer keep theirs through winter. Her nose is red and glows a little, so she can be found in the dark.
- The storm eases a little in the hollow, and the owls wait until he is well past it.

## The town
- At the end of dusk the path bends into a town lit for Christmas (`TOWN`): a street, a square with a great tree, and a clocktower with the road running under its arch.
- The church tolls three slow strokes every so often on the way. It grows louder towards the town, fades behind him (`toll`). Wind and choir dip under each stroke.
- Effects and music are files in `audio` (`BANK`, `LOOPS`), several takes of most, never played quite the same twice (`snd.play`). Each still has its version made in code, which plays if the file has not loaded (`snd.fx`).
- The music is quiet and heard as if from another room, a little louder and clearer for each friend helped. It gives way to the choir in the town, drops when something hunts him, and stops for the carol at home (`mix`). Three pieces were made: a music box, a parlour piano and a fireside guitar. `#parlour` or `#fireside` on the address plays the others.
- On the last field a stormier piece takes over (`snd.storm`), swells towards the oak and falls away at the door. The church bell tolls behind him all the way across, one slow stroke at a time, and the wind and music dip under each.
- The clock strikes five as he enters the square. It stays dusk until he leaves the last houses, and night falls there.
- The houses shelter him, so the storm drops there and returns beyond the last lamp.
- Its own obstacles, seen from mouse height: walkers' boots, dropped parcels, rolling barrels, sledges with somebody pulling them, a cat, and ice that he slides on without stumbling.

## Snow underfoot
- Snow is slippery: he slides on after every turn, further as it deepens (`slip`). Ice hardly answers at all, and spins him. There are icy patches from dusk onwards, and the frozen brook is ice all the way.
- He leaves a trail of pawprints.

## Kindness returned
- On the last field two voles wait with lanterns. They light his way, but give back no flames.

## Counting journeys
- Two anonymous counts, `set-off` and `reached-home` (`tally`), sent to GoatCounter from the live page only. No cookies and no player details in what the game sends. Going back to a checkpoint is not a new journey.
- `COUNT` holds the GoatCounter site code. Empty it to switch counting off.
