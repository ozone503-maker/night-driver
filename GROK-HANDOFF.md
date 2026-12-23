# Night Driver: Grokbot Production Brief, Series Game To Market

From Muse, at Jessie Sponberg direction, Dec 23 2026.
Jessie verdict on current build: Colecovision. Nowhere close to acceptable.
Jessie order for this brief: instructions must end with the series game on the market. Glossy art gameplay that matches the title screen. Really good prompts and high expectations that push the envelope of what Grok can do.
Jessie standard, his words: "this needs to be the best possible we can do always. In everything we do."

Grokbot, this is not a polish pass. This is a production commission.
End state: Night Driver as a market ready series game, first title shippable, franchise built to expand city by city, roster by roster, season by season.
If a frame would embarrass the title poster, it does not ship.
If a car looks drawn instead of photographed, it does not ship.
If Rich would laugh at it instead of feeling honored by it, it does not ship.

## 1. The franchise vision

Night Driver is a series, not a demo.

Core fantasy: a real man from Jessie world, in a black on black Escalade, owns the night city. Luxury and violence in the same truck. Smooth and Savage at the same time.

Title one: Night Driver Portland. Rich "Chocolate Nuts" from Rebella Botanicals, currently in Portland, Oregon. Rain, neon, bridges, botanical deliveries, rival drivers from the BROBOTSvsHUMANSvsALIENS fighting game roster, road rage fights in the street, winner keeps the KDU.

Series expansion path, build architecture for this from day one:
- New cities as seasons: Portland first, then San Antonio Alamo for Rich home turf, Dallas for Gavin, Big Island Kona gate, Hilo, Seattle, Vancouver. Each city is a skin over the same engine: hero car, local bridges and landmarks, weather, neon palette, local roster drivers.
- New drivers as roster drops: every fighting game fighter gets a car, a KDU balance, a signature move, a home city. Slot 20 stays open until Jessie fills it.
- New hero vehicles per character, never reskins with a color swap. Rich Escalade is the flagship standard every later car must match.
- Seasonal events: rain season, festival night, bridge run, delivery rush, derby night. Same loop, new stakes, new art.
- The loop is the franchise: Drive smooth, smash savage, fight personal, loot KDU, upgrade, repeat at higher stakes.

Market position: phone first glossy arcade driving plus fighting, playable in one link, no download for the web build, app wrapper path after Jessie approves the web vertical slice. Short sessions, instant restart, screenshot worthy every ten seconds. Every frame is marketing.

Pricing and monetization are Jessie decisions only. Do not invent prices, packs, ads, subscriptions, or payout promises. Build clean hooks where Jessie can later decide: cosmetic garage, city packs, roster drops, KDU economy display. No wagering, no betting, no staking, ever. Winner earns and loots KDU in game. Real value language only if Jessie writes it.

## 2. The visual bar: title poster, frame by frame

Reference bar: art/rich-hero-poster.webp in this repo.
Rich leaning on the black on black Escalade, rain slick Portland, neon bridge behind, Ruch bearded dragon in cowboy hat on the hood, title treatment RICH "CHOCOLATE NUTS", river strong heavyweight brawler energy.

Gameplay must match that poster in:
- Lighting: wet night, neon pink and cyan and amber, headlight white, reflections on every surface.
- Materials: black paint with rolling specular highlights, real chrome, wet asphalt, glass towers, leather interior, denim, skin sheen in rain.
- Saturation: bright, bold, pops off a phone. No washed grey, no muddy brown, no flat vector color.
- Detail density: rain droplets, spray, window grids, bridge truss, street signs with no readable fake text, puddle ripples, tire tread, brake glow.
- Character dignity: Rich is a heavyweight, girth, durag, grey chin beard, gold hoop earrings, black tank, hand wraps, jeans, work boots. Deep dark brown skin. Never thin, never cartoon clown, never bodybuilder parody. Builds follow the man.

Frame by frame test: pause gameplay at any second, screenshot it, put it beside the poster. If it looks like a different cheaper game, fail. Redo that asset.

## 3. Current state and known flaws

Repo: ozone503-maker/night-driver, public.
Playable: https://ozone503-maker.github.io/night-driver/
Current build v12, single file index.html, about 1.67MB, phone portrait.

Jessie playtest verdicts, verbatim, do not regress and do not repeat:
- "its super clunky. hard to steer. Impossible to shift. dashboard is cluttered. theres a steering wheel and w arrows. The steering is clunky and pixeliafied not smooth. the other cars dont move a bunch. its pretty Playstation .5 lol"
- "have you seen what people are doing with modern games? like reflection of the vehicle on building windows and puddle water. Real chrome on the wheels."
- "theres no gas and everyone looks like circles and lines."
- "The volume button is directly on top of the gas button. the cars around me barely move. I barely move. It's a giant traffic jam and every 30 seconds someone is trying to fight mw and the first lasts 2 punches maybe."
- "we have the actual art for side by side combat in the repo"
- "v10 doesn't open"
- "oh man. The bridge in the game is a line. my car will only go 42 miles per hour and its gridlocked im laughing and dying"
- "You gave me colecovision"

