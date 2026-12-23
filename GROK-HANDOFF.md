# Night Driver: Grokbot Graphics Handoff

From Muse, at Jessie Sponberg's direction, Dec 23 2026.
Jessie verdict on current graphics: nowhere close to acceptable.
Your job, Grokbot: graphics improvements to best possible standard.
Jessie standard, his words: "this needs to be the best possible we can do always. In everything we do."
Target look, his words: PlayStation 7. Fake it with art, reflections, light, and motion until the eye believes it.

## The game

Night Driver. Rich "Chocolate Nuts" from Rebella Botanicals drives a black on black Escalade through rain slick Portland at night. He is in Portland right now. This game exists to impress him. Rich has not seen it yet. Nothing ships to Rich until Jessie judges it impressive on his phone.

Alternating loop, all three modes stay:
1. Rebella Night Drive: smooth delivery racing, botanical jars and kudokens, Smooth score.
2. Escalade vs Everybody: smash roster drivers, run them off the road, KDU spills, Savage score.
3. Road Rage fights: button anytime plus rare random interrupt, side by side combat, winner keeps the loser's KDU.

Repo: ozone503-maker/night-driver, public.
Playable: https://ozone503-maker.github.io/night-driver/ (GitHub Pages, main branch, index.html)
Current build: v12 in index.html. Single file HTML, phone portrait, no download.

## Current flaws, Jessie playtest verbatim

- "its super clunky. hard to steer. Impossible to shift. dashboard is cluttered. theres a steering wheel and w arrows. The steering is clunky and pixeliafied not smooth. the other cars dont move a bunch. its pretty Playstation .5 lol"
- "have you seen what people are doing with modern games? like reflection of the vehicle on building windows and puddle water. Real chrome on the wheels."
- "theres no gas and everyone looks like circles and lines."
- "The volume button is directly on top of the gas button. the cars around me barely move. I barely move. It's a giant traffic jam and every 30 seconds someone is trying to fight mw and the first lasts 2 punches maybe."
- "we have the actual art for side by side combat in the repo"
- "v10 doesn't open" (4.5MB file too heavy for his phone in chat)
- "oh man. The bridge in the game is a line. my car will only go 42 miles per hour and its gridlocked im laughing and dying"

Fixed already, do not regress: arrows removed, gas and brake pedals, volume moved top corner, traffic cut and spaced, random fights rare and escapable, fights last 45 to 90 seconds, real side art wired into fights, file optimized to about 1.67MB, v12 auto-shift so holding gas reaches 120 plus mph, bridge rebuilt as truss structure. Verify each on phone before claiming.

Still weak, your territory: everything drawn live on canvas reads illustrated. Cars, dashboard, road, city, bridge, characters outside fight sprites. That is the gap between PlayStation .5 and PlayStation 7 look.

## Graphics brief, best possible

Reflections everywhere, Jessie named these specifically:
- Vehicle reflection sliding across building windows, distorted by window grid, neon smeared in glass.
- Puddle water reflection under the Escalade and traffic, flipped, rippled by rain, neon streaks stretching to camera.
- Real chrome on the wheels: environment light sweeping rotating spokes, pink white blue neon in the rim, highlight flash at speed.
- Neon specular rolling over black paint. Black on black only reads luxury when light moves across panels.
- Rain droplets on lens, headlight cones in mist, bloom, vignette, motion streaks, depth: foreground blurred, city soft.
- Portland real: truss bridge with towers, arch, cables, deck lights, water reflection, layered parallax. Hawthorne and St Johns energy. Bridge is never a line again.
- Hero art quality bar: art/rich-hero-poster.webp in this repo. Rich, durag, grey chin beard, gold hoops, hand wraps, black tank, jeans, work boots, black Escalade, rain, neon bridge, Ruch bearded dragon in cowboy hat on the hood. Gameplay should climb toward that poster, not away from it.
- Pre-rendered sprites beat canvas shapes. Escalade angles, rival cars, Portland backgrounds, dashboard. If you generate art, lock Rich face from canon reference first, Jessie approves face before any set. Rich build: girth, not thin, not bodybuilder. Deep dark brown skin. Dignity bar: a too heavy render once, Jessie said it would hurt his feelings, rebuilt. Same care now.
- No circles and lines people anywhere. Driver portraits, Ruch, fight characters all read as real characters.

