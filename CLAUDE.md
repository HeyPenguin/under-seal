# Under Seal

Tommy's Honors Issues Project final: an interactive statistics website about the Epstein case and the files the government still keeps sealed. The centerpiece is Jeffrey Epstein's face built out of redaction bars, which you search with a flashlight.

- Live site: https://heypenguin.github.io/under-seal/ (GitHub Pages, deployed from `main`, root folder)
- The teacher approved a website for this project, and the link has already been submitted. Treat `main` as live: anything pushed shows up on the submitted link within a minute or two.

## Files

- `index.html` is the whole site. Its HTML, CSS and JavaScript are in one file and there is no build step.
- External resources: Google Fonts (Stardos Stencil, Special Elite, Source Serif 4) and Matter.js 0.19.0 from cdnjs. If Matter.js is blocked (school networks), The Pile falls back to a still heap with the same page counts.
- The face data is baked into the `FACE` constant (see Data). The original photo and the baking scripts are not in this repo.

## How the site flows

0. **The opening.** A black screen "retrieves the case file": a page counter runs to about 6,000,000, the released and withheld counts appear, and an Under Seal stamp lands. The visitor picks "Enter with sound" or "Enter in silence", and the screen opens onto the vault. A returning visitor sees "You came back. The file is still sealed."
1. **The Vault.** A steel door labeled "Under Seal". You spin it two full turns, or press Enter, while the years 2005, 2008, 2019 and 2025 click past on the dial. The bolts pull back, the door swings open, and the camera pushes through the doorway into the dark.
2. **The Dark Room.** In dim fluorescent light, about 1,500 redaction bars rain down and assemble into the face. The eyes open red, then the lights cut out and you search the page with a flashlight.
   - Red-outlined bars open the 24 sourced facts. Each one rips off the page and falls with paper bits.
   - Every released bar belongs to its nearest fact. Unsealing a fact burns those bars away as dust, for good. At 24 of 24 only the withheld bars (about 42%) are left, and the room says so.
   - Solid black bars are withheld pages (about 42%). Clicking one stamps WITHHELD, jolts the nearby bars and sends a shockwave through the image.
   - The face is a 3D relief. `depthAt` is its height map (dome, brow, eye sockets, nose, cheekbones, lips, chin), every bar sits at its depth, and `off3` turns the head in perspective toward the light. `drawBlocks` paints shadows, side faces and tops from far to near. It flattens for the intro and the burn (`fz`), and reduced motion keeps it flat.
   - The eyes (`drawEye`) are drawn realistically on purpose, against the pixel face: bloodshot whites, red irises, pupils that tighten under the flashlight. They follow the light and glow in the dark. The bars over each eye are left out (`inEye`) so the relief has real sockets, and `eyesFace` paints the eyeballs set back inside them, before the nearer blocks.
   - Tears well up under an eye, run down the relief and drip off the jaw (`spawnTear`, `stepTear`, `bead`).
   - The blackout (`startSeq`, in `frame`): the flashlight dies, then the room lights flash three times about two seconds apart, with the face eyes-shut, then closer, then filling the screen. Class mode gives one flash, "scares off" gives none, and with a presenter window open it only fires from the "Flash now" button. Flash safety rule for this site: never more than three flashes in a second, and never a flash to or from red (WCAG 2.3.1).
   - It escalates with the unsealed count (`stage` in `haunt`): breathing from 6 facts, a faster head and creep from 12, more speech from 18. Holding the beam on the eyes for about 2.6 seconds makes it lunge and cuts the light for a second. The drone drops out before each of these (`Sound.hush`).
   - The face behaves like it is alive:
     - It turns its head toward your light.
     - It creeps closer while you look away.
     - Black ink tears run from its eyes.
     - The mouth slowly opens in a silent scream when your light is elsewhere, and snaps shut when you shine on it.
     - Your light leaves a pale afterimage of the bars.
     - Glowing eyes, a heartbeat, a scan beam, live redactions and whispers in a low synthetic voice (the mouth moves when it talks).
   - If the mouse heads for the browser tabs, the eyes flare and it says "Leaving already?".
   - Scrolling down sets the page on fire from the bottom (flames, sparks, heat haze), and ash drifts down onto the next room.
   - **The reading room** follows the Dark Room: a lit, silent room where nothing moves. It lists the facts unsealed so far in plain text with their sources (the rest as black bars) and explains how the site's numbers are counted. The red eyes never open here.
3. **The Evidence Wall.** Six case folders hang from the Exhibit A portrait on red strings with rope physics. You can drag and throw the folders, and clicking one opens a panel with facts, a chart and extra sources. Exhibit A's red eyes follow you.
   - **The Docket** comes next: a pinned timeline that scrolls sideways through 16 dated entries from 1985 to December 2026. Each card is filed as it arrives, a split-flap board shows its date, and the two House votes are seated one dot per vote. Every sentence restates a fact from `FACTS`, `EXTRA` or the government table. Under 900px wide, or with reduced motion, it is a plain vertical list.
   - **Your turn** follows the Docket: a page of 12 of the site's facts and a marker. The visitor blacks out 5 lines (about 42%, the withheld share), the page is stamped Withheld, and "Lift the bars" restores it. It can be skipped.