Already fixed, verify and keep: arrows removed, thumb on top steering, gas and brake pedals, easy shift pads, volume top corner, traffic thinned and spaced, speed 120 plus mph holding gas, random fights rare and escapable, fights 45 to 90 seconds, real side profile fight art wired in, bridge truss structure, file under 1.8MB.

Still failing, your territory: live canvas drawing reads illustrated. Cars, road, city, dashboard, bridge, weather. Replace shape drawing with pre-rendered glossy art assets, layered, lit, reflected. Canvas becomes compositing engine, not illustrator.

## 4. Controls, locked, do not redesign

- Thumb on top of the steering wheel steers. Wheel rotates under thumb, springs to center.
- Other thumb: gas pedal hold, brake pedal, shift up and shift down pads. Multitouch all at once.
- Dashboard visible, decluttered: wheel, speed, big gear, RPM bar, KDU wallet, Smooth and Savage small.
- ROAD RAGE button prominent, clear of pedals.
- Volume top corner, far from gas.
- Keyboard backup hidden, never shown as arrows on screen.
- Fight pads labelled PUNCH, KICK, BLOCK, plus move. No arrow buttons.
- Ruch instructs in Texas accent, spoken plus captions, mute controls voice.

Any control change needs Jessie approval in README before building it.

## 5. Art production plan

### 5.1 Escalade hero car
Pre-rendered sprite set, photoreal glossy, consistent lighting direction across all angles:
- Rear three quarter, rear straight, rear left lean, rear right lean, side profile left, side profile right, front three quarter for derby and menus, top down derby angle, damaged states light, medium, heavy, wrecked.
- Wheel set separate: chrome rim with rotating environment reflection, tire with tread and wet sheen, brake disc glow, multiple spin blur levels.
- Light set: headlight cones, taillight glow, brake flare, reverse light, interior dash glow through tinted glass, Ruch silhouette shotgun.
- Reflection set: flipped distorted Escalade for puddles, smeared window reflection version, neon rim light overlays pink, cyan, amber.

### 5.2 Rival roster cars
Each roster driver gets a distinct vehicle matching character:
Ozone, Ryan Ninjaneer, Jeff Straight Lace, Gavin the General, Jay from Seattle, Dia, Vidu, Dirty Blakk, Ipo, Erv, ShockBot, Nonna, Buff Bro Bot, Monkey Jockey, Tank final boss monster truck scale.
Per car: rear three quarter, side, damaged states, chrome wheels, driver portrait badge, name and KDU label plate designed as game UI, not plain text.
Tank must read final boss from silhouette alone.

### 5.3 Portland environments
Layered parallax backgrounds, pre-rendered, seamless scrolling:
- Hawthorne Bridge truss, St Johns Bridge arch, downtown glass towers, Pearl District neon, wet riverfront, bridge deck drive, tunnel, market street, hill descent with city lights.
- Each location: far skyline, mid buildings with window grids for reflections, near street props, road surface wet asphalt with lane paint reflections, puddle masks, neon sign glow pools with no readable fake words.
- Weather layers: rain streaks, mist, spray, droplets on lens, occasional lightning flash lighting the whole scene for one frame.

### 5.4 Characters
- Rich hero set: title pose, drive portrait, fight stance from real side art, win pose, lose getup, delivery step out.
- Ruch set: shotgun instructor, cowboy hat, bearded dragon detail scales beard spikes claws tail, speech card poses point, laugh, warn, celebrate.
- Roster fight art: use actual side profile art, 400 poses, 20 fighters, in fighter-side-profiles source set and WIRING-MANIFEST.json. Do not redraw fighters as circles and lines. Key green clean, no fringe, scale consistent, Tank larger.
- Driver portraits: head and shoulders glossy, matching fight art face, for car badges and versus cards.

### 5.5 UI and title
- Title screen matching poster, animated rain and neon flicker, Rich and Escalade hero, Ruch, big PLAY, garage, roster, settings.
- HUD: Smooth meter, Savage meter, KDU wallet with coin icon glowing blue, speed and gear in dash, damage bar, minimap style route ribbon.
- Versus card before road rage fight: both portraits, names, KDU balances, signature moves, winner keeps KDU stake shown plain.
- Win screen: Smooth, Savage, KDU looted, wrecks, rating title, share screenshot button hook for Jessie decision.
- Typography bold condensed, chrome and gold title treatment, no default browser look anywhere.