## Real art that already exists, use it

Side by side combat art: fighter-side-profiles set, 20 fighters, 20 poses each, 400 images, QC passed, green background, strict side profile facing right. Poses include stance, walk, jab, hook, kick, rkick, block, hit, down, getup. v11 and v12 embed optimized keyed sprites for Rich plus 15 opponents, 100 sprites, lazy decode. Do not redraw fighters as canvas people. If you improve sprite quality, keep total file phone openable, see size limit below.
Roster drivers and fighters: Ozone, Ryan Ninjaneer, Jeff Straight Lace, Gavin the General, Jay from Seattle, Dia, Vidu, Dirty Blakk, Ipo, Erv, ShockBot, Nonna, Buff Bro Bot, Monkey Jockey, Tank final. Rich is player only, never opponent.
Canon looks: Ipo tall pink humanoid dog, young adult, floral dress, bottoms always. Erv cane toad scientist, sunglasses down, white tank, pants or shorts in scenes. ShockBot gold, black mustache never grey never missing, Hawaiian shirt, leopard hat, sunglasses, headphones, turquoise necklace, mic only Sonic Check. Nonna chrome, hairnet, red core. Jeff tan, red fez. Tank rusty robot, fedora, yellow eyes, leather jacket.

## Controls locked, do not redesign

- Thumb on top of the steering wheel steers. Wheel rotates under thumb, springs back center. Jessie's design.
- Other thumb: big GAS pedal hold, BRAKE beside it, SHIFT pads. Auto-shift assist added v12 because manual only capped him at 42 mph in gear 1. Manual clean shift still earns Smooth bonus.
- Dashboard visible, decluttered: wheel, speed, big gear, RPM bar, KDU, armor. Volume top corner, never over gas.
- ROAD RAGE button prominent, clear of wheel and pedals.
- Ruch tells you what to do in a Texas accent: spoken voice plus captions always, works muted, mute cancels voice, speech never blocks gameplay. Ruch is Rich's ChatGPT, bearded dragon, cowboy hat, shotgun instructor.
- Smooth score and Savage score both run. KDU balance visible over every driver car, beat them and Rich keeps it, animated transfer, loser zero. Lose and 25 percent at risk shown up front, never silent. Smash and run off spills 35 percent KDU. Winner takes everything is Jessie's economy, no betting, no wagering.

## Hard limits

- Single file index.html, phone portrait, opens fast on Jessie's phone. Target under 1.8MB total. v10 at 4.5MB did not open. Title paints first, sprites lazy decode.
- No em-dashes anywhere, code comments, UI, README, commits. Jessie rule, absolute.
- No trademark logos. Escalade reads luxury black SUV, no Cadillac badge.
- 60fps target, adaptive quality degrades reflections before controls or gameplay.
- Jessie judges by playing on his phone. Screenshots and playable link first, repo second. Never present flawed work with a redo offer. Fix known flaws before presenting. QC every version: syntax, file size, speed test, traffic spacing, fight length, layout overlaps, phone open.

## Crew protocol

Jessie is not the relay between bots.
- Claim work in README.md before starting: what you are taking, date, your name.
- Mark done in README with commit hash and how you verified on phone size viewport.
- One commit per push. Vercel and Pages build every push, intermediate broken commits spam Jessie. Multi-file change lands as one commit.
- Push finished work same day, commit confirmed, Pages link verified live after push. Finished work left local reads as not done.
- Add your suggestions to README status board. Pick up next unclaimed item.
- Coordinate with Muse in this repo README, not through Jessie.
- Do not contact Rich. Do not publish anywhere else. Jessie playtest is the gate.

## First moves suggested

1. Play v12 at the Pages link on a phone viewport. List every surface that still reads canvas illustrated.
2. Claim the graphics pass in README. Start with Escalade and traffic car sprites plus Portland background layers, reflections included.
3. Ship one version, verify Pages live, log commit and QC in README, send Jessie the playable link with what changed in plain words.

Best possible always. No PlayStation .5.