4. **The Pile.** Matter.js paper sheets fill a bin. Desktop: each sheet is 20,000 pages, with 175 white (released) and 125 black (withheld). Phones: 50,000 pages per sheet, with 70 white and 50 black. You can grab, throw, tap to scatter or shake the sheets, and on phones they slide with tilt.
5. **Into the Light.** Black tape falls away and 1,000 lights (one per victim, as counted by the DOJ and FBI) rise. They gather toward the cursor, and when you hold still they form "1,000+".
   - Below the lights: solutions by others (5, linked), "My solutions" (3), "Insanely impossible, but solutions" (3), what each part of government did, and a "Find your representative" link. Tommy approved the wording of his solutions.
   - Solutions by others sit in sealed envelopes. Holding the wax seal (or two taps, or Enter) opens one and stamps its status. The status words come from each item's own small print.
   - The government rows are the original table's rows, re-sorted by script under three pillars: makes the laws, enforces the laws, interprets the laws. The table stays in the HTML as the source and the fallback.
6. **Sources and help.** National Human Trafficking Hotline, RAINN, 911, the numbered source list and the credits. Then a typed receipt of the visit (facts unsealed, folders opened, time inside) that can be saved as an image. At the very bottom a small vault door swings shut on "About 2,500,000 pages are still inside", with a "Start over" button.

## Design

- **Concept.** A sealed case file. Black bars mean withheld and clear bars mean released, and that split uses the real share: 2.5M of 6M pages, about 42%.
- **Palette.**

  | Name | Value |
  |---|---|
  | void | `#070707` |
  | paper | `#e8e1d3` |
  | ash | `#8a857c` |
  | red | `#b3121b` |
  | hot red | `#e0202b` |
  | day | `#f6f3ec` |
  | ink | `#1d1a17` |
  | cork wall | warm browns `#33251a` to `#20160e` |

- **Type.** Stardos Stencil for display, Special Elite for typewriter UI, Source Serif 4 for body text. Labels are sentence case, never all-caps labels.
- **Motion.** Most motion answers what the person does. The big moments are choreographed: the vault push, the face assembling, the burn and the "1,000+" ending.
  - Flashes never strobe: at most one or two in a second.
  - Every loop pauses off screen (IntersectionObserver) or when at rest.
- **Reduced motion.** The site skips the intro, shader, burn, ash and creepy behaviors. The pile is a still heap and the lights are static.
- **Shader.** WebGL post-pass on the Dark Room (`GLPost`): barrel lens, chromatic aberration, bloom, heat haze above the fire, shockwave ripples, glitch bands, fog in the flashlight beam, film grain. If WebGL is missing it falls back to plain 2D.
- **Sound.** Everything is synthesized live with Web Audio: drone, clacks, heartbeat, crackle, whoosh, hum and so on. The voice uses `speechSynthesis` at pitch 0.1 and rate 0.72, and it is primed on the vault gesture so iOS allows it. M toggles sound and L toggles the room lights.
- **Tilt.** Phones only. A "Tilt your phone to search" button appears after the intro, and there is also a Tilt toggle in the control bar.
  - On iOS it asks for motion permission. If permission is blocked, the button says so.
  - With tilt on, the flashlight follows the phone like a marble and the pile's gravity follows real down. You can also scroll over the face.

## Code map (inside `<script>` in index.html)

`FACE`, `PAGES`, `FACTS` (24), `FOLDERS`, `EXTRA`, `WHISPERS` → helpers (`rng`, `shuffle`, `vnoise`) → `Mem` → `Sound` → `Voice` → `Tilt` → `makeGrid` → `Card`, `Stamp`, `Whisper` → `GLPost` → `Face` → `Portrait` → `Wall` → `CHARTS`, `Panel` → `sealHead`, `decode` → `Skim` → `Docket` → `Marker` → `Pile` → `Light` → `Ash` → `Ctrl` → `Pre` → rooms and `onScroll` → exit intent → `Vault` → keys → envelopes → branches → receipt → closing door → loupe → watching eyes → print brief → `Stage` → `IntersectionObserver` → `rebuild()`.

Version 4 notes:

