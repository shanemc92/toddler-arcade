# Toddler Arcade

Calm little games for small people, in a single HTML file. Seventy games for letters, phonics, numbers, colours, shapes, feelings, music, gentle play, first science and building, built for a three-year-old. Every prompt is spoken, nothing is on a clock (Copy the Beat only asks you to keep a gentle rhythm) and nothing ever says "wrong". No frameworks, no build step, no tracking.

The little sibling of [Gltch Arcade](https://github.com/shanemc92/gltch-arcade).

![Toddler Arcade: the home screen, ABC Book, Feed the Monster and Shape Sorter](assets/preview.jpg)

**Play it:** https://shanemc92.github.io/toddler-arcade/

## Made for a toddler

- **Spoken, not written.** A three-year-old can't read, so every prompt is read aloud by the device's own text-to-speech ("Can you find bee?"). The words also show as a caption for grown-ups, and the speaker button says the last thing again.
- **Feelings, with a grown-up.** The Feelings games name what a face feels like, what might make someone feel that way, and what can help (a cuddle, slow breaths, stomping, telling a grown-up). Each feeling keeps its own colour in every game, so yellow is always happy and blue is always sad, and the faces are drawn in the page so they look the same on every device. They are made to be played with a grown-up, who can talk about it afterwards.
- **Pictures and big buttons.** Every game is on one scrolling home page, grouped under nine headings (Letters, Numbers, Colours & shapes, Play, Feelings, Music & sounds, Action, Science, Build & code) with 6 to 11 games each, and the heading stays at the top while its games scroll past. Every button is sized for small fingers.
- **No losing.** A wrong tap gets a soft wobble and the answer said out loud ("That's dee. Can you find bee?"). After two misses the right answer gently glows. No timers, scores or lives. Even the Action games can't be lost: a fire never grows, a ghost only sinks back into its hole, fruit that is missed just falls, a bump in Race Car only slows the car, and the aliens in Space Blasters never reach the rocket. In Shoo, Burglars! a burglar who reaches the door is just barked at by the dog and runs off to try again, in Copy the Beat a tap that is off the beat only plays the pattern again, and in Floor Is Lava a pet that hops too far just goes plop into the lava, says "hot hot hot!" and is popped back onto its cushion. The Science and Build games can't be lost either: a tower can always be knocked down and built again, a marble that misses just rolls back, a cup that is too full pours out, and a wrong turn only sends the bee home, a bridge with a gap just splashes the car and lets it try again (and so does a stunt track that stops short, with a duck that pops up in the water), a train waits until every piece of track is down, and dominoes that stop are simply stood up again. The Feelings games can't be lost either: a face that misses just hears what that face feels like, and the question again, and every feeling is called okay.
- **Calm by design.** Soft colours, soft sounds and slow movement. No flashing, tickets, streaks or prizes. The Action games move more, but only in slow arcs and soft sounds. Five right answers (or five fires out, five ghosts caught, eight fruits sliced, a finished race, three dishes cooked, five cups filled, three plants grown, four vehicles washed, three boxes tidied, five slow breaths, three grumpy clouds calmed, four crossings of the lava floor and so on) fill a row of dots and earn a sticker, then the game stops and waits for **Again**, which gives you a natural point to stop. Xylophone, Drums, Synth, Play a Tune, Face Maker, Stunt Track, How Do I Feel? and Calm Jar have no end: they are for playing with.
- **Calm mode.** Cuts the movement right down (the Action games run slower, with fewer sparkles). It starts on if the device asks for reduced motion.
- **Guards for little hands.** Leaving a game needs a one-second hold on the house button (you can switch that off), and settings need a two-second hold on the cog. Long-press menus and pinch zoom are blocked. To lock the device to the app, use Guided Access on iPhone and iPad or Screen pinning on Android.
- **Letter names and letter sounds.** Most letter games use names ("B. B is for ball."). Letter Sounds and Find the Sound teach all 42 phonics sounds in the order most Irish schools use (s a t i p n first). The device voice can't make pure sounds, so the sounds are recordings in the `sounds/` folder, played before each word ("s... s... sun"). If the folder is missing, Letter Sounds says just the words and Find the Sound asks for a grown-up. To change how a letter name is spoken, edit `LETTER_SAY`.
- **One file plus the sounds, nothing from anywhere else.** `index.html` (about 700 KB) holds all the CSS, JavaScript and drawings, including a small 2D physics engine of its own (stacking, friction, rolling) for Block Stacker, Marble Run, Domino Run and Stunt Track. The pictures are emoji, so they look like the ones on your own device.
- **Installable and offline, if you want.** The same manifest and tiny network-first service worker as Gltch Arcade. Chrome, Edge and Android can install it as an app; on iPhone and iPad use Share, then Add to Home Screen.
- **Private.** Settings stay in `localStorage` on the device. On-device voices are picked first, because online voices send the words being read (including the child's name, if you set one) to the browser maker. The settings mark which voices are online.

## Grown-up settings

Press and hold the cog on the home screen for two seconds.

| Setting | What it does |
|---|---|
| Child's name | Used in "Well done!", as the first word in Spell It and when the face in Face Maker says hello. Letters only. |
| Letters | Capitals, small letters or both. |
| Count up to | 5, 10 or 20, also the biggest number on a number bubble in Bubble Pop. Count the Cakes goes up to 10 at most. |
| Sound groups in Find the Sound | Up to group 1 (s a t i p n) through 7 (all 42 sounds). Starts at 1. |
| Answers to pick from | 2, 3 or 4. Also sets the jigsaw (2, 4 or 6 pieces), memory pairs (the first round has 2, 3 or 4 pairs and each round adds one), shape sorter (3, 4 or 5 shapes), peekaboo bushes, the buttons in Cooking and Coffee Machine, and the answers in Which Instrument?, Weather Dress-up, Where Do I Live? and Who Says Moo? (Tidy Up uses 2 boxes with 2 answers, otherwise 3, and one more after a sticker). In the quiz games that grow, every sticker you earn adds one more answer to pick from (up to 4). In the Feelings games it sets how many faces there are to pick from, and how many feelings the games use: 6 with 2 answers (happy, sad, angry, scared, surprised, sleepy), 8 with 3 (adding excited and silly) and all 11 with 4 (adding calm, loved and worried). |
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

### Numbers (7)

| Game | What it is |
|---|---|
| [Counting Book](https://shanemc92.github.io/toddler-arcade/#counting-book) | Tap each thing to count it out loud. |
| [How Many?](https://shanemc92.github.io/toddler-arcade/#how-many) | Count the things, then pick the number. Tapping them counts along. |
| [Find the Number](https://shanemc92.github.io/toddler-arcade/#find-the-number) | "Can you find the number 7?" |
| [Dot to Dot](https://shanemc92.github.io/toddler-arcade/#dot-to-dot) | Join the dots in order to make a star, house, heart, fish, rocket, crown, tree or boat. |
| [Trace Numbers](https://shanemc92.github.io/toddler-arcade/#trace-numbers) | Trace 1 to 10 (or 1 to 5), finished the same way as the letters. |
| [Feed the Monster](https://shanemc92.github.io/toddler-arcade/#feed-the-monster) | "Can you give me 4 bananas, please?" Count food into a friendly monster. |
| [Count the Cakes](https://shanemc92.github.io/toddler-arcade/#count-the-cakes) | A bear, puppy, kitten, bunny or another friend asks for some cakes. Tap the cake to put one on the plate (counted aloud), then tap the green tick to serve. It counts the cakes back out one by one: too few and it asks for more, too many and it asks you to tap one off the plate. Some rounds start with cakes already on the plate, and ask you to add one or two more ("Five and one more makes six!") or to take one or two away ("Nine, take away two, leaves seven!"). Goes up to the number set in settings (10 at most). Five orders earn a sticker. |

### Colours & shapes (8)

| Game | What it is |
|---|---|
| [Colour Hunt](https://shanemc92.github.io/toddler-arcade/#colour-hunt) | Find the balloon in each colour, then find something that is that colour: "Can you find something red?" with an apple, a fire engine or a rose to pick from. Two balloon rounds and three of things make a set of five. |
| [Shape Sorter](https://shanemc92.github.io/toddler-arcade/#shape-sorter) | Drag each shape into its hole, or tap it and then tap the hole. |
| [Find the Shape](https://shanemc92.github.io/toddler-arcade/#find-the-shape) | "Can you find the circle?" Look-alikes (circle and oval, square and rectangle or diamond) never appear together. With 2 answers it sticks to circle, square, triangle, star and heart. |
| [Mix Colours](https://shanemc92.github.io/toddler-arcade/#mix-colours) | Pour two paints into the bowl and see what they make. |
| [What Comes Next?](https://shanemc92.github.io/toddler-arcade/#what-comes-next) | Finish the pattern. Starts with AB, then mixes in AAB, ABB and ABC. |
| [Big or Small](https://shanemc92.github.io/toddler-arcade/#big-or-small) | Tap the big one, or the small one. Later rounds add the biggest, the smallest or the middle one of three, and "which animal is bigger?" (an ant or an elephant, a mouse or a giraffe). |
| [Shadow Match](https://shanemc92.github.io/toddler-arcade/#shadow-match) | Match a picture to its shadow. |
| [Jigsaw](https://shanemc92.github.io/toddler-arcade/#jigsaw) | Picture puzzles in 2, 4 or 6 pieces. |

### Play (11)

| Game | What it is |
|---|---|
| [Bubble Pop](https://shanemc92.github.io/toddler-arcade/#bubble-pop) | Slow, floating bubbles to pop, with a row of four buttons under the picture: plain bubbles, or bubbles carrying letters, numbers or colours. In those three it asks for one ("Can you pop the letter B?"), says what each bubble is as it pops, and nothing is ever wrong. After a few quiet seconds the bubble it asked for gets a golden ring. |
| [Finger Paint](https://shanemc92.github.io/toddler-arcade/#finger-paint) | Seven colours, a rainbow brush and three stamps picked at random from a pool of 32 every time it opens. Picking a colour or stamp says its name. |
| [Bath Time](https://shanemc92.github.io/toddler-arcade/#bath-time) | Rub the mud off a muddy animal. |
| [Peekaboo](https://shanemc92.github.io/toddler-arcade/#peekaboo) | Watch an animal hide behind a bush, then find it. |
| [Memory Match](https://shanemc92.github.io/toddler-arcade/#memory-match) | Turn over the cards and find the pairs. Three rounds to a sticker, each with its own pictures (animals, fruit, vehicles, toys) and one more pair than the last. |
| [Fish Tank](https://shanemc92.github.io/toddler-arcade/#fish-tank) | Tap the water to feed the fish. A different crowd of painted fish, a puffer, a turtle or an octopus, and a jellyfish live in the tank each visit, and every so often a big, smiley, friendly shark swims past (tap it for a giggle and a roll). |
| [Coffee Machine](https://shanemc92.github.io/toddler-arcade/#coffee-machine) | An animal asks for a drink with a topping ("a hot chocolate with marshmallows"). Press the right button, watch the cup fill, add the topping and serve it. Four customers earn a sticker. |
| [Cooking](https://shanemc92.github.io/toddler-arcade/#cooking) | Make soup, pizza, salad, a smoothie, a sandwich, pancakes or a cake. Add the three ingredients the recipe card shows, one at a time, then tap to cook it and the finished dish appears. Three dishes earn a sticker. |
| [Car Wash](https://shanemc92.github.io/toddler-arcade/#car-wash) | A muddy car, bus, lorry, tractor, fire engine, police car, ambulance, taxi, van, racing car, pickup truck, jeep, scooter, aeroplane, helicopter or train drives in. Rub it with the soapy sponge until it is covered in bubbles, rinse it clean with the water, then polish it with the sparkly cloth until it shines, and it drives away. After each sticker the next vehicles are muddier. Four vehicles washed earn a sticker. |
| [Tidy Up](https://shanemc92.github.io/toddler-arcade/#tidy-up) | A messy rug of toys. Drag each toy into the box for its kind, or tap it and then tap the box. There are ten kinds (animals, balls, vehicles, fruit, clothes, instruments, sea animals, treats, toys and tools), and every few rounds the boxes are colours instead: red, yellow, blue and green things. Kinds that overlap, like animals and sea animals, are never in the same round. After a sticker there is one more box (up to four). Three tidy-ups earn a sticker. |
| [Face Maker](https://shanemc92.github.io/toddler-arcade/#face-maker) | Build a funny face from 12 pairs of eyes, 6 eyebrows, 8 noses, 10 mouths, 8 hairstyles, 10 hats, 7 extras (freckles, a moustache, a beard, a bow tie, a plaster) and 8 skin colours, or press the dice for a surprise. Press the thumbs up and the face says hello (by name, if you set one). Press the target and it asks for a feeling face ("Can you make a surprised face?"): pick the parts, press the thumbs up and it says whether it looks right and what to change. It has no end, so it is for playing with. |

### Feelings (8)

| Game | What it is |
|---|---|
| [Feeling Faces](https://shanemc92.github.io/toddler-arcade/#feeling-faces) | "Can you find the sad face?" Pick the face that feels happy, sad, angry, scared, surprised or sleepy, and more with a higher "Answers to pick from". A miss hears what that face feels like. The rounds change as you go: find the face, "Which face is different?" (one face feels different from the others) and "Find the same face" (match a big face). Every other round it also asks "Can you make a happy face?". Faces that are easy to mix up, like sad and worried, are not put side by side. After a sticker there is one more face to pick from. |
| [How Do I Feel?](https://shanemc92.github.io/toddler-arcade/#how-do-i-feel) | A check-in with no right answer. Tap the face that is most like you and it says "You feel sad. It is okay to feel sad. Everybody feels sad sometimes.", then offers two or three things to try: a cuddle, a teddy hug, holding a hand, telling a grown-up, stomping, jumping and wiggling, a rest, a quiet story or saying I love you. Slow breaths are three slow breaths with the face growing and shrinking. A sad, angry, scared or worried face turns calm once something has helped. It has no end, so it is for playing with. |
| [What Happened?](https://shanemc92.github.io/toddler-arcade/#what-happened) | A little picture story ("The bear's balloon floated away.") and the question "How does the bear feel?". Tap the face that fits. 55 scenes across all 11 feelings, and the right face joins the picture. Some rounds are two-part stories ("The fox dropped his ice cream. Then a friend shared theirs.") that ask how the fox feels now, and the face changes with the story. Five right answers earn a sticker, and after that there is one more face to pick from. |
| [What Helps?](https://shanemc92.github.io/toddler-arcade/#what-helps) | A big face shows a feeling, and the question is "When we feel sad, what can help?". The answers are a cuddle, a teddy hug, holding a hand, telling a grown-up, slow breaths, squeezing a pillow, stomping, counting to ten, a rest, a quiet story, jumping and wiggling, saying I love you, listening to music, drawing, going outside or splashing in water, and the wrong ones are kindly said to be for another feeling ("Stomping your feet can help when we feel angry."). Then you try it together: tap the picture to hug the teddy, stomp, count, dance or draw (three or four taps, or two slow breaths), and the face turns calm. Five right answers earn a sticker. |
| [Kind Friends](https://shanemc92.github.io/toddler-arcade/#kind-friends) | An animal friend is sad, hurt, on their own or scared. How can we help? Give a hug, share your toys, ask to play, help look, build it again, hold a hand, ask if they are okay, help them up, put on a plaster, clap for them, say thank you, say sorry, take a slow breath together, take turns or tell a grown-up. 31 little scenes, and the friend's face turns happy when you pick a kind thing to do. Look-alike acts are never put side by side. Five right answers earn a sticker, and after that there is one more answer to pick from. |
| [Balloon Breaths](https://shanemc92.github.io/toddler-arcade/#balloon-breaths) | Five slow breaths. A balloon swells while you breathe in (four seconds) and shrinks while you breathe out (five), a different colour each time, or switch to a flower to smell and a candle to blow out. A soft voice guides each breath ("Breathe in, nice and slow."), with a gentle rising and falling tone. Calm mode doesn't hurry it. Five breaths earn a sticker. |
| [Grumpy Cloud](https://shanemc92.github.io/toddler-arcade/#grumpy-cloud) | A cloud with an angry face. Stomp, or roar like a lion (counts double), to let the big feeling out, and the cloud shrinks and turns pale until it pops. Then the sun comes out and there is one slow breath to finish. Three clouds earn a sticker. |
| [Calm Jar](https://shanemc92.github.io/toddler-arcade/#calm-jar) | A jar of glitter. Shake it, or drag a finger through it to swirl, then watch the glitter float down for about fifteen seconds while you breathe slowly. Four glitter colours. When it is still it says "All settled. Lovely and calm." It has no end, so it is for playing with. |

### Music & sounds (7)

| Game | What it is |
|---|---|
| [Xylophone](https://shanemc92.github.io/toddler-arcade/#xylophone) | Eight bars to play. Or pick Twinkle Twinkle, Mary Had a Little Lamb or Row, Row, Row Your Boat, and every tap plays the next note of the song. |
| [Drums](https://shanemc92.github.io/toddler-arcade/#drums) | A proper drum kit: bass drum, snare, three toms, hi-hat and a crash cymbal. Every finger sounds, so two hands can bang at once, and sliding a finger across the kit rolls over the drums. |
| [Synth](https://shanemc92.github.io/toddler-arcade/#synth) | Slide a finger across eight colours to make a held note that glides (up to four fingers at once). Pick a sound: organ, robot, space or buzzy bee. The notes are a pentatonic scale, so anything sounds tuneful. |
| [Who Says Moo?](https://shanemc92.github.io/toddler-arcade/#who-says-moo) | Which animal makes that sound? 24 animals, and sometimes a thing instead (a fire engine, a train, a clock). Some rounds are the other way round: a picture, and which sound does it make ("What does the cow say?" moo, woof woof or quack quack). After a sticker there is one more answer to pick from. |
| [Play a Tune](https://shanemc92.github.io/toddler-arcade/#play-a-tune) | A piano of eight coloured keys. Pick one of 11 songs (Hot Cross Buns, Old MacDonald, Jingle Bells, Happy Birthday, Ode to Joy, Twinkle Twinkle, Mary Had a Little Lamb, Row Row Row Your Boat, Frère Jacques, London Bridge or Incy Wincy Spider) and the speaker plays it first, then lights each key in turn for you to press. The parrot is Copy Me: the piano plays one note, then two, then three, up to eight, and you play them back (a glowing key helps after a couple of misses). The red button records your own tune, and the play button plays it back. Or just press the keys, and slide a finger across them. |
| [Which Instrument?](https://shanemc92.github.io/toddler-arcade/#which-instrument) | Listen to a short tune on one of 15 instruments (a piano, drum, bell, trumpet, violin, guitar, saxophone, flute, harp, xylophone, triangle, cymbal, tambourine, maracas or whistle) and pick the one that played it. Other rounds ask whether the second sound was higher or lower, whether a drum is fast or slow, whether the second sound was louder or quieter, and how many bells you heard. Nothing is ever wrong: it plays the sound again. Five right answers earn a sticker, and after that there is one more answer to pick from. |
| [Copy the Beat](https://shanemc92.github.io/toddler-arcade/#copy-the-beat) | A red drum and a blue drum play a short pattern, one beat after another, then it is your turn to tap the same drums back, in time. A wrong drum, or a tap that comes much too early or too late, only plays the pattern again (after two misses the next drum glows and the timing is more forgiving). The rhythms grow from two beats to six, and the game plays the pattern again if you wait. Five patterns copied earn a sticker, and after that the beats are made up fresh each time and get longer, up to eight beats with quick taps in them. Left and right arrow keys work too. |

### Action (7)

| Game | What it is |
|---|---|
| [Fire Rescue](https://shanemc92.github.io/toddler-arcade/#fire-rescue) | Fires start in the windows. Hold a finger on one and the fire engine sprays it until it is out. Five fires put out earn a sticker. |
| [Ghost Catcher](https://shanemc92.github.io/toddler-arcade/#ghost-catcher) | Ghosts fade in and out of the night sky at random. Touch one with the green laser and drag it, wiggling, into the ghost trap. Ghosts that are left alone just fade away again. Five ghosts caught earn a sticker. |
| [Fruit Slice](https://shanemc92.github.io/toddler-arcade/#fruit-slice) | Fruit floats up slowly. Swipe through it to slice it in two, with juice and its name said aloud. Eight slices earn a sticker. |
| [Race Car](https://shanemc92.github.io/toddler-arcade/#race-car) | Touch the left or right of the road to steer the car between three lanes, around cones, rocks and wandering sheep and cows. A bump only slows the car down. Reach the chequered flag for a sticker. |
| [Space Blasters](https://shanemc92.github.io/toddler-arcade/#space-blasters) | A gentle take on the arcade classic. Slide a finger to move the rocket and hold to zap rows of pixel aliens as they march from side to side. They never drop anything and never come near the rocket, and each one pops into stars. Three waves earn a sticker. Arrow keys and space work too. |
| [Shoo, Burglars!](https://shanemc92.github.io/toddler-arcade/#shoo-burglars) | Burglars sneak down three paths towards the house, and you lay silly traps in their way, like in the Home Alone films. Pick a trap, tap the floor to lay it, and shoo five burglars away to finish a level. Five levels, each in a new place with its own traps and burglars: the front garden (marbles, paint can, glue, springy pad), the driveway (toy car, banana skin, water bucket, rocket), the snowy garden (slippery ice, rope net), the kitchen (feather pillow) and the Christmas room. Traps make a burglar slip and spin, get something dropped on his head, stick fast or be flung away. The burglars get quicker and bigger as you go: a crook in a flat cap, a balaclava burglar, a ninja, a raccoon and a big bear, all drawn full length in the same style. Up to four traps are out at once, and the oldest is tidied away to make room. A burglar who reaches the door is barked at by the dog and runs off to try again. Each finished level earns a sticker and leads on to the next; the fifth leads back to the first. Made for a phone held upright, and works at any size. |
| [Floor Is Lava](https://shanemc92.github.io/toddler-arcade/#floor-is-lava) | The floor is bubbling lava and the room is full of cushions, rugs, beanbags, boxes and stools, seen from above. Tap the next one to hop to it and get your pet from the sofa to the teddy on the bed, in rooms that are laid out afresh each time (a tall screen is crossed from the bottom up, a wide one from left to right). A hop that is too far, or a tap on the lava itself, ends in a plop, a "hot hot hot!" and a pop back onto the cushion you were on, which is half the fun. If a pet waits a while, a dotted ring shows the next cushion. Four crossings earn a sticker. |

### Science (7)

| Game | What it is |
|---|---|
| [Sink or Float](https://shanemc92.github.io/toddler-arcade/#sink-or-float) | Six things on a shelf: a duck, a boat, a lemon, a key, a rock, a hammer. Drag each into the tank (or just tap it) and see whether it floats or sinks, with a splash and the answer said aloud. Everything tried earns a sticker. |
| [Pour and Fill](https://shanemc92.github.io/toddler-arcade/#pour-and-fill) | Press and hold to pour a jug into a cup, and let go at the star line: right to the top, halfway, three quarters. Thin cups fill fast and wide ones slowly. Too much just pours out again. Five cups earn a sticker. |
| [Balance Scale](https://shanemc92.github.io/toddler-arcade/#balance-scale) | A kitten, a pineapple or an elephant sits on one side of a scale. Tap numbered cubes onto the other side, counted aloud, until the beam is level, and it says how many cubes the thing weighs. Four things weighed earn a sticker. |
| [Grow a Plant](https://shanemc92.github.io/toddler-arcade/#grow-a-plant) | Water the seed, give it sunshine, water, sunshine, and watch it sprout, grow leaves and bloom into a sunflower, tulip, daisy, rose or hibiscus. A wrong tap says what the plant needs. Three flowers earn a sticker. |
| [Magnets](https://shanemc92.github.io/toddler-arcade/#magnets) | Drag a magnet over a table of things. Paper clips, keys and hammers stick, teddies and apples do not (and it says so). Carry the sticky things to the box. Five magnetic things found earn a sticker. |
| [Weather Dress-up](https://shanemc92.github.io/toddler-arcade/#weather-dress-up) | It is sunny, rainy, snowy or windy, with the weather moving across the sky. What should the child wear or take: sunhat, sunglasses, sandals, sun cream, umbrella, wellies, scarf, gloves, sledge, kite, jacket or wind chime? The right pick goes on, and a wrong one is gently explained. The rounds change: what to put on, "What is the weather like when we need the umbrella?" (pick the weather) and "Pick two things we need". Five rounds earn a sticker, and after that there is one more answer to pick from. |
| [Where Do I Live?](https://shanemc92.github.io/toddler-arcade/#where-do-i-live) | "Where does the camel live?" Pick the farm, the sea, the jungle, the desert, the forest, the snow, the pond, the garden or the mountains (nine homes, 41 animals). Other rounds ask "Who lives in the sea?", "What does the monkey eat?" (16 animals and their food) and "Who lives somewhere else?" (an animal that does not belong with the others). Five animals homed earn a sticker, and after that there is one more answer to pick from. |

### Build & code (7)

| Game | What it is |
|---|---|
| [Block Stacker](https://shanemc92.github.io/toddler-arcade/#block-stacker) | Drag squares, rectangles, two kinds of triangle, circles and arches down from the shelf and stack them up to the star. Real physics: blocks slide, wobble and topple, and circles roll away. Tap a block to turn it, send in the wrecking ball to knock a tower down, or tidy up. Three towers earn a sticker. |
| [Marble Run](https://shanemc92.github.io/toddler-arcade/#marble-run) | Tap or drag the ramps so they slope the right way, then press play and watch the marble roll down into the bucket. A miss just tries again. Three marbles in the bucket earn a sticker. |
| [Bee Path](https://shanemc92.github.io/toddler-arcade/#bee-path) | A first taste of coding. Tap arrows to give the bee a list of steps (up to eight), press go and watch it follow them to the flower. A bump or a miss sends it home to try again, and after two tries dots show the way. Rocks appear in later rounds. Four flowers earn a sticker. |
| [Domino Run](https://shanemc92.github.io/toddler-arcade/#domino-run) | Tap each dotted spot to stand a domino up (4, then 6, then 8), then push the first one and watch the whole line fall with a ding at the end. It uses the same physics as Block Stacker, so the dominoes really topple one into the next. If a gap stops the run, they are stood up again. Three runs earn a sticker. |
| [Bridge Builder](https://shanemc92.github.io/toddler-arcade/#bridge-builder) | A car needs to cross the river. Drag planks (short and long) onto the dotted spots, press go and the car drives across. A plank that is too short or too long just goes back to the tray with a kind word. Bridges of one, two and three planks earn a sticker. |
| [Stunt Track](https://shanemc92.github.io/toddler-arcade/#stunt-track) | A Hot Wheels style stunt track builder. Tap pieces to add them one after another to the end of the track: flat, ramp down, ramp up, a big jump, a **boost** that speeds the car up, a **loop-the-loop** (the car rides all the way round the ring), a **ring of fire** to blast through, and a gap with a warning sign. A loop needs room above it, so it shrinks to fit and says so if the track is too high. Pick from nine toy cars: a car, racing car with a wing, flame-painted hot rod, monster truck with big wheels, flashing police car, rocket car, pickup, bus or fire engine. Press the big go button (or tap the car). The car runs down the start ramp on the same physics as Block Stacker and either jumps the river and reaches the chequered flag, or goes splash. Six **stunt badges** to collect along the top (or bottom on a wide screen): turbo, loop, fire, big air, made it and splash, each with a comic word popping up. Light all six for a stunt star. Crashes count as a trick, so there is no losing. After a splash a friend pops up where the car went in: a duck, a leaping shark or dolphin, or a whale with a spout. Places come in three shapes (one with an island in the middle) and four looks (day, sunset, night with stars and a flying saucer, snow), one button away. There is no end, so cars can crash into the water as often as you like. |
| [Train Tracks](https://shanemc92.github.io/toddler-arcade/#train-tracks) | Lay the missing straight and curved pieces on the dotted track, on a four-by-four grid. Each piece in the tray is drawn exactly like its dotted spot (same turn, never a mirror image), and a piece that is the right sort but turned the wrong way just slides back; after two tries the matching spot glows. Then press go and the little steam train chuffs home. Tracks of 3, 4 and 5 pieces earn a sticker. |

## Run it locally

Open `index.html` in any modern browser and press play. The first tap switches on the sound and voice, which browsers insist on.

If the voice sounds wrong, hold the cog and pick another one. Most phones and tablets have good built-in voices. On a computer, the "online" voices are often the clearest, but they send the words to the browser maker.

## The phonics sounds

`sounds/` holds one MP3 per sound, named `01-s.mp3` to `42-ar.mp3` in the order of `PHONICS` in the script (`SOUND_NAMES` lists the names). x, qu and ue are two recordings joined (k+s, k+w, y+oo). To swap a sound, replace its file with another short MP3 of the same name.

## Licence

MIT. See [LICENSE](LICENSE).