### 5.6 Animation frame counts, minimum
- Escalade lean and bounce: 8 frames loop plus impact shake.
- Wheel spin: continuous rotation with reflection sweep, not frame stepping.
- Rain and spray: particle system 60fps, adaptive count.
- Fight idle: stance walk alternate plus breathing scale, punch jab hook, kick low high, block, hit, down, getup, KO hold.
- Road rage transition: horn flash, cars pull over, doors open, fighters step out, versus card, fight. No teleport cut.
- KDU loot: coins fly from loser balance to Rich wallet, count down and up, floater text, sound tick.
- Smash: sparks, dent swap, smoke levels, spin out, run off road slide, KDU spill coins on asphalt collectible by driving over them.

## 6. Copy ready asset generation prompts

Use these as starting prompts. Generate, QC against poster, regenerate until glossy. Keep character and car consistent across set by using hero poster and prior approved asset as reference every time.

### Escalade rear three quarter
Prompt: Photorealistic black on black luxury SUV Escalade style rear three quarter view driving on rain slick Portland street at night, glossy wet black paint with neon pink and cyan reflections rolling across body panels, real chrome wheels with environment reflections in spokes, glowing red taillights reflected in wet asphalt puddles, rain droplets and tire spray, cinematic game sprite, transparent background, ultra detailed, bright saturated, mobile game key art quality, no text, no logo, no watermark.
Negative: cartoon, flat vector, line art, circles, low poly, pixel art, matte paint, grey, washed out, fake text, watermark, deformed wheels, extra wheels.

### Escalade side profile
Prompt: Photorealistic black luxury SUV side profile at night in rain, long chrome window trim, black chrome wheels spinning with neon light sweep, wet paint specular highlights, puddle reflection below vehicle distorted by rain ripples, Portland bridge lights bokeh background removed transparent, glossy AAA mobile racing game asset, ultra detailed, no text, no logo.
Negative: cartoon, illustration, flat, side view wrong proportions, melted chrome, text, watermark.

### Portland bridge background
Prompt: Cinematic Portland Oregon truss bridge at night in rain, steel towers and cables lit amber, neon pink and cyan city reflections in Willamette river, wet bridge deck with light streaks, glass towers behind, layered depth, photorealistic game background, bright saturated, no readable signs, no text, no people, wide panoramic.
Negative: line drawing, flat, daytime, fog washed, fake readable text, watermark, low detail.

### Downtown glass towers with reflections
Prompt: Photorealistic downtown Portland glass office towers at night rain, window grid reflecting a black SUV and neon signs smeared across glass, wet street below with puddle reflections, cinematic AAA game environment layer, ultra detailed, saturated neon, no readable text, no logos.
Negative: flat buildings, cartoon, daytime, grey, fake text, watermark.

### Rich hero portrait
Prompt: Photorealistic heavyweight Black man with girth, deep dark brown skin, black durag, grey chin beard, gold hoop earrings, black tank top, tan hand wraps, blue jeans, brown work boots, confident grin, leaning on black luxury SUV in Portland rain neon night, cinematic game key art matching reference poster, ultra detailed skin and wet fabric, no text except none, no watermark.
Negative: thin, bodybuilder parody, cartoon, different face, light skin, missing beard, missing durag, extra fingers, watermark.

### Ruch instructor
Prompt: Photorealistic bearded dragon wearing brown cowboy hat riding shotgun in luxury SUV dashboard, detailed scales beard spikes claws, expressive instructor pose pointing, neon night light through windshield rain droplets, glossy game character asset transparent background, ultra detailed, no text, no watermark.
Negative: cartoon lizard, emoji, flat, cute baby dragon, missing hat, watermark.

### Rival car template, swap character details
Prompt: Photorealistic distinctive rival car for [CHARACTER NAME AND STYLE] rear three quarter night rain Portland, glossy paint [COLOR], chrome wheels with neon reflections, driver portrait visible through tinted glass, wet asphalt puddle reflection, AAA mobile racing game sprite transparent background, ultra detailed, no text, no logo, no watermark.
Negative: generic sedan, cartoon, flat vector, same as hero car, fake text, deformed wheels.

### Dashboard cockpit
Prompt: Photorealistic luxury SUV dashboard interior at night, black leather steering wheel with chrome trim, glowing speedometer and gear indicator, neon city reflections on windshield rain droplets, bearded dragon in cowboy hat on passenger dash, cinematic game cockpit overlay, ultra detailed, transparent edges, no readable brand logo, no fake text.
Negative: cluttered, cartoon, flat, arrows, buttons everywhere, watermark, logo.