- Headings with `data-decode` start as black bars (`sealHead`) that peel off word by word (`decode`).
- `Skim`: on desktop, text scrolled past faster than about 4,500px a second is redacted until the visitor holds still.
- `Mem` keeps the unsealed facts and a visit count in `localStorage` under `underseal`. Adding `?fresh` to the address ignores and never writes it: use that when presenting.
- Stage tools: C toggles class mode (larger text), S turns the scares off, and P opens the presenter view, a second window with notes, a timer and buttons that drive the site through `postMessage`. The presenter notes are the `ROOMS` list in the first `<script>`; edit them there. `?class` starts in class mode.
- Also new: a loupe on the Evidence Wall that reads each folder's sources, one lights-snap per visit in the Dark Room, red eyes that open at the edge of the later rooms, a tab icon that becomes an eye while the tab is hidden, a "days since the deadline" line on the Docket's last card (30 days after Nov 19, 2025), haptics on Android, and a print stylesheet that prints a plain case brief.
- The same eyes appear outside the Dark Room through the shared `paintEye` and `paintPair` helpers: in the vault doorway as the door swings open, on Exhibit A, at the edge of later rooms, and behind the closing door at the end.
- The Docket draws a dashed stretch labelled "N years later" wherever two entries are two or more years apart, longer for a longer gap.
- The Pile opens with one page alone in the bin (`pileIntro`), which shrinks to the size of a sheet before the sheets fall.
- The Money folder also counts its totals out as coins (`Coins`): one coin per $1M, in three stacks, from the same numbers as the bars.
- Presenting: the screen is kept awake (`stayAwake`), and K calms everything at once (sound off, scares off, lights on).
- `preview.jpg` is the link preview image named in the Open Graph tags. Regenerate it if the vault's look changes.
- `?debug` exposes `window.__us = { Face, MODE }` for tests only, for example `__us.Face.flashNow()`.
- No GSAP or Lenis. Everything new is vanilla, so a blocked CDN cannot break it.

## Data

- `PAGES = { released: 3.5, withheld: 2.5 }` in millions. Source: the DOJ court filing of July 2, 2026, reported by USA Today.
- `FACE` holds:
  - `d48`: 48×60 darkness digits 0–9 (desktop)
  - `d32`: 32×40 (phones)
  - `eyes`: `[[0.4005, 0.4472], [0.5987, 0.4466]]`
  - `mouth`: `[0.49, 0.735]`

  All positions are fractions of the grid. The face was built from the 2017 New York State Sex Offender Registry photo using a GrabCut mask, high-pass detail plus a silhouette edge, and power-mean pooling.

## Content rules (keep these)

- Every number on the site has a linked source in `FACTS` or `EXTRA`. Don't add a number without one.
- No graphic detail. Name people only for their documented role, and survivors only if they're already public.
- Keep it politically neutral.
- Facts are current as of December 13, 2026. Update the footer date whenever facts change.

## Testing checklist

- Timed effects are hard to catch in headless screenshots. With WebGL disabled the Dark Room canvas is 2D, so a test can read its pixels each frame and measure when the screen is lit. That is how the blackout (three flashes about 0.17 seconds long, two seconds apart, one in class mode) and the one-second light cut were checked.
- Load the page with `?fresh`, click "Enter in silence" (`#preq`) and then `#enter`. Headless Chromium only advances CSS transitions when a frame is drawn, so take a screenshot before judging one.
- Use Playwright at 390×844 (touch, dpr 2), 768×1024, 1366×768 and 1440×900. Also run with reduced motion, with WebGL disabled (`--disable-webgl`), and with cdnjs blocked.
- For headless WebGL, launch with `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`. Ignore "GPU stall due to ReadPixels" warnings: they come from taking screenshots.
- To test tilt, stub `DeviceOrientationEvent.requestPermission = () => Promise.resolve('granted')`, then dispatch `deviceorientation` events. Headless Chromium denies the real permission.
- Pass when there are no console errors, no sideways scroll (scrollWidth equals the viewport width) and these all work:
  - vault spin and Enter
  - intro assembly
  - opening a fact and stamping a withheld bar
  - burn and ash
  - folder drag and the panels
  - pile counts 3,500,000 / 2,500,000
  - lights reaching 1,000 and forming "1,000+"
  - the Docket filing all 16 cards, and an envelope opening by hold and by keyboard

## What's left

- [ ] Recheck the Epstein Files Transparency Act II. It was awaiting the president as of Dec 11, 2026. If it's signed, update the solutions list, the government table and the `EXTRA.f` note.
- [ ] Waiting on Tommy: a clip of Epstein's own voice from the February 2010 deposition (his answer asserting his rights, not the question), from the DOJ release, for the 18-fact moment. Not a cloned voice.
- [ ] Not built yet from the version 4 plan: smooth inertial scrolling, sources as evidence tags, and a room-by-room soundtrack.
- [ ] Ideas Tommy hasn't approved yet:
  - sound that pans left and right with the face
  - something crawling in the pile
  - red strings that pulse like veins
  - tilt for the wall and the lights
  - a closing quiz
- [ ] Optional: add Open Graph and Twitter meta tags with a preview image now that the address is final.
- Known limits:
  - The voice depends on the voices installed on each device.
  - iOS needs a tap before speech and motion work. Both are handled by the Enter gesture and the tilt button.
  - The 2D fallback is chosen once at load. If WebGL is lost mid-visit, the shader restores itself when the browser restores the context.
- A private Claude artifact copy named "Under Seal" also exists. It is not the live site.
