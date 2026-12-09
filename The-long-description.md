# Engine Flames: the long description

The front page is kept short. This is what it said in full until 2026-10-12, when it was cut down: what the mod
does at length, what is good to know, and what was tried on each system. Nothing was lost in the cutting.

A rocket engine's exhaust as burning gas: a blinding white-hot jet that leaves the nozzle, is stirred by the
air, widens, cools out through yellow into orange tongues, strikes the ground and runs out over it. Worked
out bit by bit and drawn as a true volume by the particle engine of
[Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions), in whose air it burns.

![Six flames: lift-off by day and by night, kerosene, hydrogen, thin air, a vacuum](img/engine-flames.jpg)

For Kerbal Space Program 1.12.x. Needs [Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) 0.8 or
later and [Keystone](https://github.com/IshiakiZ/ksp-keystone) 0.11 or later. Each is a separate download, and this mod does
nothing without both: [Volumetric Explosions](https://spacedock.info/mod/4669/Volumetric%20Explosions) and
[Keystone](https://spacedock.info/mod/4665/Keystone) on SpaceDock. It works beside the Waterfall mod
or without it: while one of its flames burns for an engine, the flame the game or Waterfall draws for that
engine is hidden, and the game's smoke is left, coming out where this flame ends (since 0.8.1).

**It works wherever Volumetric Explosions draws a volume**: on the game's OpenGL (a Mac, Linux), and on
Windows (Direct3D) with that mod's shaders built for Direct3D. Where it cannot, the mod says so in its
settings and leaves the game's flames as they are.

**Beside Volumetric Explosions 0.13's simulated air.** From 0.13, on Windows with Direct3D 11, Volumetric
Explosions works out its fire and smoke as moving air (its setting `simulated_air`): the engines' smoke with
Rocket Smoke, and the fire and smoke of blasts. The engines' flames are not its. This mod's are still drawn by
its particle engine, as before; while any of them burns, the simulated air draws no engine flame or engine
light of its own, so that nothing is drawn twice.

## What it does

* **Bright, as a rocket's flame is** (0.3.0). A kerosene or solid-fuel engine's jet is a solid body of
  white-hot gas, several times as bright as white paper in the sun, that burns out the picture and glows:
  white for more than half its length, then yellow, and ending in ragged orange tongues. (The first flames
  made this way were thin and orange beside the game's own; in the words of the one who asked for this,
  the game's are "super bright and powerful", and these are now as bright.)
* **Worked out, not drawn.** A flame is some thirteen hundred bits of gas for each nozzle, each moved,
  widened, stirred and cooled frame by frame, and all of them drawn as one lit volume. Its reach, its
  flicker and the way it meets the ground are what the gas did.
* **Fire, not a glow.** A thin yellow and orange sheath where the jet meets the air, torn more the further
  down it; streaks that flow down it; tongues with gaps between them at its far end.
* **What burns shows.** Kerosene and solid fuel blinding; hydrogen a clear pale veil with shock diamonds
  standing in it, in the jet of every nozzle; the small upper-stage engines a clean white-to-pink flame;
  a nuclear engine a faint red.
* **The air shapes it.** A narrow column at the pad; wider and clearer as the air thins; in a vacuum the
  gas fans out from the nozzle's lip and what shows is a bright clear lobe. It changes all the way up.
* **It strikes the ground.** The flame of a rocket on its pad is turned by the pad and runs out over it
  as a sheet of fire; it does the same on a building, the ground or another craft.
* **It stays on its nozzle.** The air it burns in goes along with the ship, so the flame is as steady at
  nine hundred metres a second as on the pad, and is swept back when the ship flies aslant.
* **RCS puffs** (0.6.0). An RCS thruster's gas glows with nothing: what films of real ones show is the gas catching the
  sun. So each thruster that fires gets a jet that is lit as that is: a bright cone seen towards the sun, with a flash as
  each pulse begins; faint wisps side on; fainter still with the sun behind the camera; nothing in a planet's shadow. A
  Vernor (fuel and oxidiser) glows faintly salmon at its nozzle as well; in air the jet is a short whitish puff. In place of
  the game's white jets and Waterfall's plumes, which are drawn as bright at night as by day.
* **A cluster burns as one** (0.8.0). Engines side by side, burning the same fuel and pointing the same way, run
  their jets together into one flame as long as one jet as wide as all their mouths, as a Falcon 9's nine do at
  lift-off; boosters set further apart keep flames of their own.
* **The game's smoke where the flame ends** (0.8.1). A real rocket's exhaust is clear while it burns and shows as
  smoke once it has cooled: a Falcon 9's trail begins at the tips of its flame. The game makes an engine's smoke at
  its nozzle, for its own flame of a few metres, and behind this one it poured out through the fire. So while one of
  these flames burns, the game's smoke for its engine is moved down the jet to eight tenths of the flame's length,
  or short of the ground or the pad where the jet meets them first, and put back when the flame goes out. Where
  [Rocket Smoke](https://github.com/IshiakiZ/ksp-rocket-smoke) draws the smoke, the game's is hidden and nothing changes.

![The same craft at the same place, before and with Engine Flames](img/engine-flames-beside.jpg)

*Each pair is one craft at one place, each picture taken in a scene loaded afresh, with the camera's
exposure held still. "Before" is this install as it was: the game's own flames on the solid boosters and
the Waterfall mod's on the liquid engines. The smoke in all of them is the game's, coming out at the nozzle:
they were taken before 0.8.0 ran a cluster's jets together and 0.8.1 moved the game's smoke to where this
mod's flame ends.*

## Install

Install [Keystone](https://github.com/IshiakiZ/ksp-keystone) and [Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions) first: each is a download
of its own, and its folder goes into your KSP `GameData`. Then copy the `EngineFlames` folder from this mod's download
into `GameData` beside them.

## Settings

In the Keystone window (the keystone button on the game's toolbar, or Option-K on a Mac, Alt-K elsewhere). With Keystone
0.11.0 the page has a Simple view (the settings most worth knowing) and an Advanced one (every setting): the fine details
marked *Advanced* (0.7.0) are in the Advanced view only, and with an older Keystone on the page with the rest. Each as
installed is the flame as it was before them.

| Setting | Installed as | |
| --- | --- | --- |
| Engine flames | on | off: the flames the game (or Waterfall) draws |
| How bright | 1 | |
| How long | 1 | |
| How wide | 1 | a nozzle's width is measured from the engine's model; this corrects it |
| Flame at the least throttle *Advanced* | 0.3 | how long a flame is with its engine throttled right down, against its length at full throttle: 1, as long whatever the throttle |
| How unevenly the gas comes out *Advanced* | 1 | in pulses and lumps (with Volumetric Explosions 0.6.4 or later): 0, perfectly even. Filmed at 3: the flame's length changes from moment to moment and its far end gathers into big lumps of fire |
| How far the jet wavers *Advanced* | 0.05 | how far aside the whole jet wavers, against how far it goes on |
| Engines start and stop as real ones do | on | a flame builds over a second as its engine lights, falls back as it stops, flickers as the tanks run dry. Off: it comes and goes at once |
| How long they take to start and stop *Advanced* | 1 | 1: about a second to build; 3, three |
| A kerosene engine's green igniter flash *Advanced* | on | the first half second of a kerosene engine's light (with Volumetric Explosions 0.8.0 or later) |
| Vacuum engines' bells glow with heat | on | through a long burn a vacuum engine's bell glows dull red, then orange, and cools after it |
| How fast the bells heat and cool *Advanced* | 1 | |
| Flames light what is round them | on | a running engine lights the craft and the ground; left to Natural Light or Engine Lighting where installed |
| How strongly *Advanced* | 1 | how strongly the flames light the craft and the ground (this mod's own light, not Natural Light's or Engine Lighting's) |
| RCS puffs | on | off: the game's (or Waterfall's) RCS jets |
| Hide the game's own flames | on | off: both are drawn, and the game's smoke stays at the nozzle |

## Good to know

* **It moves as fire does, with Volumetric Explosions 0.6.4 or later.** With an older one the flame keeps its line
  when the ship turns, like a rod, and nothing in it is seen to stream (as the mod's owner found, by playing). Since
  0.6.4 the gas slows along the jet as a real one does, so the flame's far end trails when the ship turns and its
  nozzle swings away; it comes out uneven from one moment to the next; and what is in it streams. Looked at so far
  on the stand in a turn, at lift-off and in a climb (kerosene by day), and each kind of flame once in a film.
* Rocket engines and jets' afterburners. Dry jets, ion engines and engines that burn something it does not
  know keep the flames they had.
* The game has one fuel for every liquid engine. Which real fuel each of the game's engines is taken as
  burning is the mod's own choice, by the engine each was modelled on; a config can say otherwise for any
  part, and say it for other mods' engines. See [flames for other engines](Other-engines).
* Shock diamonds are drawn where they would stand in a hydrogen or methane flame, in up to eight of a
  ship's jets; they do not come of the gas itself. A kerosene or solid-fuel flame is too bright for any to
  show.
* How bright a flame is to the eye also depends on the camera: where [Natural Light](https://github.com/IshiakiZ/ksp-natural-light)
  is installed its exposure closes a little for a flame by day and a good deal by night, as a real camera's does.
* It lights the craft and the ground round a running engine (since 0.5.0, "Flames light what is round them"), more
  strongly as the daylight goes; where [Natural Light](https://github.com/IshiakiZ/ksp-natural-light) or the Engine Lighting mod is
  installed, they light it instead. [Rocket Smoke](https://github.com/IshiakiZ/ksp-rocket-smoke) is made to go with it: where
  Volumetric Explosions draws that smoke as particles, this flame lights it; in the simulated air, the air's own
  flame at the nozzles lights it, which it does not draw.
* It costs less than the flames it hides, where it was measured. A Kerbal X (seven engines) left the pad
  at 35 to 38 frames a second with the game's and Waterfall's flames and at 40 with these, and climbed at 40
  to 42 and at 44 to 46 (two flights each way, on an Apple M5 Pro at 1280 by 720, with Scatterer, EVE, TUFX,
  Natural Light, Natural Weather and Rocket Smoke). That was 0.3.0, with Rocket Smoke's smoke drawn as
  particles. Beside Volumetric Explosions 0.13's simulated air they cost a little more than the game's own
  flames: a Kerbal X left the pad at 74 frames a second with them and 91 with the game's in its first 4 s, and at
  44 and 46 at 12 to 16 s (0.8.1, Windows, an RTX 4080 SUPER at 1280 by 720, `high`).
* Made on 2026-10-09, made bright on 2026-10-10, and looked at in pictures and frame by frame: on a test
  stand from the pad to a vacuum (a Mainsail, a Swivel, a Kickback, a Vector, a Mammoth, a Poodle, a Spark,
  a Nerv), at lift-off by day and night, and on a climb.
* Made and tried on a Mac up to 0.6.0, and on Windows alone since 0.7.0 (see below).

## Where it works

| System | |
| --- | --- |
| Mac | Made and tried here up to 0.6.0 (KSP 1.12.5, OpenGL); not run here since. |
| Windows | Tried on Windows 11 (KSP 1.12.5, Direct3D 11), with Volumetric Explosions' shaders built for Direct3D: Kerbal X from the pad to thin air, its flames drawn into the explosions' volume ("1 flame is burning" on its page) and widening into a soft plume high up. Then at night (the sun 23 degrees down): Kerbal X's flames a bright plume climbing into the dark, 72 frames a second at lift-off (the game's cap not lifted); and solid boosters at night (Kerbal 1-5's two Hammers): two orange flames climbing on their trail, 102 frames a second. All of that was 0.2.0. Then 0.3.0's bright flames (2026-10-11, by day, with Volumetric Explosions 0.6.3 and its shaders built for Direct3D again that day): Kerbal X from the pad, filmed from 75 m: at ignition a white flame under the rocket and a ring of orange fire on the pad's grate; as it left, a flame longer than the rocket, white at the nozzles and yellow to orange behind, with a glow round it, and the pad lit white by it; followed up to 700 m, white at the nozzles and running into its brown smoke. Kerbal 1-5's two solid boosters: a flame each, as bright. Both launches looked the same filmed on OpenGL on the same computer (the game started with `-force-glcore`); the first was seen again with TUFX taken out (less glow round the flame), and on the release builds. Shock diamonds could not be made out from that far. Not looked at there: 0.3.0 at night, Waterfall. Since 0.7.0 made and tried here alone (KSP 1.12.5, Direct3D 11, an NVIDIA RTX 4080 SUPER): 0.8.0's cluster flames; 0.8.1's smoke at the flame's end, filmed on the test stand and on the pad with Rocket Smoke off (2026-11-22); and its flames beside Volumetric Explosions 0.13's simulated air in that mod's test flights, launches by day and by night. |
| Linux | **Never run.** It uses the same OpenGL shader as the Mac. |

More: [how it works](How-it-works).
