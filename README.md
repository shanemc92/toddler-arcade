# Toddler Arcade

Calm little games for small people, in a single HTML file. Thirty-eight games for letters, phonics, numbers, colours, shapes, music and gentle play, built for a three-year-old. Every prompt is spoken, nothing is timed and nothing ever says "wrong". No frameworks, no build step, no tracking.

The little sibling of [Gltch Arcade](https://github.com/shanemc92/gltch-arcade).

![Toddler Arcade: the home screen, ABC Book, Feed the Monster and Shape Sorter](assets/preview.jpg)

**Play it:** https://shanemc92.github.io/toddler-arcade/

## Made for a toddler

- **Spoken, not written.** A three-year-old can't read, so every prompt is read aloud by the device's own text-to-speech ("Can you find bee?"). The words also show as a caption for grown-ups, and the speaker button says the last thing again.
- **Pictures and big buttons.** Six big doors (Letters, Numbers, Colours & shapes, Play, Music & sounds, Action) lead to 4 to 8 games each. Every button is sized for small fingers.
- **No losing.** A wrong tap gets a soft wobble and the answer said out loud ("That's dee. Can you find bee?"). After two misses the right answer gently glows. No timers, scores or lives. Even the Action games can't be lost: a fire never grows, a ghost only sinks back into its hole, fruit that is missed just falls, and a bump in Race Car only slows the car.
- **Calm by design.** Soft colours, soft sounds and slow movement. No flashing, tickets, streaks or prizes. The Action games move more, but only in slow arcs and soft sounds. Five right answers (or five fires out, five ghosts caught, eight fruits sliced, a finished race, three dishes cooked) fill a row of dots and earn a sticker, then the game stops and waits for **Again**, which gives you a natural point to stop. The music games have no end: they are for playing with.
- **Calm mode.** Cuts the movement right down (the Action games run slower, with fewer sparkles). It starts on if the device asks for reduced motion.
- **Guards for little hands.** Leaving a game needs a one-second hold on the house button (you can switch that off), and settings need a two-second hold on the cog. Long-press menus and pinch zoom are blocked. To lock the device to the app, use Guided Access on iPhone and iPad or Screen pinning on Android.
- **Letter names and letter sounds.** Most letter games use names ("B. B is for ball."). Letter Sounds and Find the Sound teach all 42 phonics sounds in the order most Irish schools use (s a t i p n first). The device voice can't make pure sounds, so the sounds are recordings in the `sounds/` folder, played before each word ("s... s... sun"). If the folder is missing, Letter Sounds says just the words and Find the Sound asks for a grown-up. To change how a letter name is spoken, edit `LETTER_SAY`.
- **One file plus the sounds, nothing from anywhere else.** `index.html` (about 230 KB) holds all the CSS, JavaScript and drawings. The pictures are emoji, so they look like the ones on your own device.
- **Installable and offline, if you want.** The same manifest and tiny network-first service worker as Gltch Arcade. Chrome, Edge and Android can install it as an app; on iPhone and iPad use Share, then Add to Home Screen.
- **Private.** Settings stay in `localStorage` on the device. On-device voices are picked first, because online voices send the words being read (including the child's name, if you set one) to the browser maker. The settings mark which voices are online.

## Grown-up settings

Press and hold the cog on the home screen for two seconds.

| Setting | What it does |
|---|---|
| Child's name | Used in "Well done!" and as the first word in Spell It. Letters only. |
| Letters | Capitals, small letters or both. |
| Count up to | 5, 10 or 20. |
| Sound groups in Find the Sound | Up to group 1 (s a t i p n) through 7 (all 42 sounds). Starts at 1. |
| Answers to pick from | 2, 3 or 4. Also sets the jigsaw (2, 4 or 6 pieces), memory pairs (2, 3 or 4), shape sorter (3, 4 or 5 shapes), peekaboo bushes and the buttons in Cooking and Coffee Machine. |
| Voice | On or off, which voice, slow or normal speed. |
| Sound effects | On or off, and the volume. |
| Calm mode | Less movement. |
| Hold the house button to leave a game | On or off. |
| Full screen | Where the browser supports it. |

## The games

Every game has its own link, such as `#find-the-letter`, so you can save one to the home screen.

### Letters (8)

| Game | What it is |
|---|---|
| [ABC Book](https://shanemc92.github.io/toddler-arcade/#abc-book) | A to Z with a picture for each: "A. A is for apple." Swipe, use the arrows or jump with the letter strip. |
| [Letter Sounds](https://shanemc92.github.io/toddler-arcade/#letter-sounds) | All 42 phonics sounds in school order, in seven groups: "sss. sss. Sun." Swipe, use the arrows or jump with the sound strip. |
| [Find the Letter](https://shanemc92.github.io/toddler-arcade/#find-the-letter) | "Can you find bee?" Small letters that look alike (b, d, p, q) never appear together. |
| [Find the Sound](https://shanemc92.github.io/toddler-arcade/#find-the-sound) | "Which one says sss? Sss, as in sun." Pick the letters that make the sound, from the groups set in settings. |
| [Big and Little](https://shanemc92.github.io/toddler-arcade/#big-and-little) | Match a capital to its small letter, and back again. |
| [Starts With](https://shanemc92.github.io/toddler-arcade/#starts-with) | Pick the picture that starts with the letter. |
| [Trace Letters](https://shanemc92.github.io/toddler-arcade/#trace-letters) | Follow the dotted letter with a finger. Only travelling along a stroke counts, so scribbling across it does not, and the colour shows exactly what has counted. It fills in once nearly all of the line has been followed; a long scribble wipes it and asks for a slow try. |
| [Spell It](https://shanemc92.github.io/toddler-arcade/#spell-it) | Tap the letters in order to spell a short word. If you set a name, it spells that first. |

### Numbers (6)

| Game | What it is |
|---|---|
| [Counting Book](https://shanemc92.github.io/toddler-arcade/#counting-book) | Tap each thing to count it out loud. |
| [How Many?](https://shanemc92.github.io/toddler-arcade/#how-many) | Count the things, then pick the number. Tapping them counts along. |
| [Find the Number](https://shanemc92.github.io/toddler-arcade/#find-the-number) | "Can you find the number 7?" |
| [Dot to Dot](https://shanemc92.github.io/toddler-arcade/#dot-to-dot) | Join the dots in order to make a star, house, heart, fish, rocket, crown, tree or boat. |
| [Trace Numbers](https://shanemc92.github.io/toddler-arcade/#trace-numbers) | Trace 1 to 10 (or 1 to 5), finished the same way as the letters. |
| [Feed the Monster](https://shanemc92.github.io/toddler-arcade/#feed-the-monster) | "Can you give me 4 bananas, please?" Count food into a friendly monster. |

### Colours & shapes (8)

| Game | What it is |
|---|---|
| [Colour Hunt](https://shanemc92.github.io/toddler-arcade/#colour-hunt) | Find the balloon in each colour. |
| [Shape Sorter](https://shanemc92.github.io/toddler-arcade/#shape-sorter) | Drag each shape into its hole, or tap it and then tap the hole. |
| [Find the Shape](https://shanemc92.github.io/toddler-arcade/#find-the-shape) | "Can you find the circle?" Look-alikes (circle and oval, square and rectangle or diamond) never appear together. With 2 answers it sticks to circle, square, triangle, star and heart. |
| [Mix Colours](https://shanemc92.github.io/toddler-arcade/#mix-colours) | Pour two paints into the bowl and see what they make. |
| [What Comes Next?](https://shanemc92.github.io/toddler-arcade/#what-comes-next) | Finish the pattern. Starts with AB, then mixes in AAB, ABB and ABC. |
| [Big or Small](https://shanemc92.github.io/toddler-arcade/#big-or-small) | Tap the big one, or the small one. |
| [Shadow Match](https://shanemc92.github.io/toddler-arcade/#shadow-match) | Match a picture to its shadow. |
| [Jigsaw](https://shanemc92.github.io/toddler-arcade/#jigsaw) | Picture puzzles in 2, 4 or 6 pieces. |

### Play (8)

| Game | What it is |
|---|---|
| [Bubble Pop](https://shanemc92.github.io/toddler-arcade/#bubble-pop) | Slow, floating bubbles to pop. |
| [Finger Paint](https://shanemc92.github.io/toddler-arcade/#finger-paint) | Seven colours, a rainbow brush and three stamps picked at random from a pool of 32 every time it opens. Picking a colour or stamp says its name. |
| [Bath Time](https://shanemc92.github.io/toddler-arcade/#bath-time) | Rub the mud off a muddy animal. |
| [Peekaboo](https://shanemc92.github.io/toddler-arcade/#peekaboo) | Watch an animal hide behind a bush, then find it. |
| [Memory Match](https://shanemc92.github.io/toddler-arcade/#memory-match) | Turn over the cards and find the pairs. |
| [Fish Tank](https://shanemc92.github.io/toddler-arcade/#fish-tank) | Tap the water to feed the fish. A different crowd of painted fish, a puffer, a turtle or an octopus, and a jellyfish live in the tank each visit, and every so often a big, smiley, friendly shark swims past (tap it for a giggle and a roll). |
| [Coffee Machine](https://shanemc92.github.io/toddler-arcade/#coffee-machine) | An animal asks for a drink with a topping ("a hot chocolate with marshmallows"). Press the right button, watch the cup fill, add the topping and serve it. Four customers earn a sticker. |
| [Cooking](https://shanemc92.github.io/toddler-arcade/#cooking) | Make soup, pizza, salad, a smoothie, a sandwich, pancakes or a cake. Add the three ingredients the recipe card shows, one at a time, then tap to cook it and the finished dish appears. Three dishes earn a sticker. |

### Music & sounds (4)

| Game | What it is |
|---|---|
| [Xylophone](https://shanemc92.github.io/toddler-arcade/#xylophone) | Eight bars to play. Or pick Twinkle Twinkle, Mary Had a Little Lamb or Row, Row, Row Your Boat, and every tap plays the next note of the song. |
| [Drums](https://shanemc92.github.io/toddler-arcade/#drums) | A proper drum kit: bass drum, snare, three toms, hi-hat and a crash cymbal. Every finger sounds, so two hands can bang at once, and sliding a finger across the kit rolls over the drums. |
| [Synth](https://shanemc92.github.io/toddler-arcade/#synth) | Slide a finger across eight colours to make a held note that glides (up to four fingers at once). Pick a sound: organ, robot, space or buzzy bee. The notes are a pentatonic scale, so anything sounds tuneful. |
| [Who Says Moo?](https://shanemc92.github.io/toddler-arcade/#who-says-moo) | Which animal makes that sound? |

### Action (4)

| Game | What it is |
|---|---|
| [Fire Rescue](https://shanemc92.github.io/toddler-arcade/#fire-rescue) | Fires start in the windows. Hold a finger on one and the fire engine sprays it until it is out. Five fires put out earn a sticker. |
| [Ghost Catcher](https://shanemc92.github.io/toddler-arcade/#ghost-catcher) | Ghosts fade in and out of the night sky at random. Touch one with the green laser and drag it, wiggling, into the ghost trap. Ghosts that are left alone just fade away again. Five ghosts caught earn a sticker. |
| [Fruit Slice](https://shanemc92.github.io/toddler-arcade/#fruit-slice) | Fruit floats up slowly. Swipe through it to slice it in two, with juice and its name said aloud. Eight slices earn a sticker. |
| [Race Car](https://shanemc92.github.io/toddler-arcade/#race-car) | Touch the left or right of the road to steer the car between three lanes, around cones, rocks and wandering sheep and cows. A bump only slows the car down. Reach the chequered flag for a sticker. |

## Run it locally

Open `index.html` in any modern browser and press play. The first tap switches on the sound and voice, which browsers insist on.

If the voice sounds wrong, hold the cog and pick another one. Most phones and tablets have good built-in voices. On a computer, the "online" voices are often the clearest, but they send the words to the browser maker.

## The phonics sounds

`sounds/` holds one MP3 per sound, named `01-s.mp3` to `42-ar.mp3` in the order of `PHONICS` in the script (`SOUND_NAMES` lists the names). x, qu and ue are two recordings joined (k+s, k+w, y+oo). To swap a sound, replace its file with another short MP3 of the same name.

## Licence

MIT. See [LICENSE](LICENSE).