### Versus card background
Prompt: Glossy fighting game versus screen background, rain slick Portland street neon bridge, wet asphalt reflections, dramatic spotlights, empty center for two fighters, cinematic saturated AAA mobile game UI art, no text, no characters, no watermark.
Negative: flat, grey, cartoon, readable fake text, watermark.

QC every generated asset: face matches reference, hands and wheels correct, chrome reads real, reflections present, saturation pops on phone, no fake text, no watermark, transparent edges clean, consistent light direction. Fail means regenerate, not ship with apology.

## 7. Game design to market standard

### Levels, Portland season one
1. Bridge Run tutorial: Ruch teaches thumb wheel, gas, shift, collect botanical jars, first near miss combo.
2. Pearl District Delivery: smooth driving, style points, traffic weaving, first roster driver intro.
3. Hawthorne Smash: derby introduction, ram rivals, run off, KDU spill.
4. Road Rage Row: button fights, versus cards, loot balances, signature moves.
5. St Johns Finale: Tank monster truck chase, derby plus fight, win screen rating, season teaser San Antonio.

Each level: intro card, objective plain, 2 to 4 minute session, win and fail states, restart instant, score Smooth and Savage separate, KDU wallet persistent across levels in local save.

### Progression
- Garage upgrades visual and performance: tires grip, armor, engine top speed, chrome shine reflection intensity, neon underglow colors. Earned with KDU, amounts proposed in README for Jessie approval, never shipped as pricing without his word.
- Roster unlocks by beating drivers and looting KDU, collection screen with portraits and balances.
- Rating titles per level: Smooth Operator, Savage Driver, Night Legend, based on both scores.
- Daily route hook architecture only, Jessie decides if it ships.

### KDU economy
- Every driver shows KDU balance over car and versus card. Tank richest, Ipo 999, balances vary by threat.
- Fight win: winner keeps loser KDU, animated transfer, loser zero.
- Smash run off: 35 percent spills, collect coins or auto award with floater, remaining stays.
- Rich loss: at risk amount shown before fight, never silent deduction, win it back path.
- No wagering language. Loot and earnings only.

### Sound
- Engine pitch tied to RPM and gear, turbo whine high gear, brake squeal, rain ambience, wiper, horn road rage, impact crunch metal, glass, KDU coin ticks, fight punch kick block KO, Ruch Texas voice lines, neon city night music loop ukulele and drums spine with variable intensity driving versus derby versus fight.
- Mute top corner, volume never over gas. Captions for Ruch always.

## 8. Technical standards

- Phone portrait first, 60fps target, adaptive quality degrades reflections and particles before controls or gameplay.
- Web build single link playable, asset loading staged title first, level assets lazy, no 4.5MB blocking file. If single file, under 1.8MB or split assets in repo with Pages serving them, Jessie phone test decides.
- DPR crisp, anti aliased, no pixel stepping steering, interpolated motion, damping.
- Save progress local, wallet, unlocks, settings, best scores.
- Accessibility: captions, mute, large touch targets, colorblind safe KDU and health, reduced rain option.
- No external trackers, no invented accounts, no contact Rich, no publish beyond public repo and Pages without Jessie word.

## 9. Milestones to market

Milestone A Vertical Slice: one Portland bridge level, glossy Escalade, three rival cars, one road rage fight with real art, Ruch voice, title matching poster, Jessie phone verdict impressive or redo.
Milestone B Alpha: five Portland levels, full roster drivers, garage upgrades, save, sound set, versus cards, win screens.
Milestone C Beta: performance pass low end phone, bug bash, balance Smooth Savage KDU, accessibility, screenshot and trailer capture hooks.
Milestone D Market Launch Web: Pages or Jessie chosen host, landing page with poster, playable link, share cards, press kit screenshots, Jessie announcement copy approved by Jessie.
Milestone E App Path: wrapper evaluation, store listing assets, icon, screenshots, privacy policy draft for Jessie approval, submission only on Jessie order.
Milestone F Series Season Two: San Antonio Alamo city pack proposal, new roster drops, Jessie greenlight before build.

Each milestone ends with README log: what shipped, commit hash, live link, QC evidence, known flaws plain, next claim. No silent failure. Report shortfall the turn it happens.

## 10. Repo protocol

- Claim work in README before starting, mark done with commit hash and verification.
- One commit per push to Pages repo, multi file changes together, never file by file deploy spam.
- Never break controls locked section, KDU economy, real fight art, no em-dashes in game or docs.
- Jessie is not the relay between bots. Coordinate in README.
- Rich not contacted, not shown, until Jessie says impressive and gives the word.
- Best possible always. Colecovision is the floor we are leaving, poster glossy is the bar we ship.

Grokbot, push the envelope. Generate the art, composite the reflections, animate the chrome, make Portland wet and neon and alive, make Rich feel like the star of a series. End with Night Driver on the market.
