# How it works

## A flame is gas, and the gas is worked out

The first version of this mod drew each flame as a shape: a box along the jet, and a rule that said how
bright the gas was at each place in it. It was a careful shape, with shock diamonds and a torn edge, and it
looked drawn. A real flame looks as it does because of what the gas in it is doing, and no rule about
places has that in it.

So a flame is now burning gas worked out by [Volumetric Explosions](https://github.com/IshiakiZ/ksp-volumetric-explosions)
in its particle engine, the one that made all of that mod's fire and smoke before its 0.13 (see below). Every
frame, each running nozzle puts out some dozens of bits of burning gas.
Each bit:

* leaves the nozzle's mouth along the jet, the ones in the middle of the jet fastest and hottest;
* keeps most of its speed all the way, and is carried off by the air as that goes by;
* widens as it goes, taking in the air beside it;
* is stirred by the air, its edge far more than its middle;
* cools: white-hot for more than half the flame's length, then yellow, and out through orange at its end;
* is turned where it strikes the ground or a building, and runs on along it.

About thirteen hundred of these are alive at once for each nozzle. They are put on a grid of cells, as the particle
engine's smoke and fire are, and the grid is drawn as one lit volume: for every pixel the line of sight is walked
through it and the light of the gas along it is added up. The flame's reach, its flicker, the way it is swept
back when a ship flies aslant and the way it lies on a launch pad are whatever the gas did. (What is laid
down beforehand: the pattern that streaks it and tears its edge, and a clear flame's shock diamonds. See below.)

This mod's own part in it is small. It says which engines are rocket engines, what each burns, where each
nozzle's mouth is and how wide, and how hard the engine is running; and it hides the flames the game had.

From Volumetric Explosions 0.13, on Windows with Direct3D 11, that mod also has a simulated air (its setting
`simulated_air`): fire and smoke worked out as moving air, in windows of cells. It makes the engines' smoke, as
Rocket Smoke says for each nozzle, and the fire and smoke of blasts. It does not make the engines' flames: this
mod's are still bits of gas in the particle engine, in a patch of air beside the windows (see below). While any
of them burns, and for a second after the last, the simulated air draws no engine flame and throws no engine
light of its own, so that nothing is drawn twice; the smoke at the nozzles is still lit by the air's own flame
there, which it does not draw. Where the simulated air does not run (on OpenGL, with `simulated_air` off, or on
a card too slow for it), everything is particles, as before.

## How it is drawn: bright first, then fire

The first flames made this way (0.2.0) were thin: the gas glowed faintly, cooled to orange a quarter of the
way down, and was torn into wisps along its whole length. Set beside the game's own flame, a long white-hot
bar, it looked weak, and the game's was the one that looked like a rocket. Since 0.3.0 (with Volumetric
Explosions 0.6.0) a kerosene or solid-fuel flame is what a real one is to a camera, blinding:

* **A solid white-hot body.** Enough gas, close enough together, that the jet hides what is behind it and
  burns out the picture: several times as bright as white paper in the sun, with the glow round it that the
  game's own picture gives anything that bright. It leaves the nozzle hotter than white-hot and so stays white
  for more than half its length.
* **Brightness goes with heat, steeply.** The white-hot part is ten times as bright as the cooled orange end.
  (Nearly as bright at every heat, as at first, the orange end was cut off to a flat yellow by the picture.)
* **A steady outline.** The bits of gas leave the nozzle's mouth in turn from a list that fills it evenly, not
  by chance, and there are three times as many: the jet's edge is a straight line at the nozzle, not a row of
  bulges that changed every frame.
* **Fire where there would be fire.** A thin cooler sheath, yellow and orange, where the jet meets the air;
  the air tears its edge more and more the further down it, hardly at all at the nozzle; and at its far end
  the flame cools out through yellow into ragged orange tongues with gaps between them.
* **A pattern that flows.** Held in the nozzle's frame (the gas's own, going a hundred metres a second and
  more, is smeared to nothing by the game's smoothing between frames, the TAA of TUFX: 0.2.0 was first "kind
  of just like blurred color"). It is carried down the jet fast at the nozzle, where that smoothing draws it
  out into streaks, as gas going that fast looks, and slower and less drawn out the further down, until at
  the flame's end it is the slow lumps of a fire; and it opens out with the jet.
* **Drawn whole.** A ship's flames are drawn at the screen's own size (the particle engine's smoke round about at
  half size).

## Each fuel its own

| Fuel | At the ground |
| --- | --- |
| kerosene | white-hot, yellow, then orange tongues: as above |
| solid fuel | the same, thicker and brighter still |
| hydrogen | a clear pale veil one sees through, with four or five shock diamonds standing in it: a bright disc where each shock stands, narrowing to a point behind it. In the jet of every nozzle, up to eight |
| methane | bright, half clear, blue-white to violet, with diamonds |
| the fuels that keep | a bright clean flame, white to pale pink, thinning away |
| monopropellant, a reactor's | faint and clear |

A hydrogen flame is not made bright: it has next to no light of its own, and a thick white one looked like a
kerosene flame painted white. Its diamonds are what is seen of it.

## The air that goes along with the ship

A rocket doing three hundred metres a second goes six metres between one frame and the next, and the
grid a flame is drawn from is a frame or two old. Worked out in air that stays where it is, as an
explosion's is, a flame would be left behind its nozzle and catch it up in jumps.

So the flames of a ship's engines are worked out in a patch of air that goes along with the ship. The
nozzles stand still in it. The air goes by at the ship's speed, which is what sweeps a flame back when a
ship flies aslant. The ground under it is looked for afresh every frame. And its grid is turned, every
time one is made, to lie along the jets as the ship then points, so that its cells are finest across
the flame, where a flame is narrow.

## Where the nozzle is

The game says where an engine pushes from, which is not where its bell ends: it can be half a metre up
inside the bell or below it. So the first time an engine runs, its model is measured: of everything solid
in it near the jet's line, the part furthest along the line is the rim, and the widest thing there is the
rim's radius. (Shrouds that are cast off are left out; by the time an engine runs they are gone anyway.)
Where a model cannot be read, or gives something a nozzle could not be, the radius is worked out from the
engine's thrust instead, and the flame begins where the engine pushes from.

Every size in the flame is a multiple of that radius: an Ant's flame is a Mainsail's seen from further off.

## What the air does

How thin the air is shapes the flame all the way up:

| | At the pad | 8 km up | 16 km | 26 km | Vacuum |
| --- | --- | --- | --- | --- | --- |
| Air (Kerbin), against sea level | 1 | about a quarter | about a twentieth | under a hundredth | none |
| How much wider the jet gets for each metre it goes | 0.035 m | 0.08 | 0.14 | 0.23 | it fans out from the lip, 27 degrees each way |
| How far it reaches, against its length at the pad | all of it | 0.93 | 0.82 | 0.67 | a few nozzles' widths |
| Its edge | torn | | less | nearly smooth | smooth |
| What is seen | a white-hot body, orange at its end | | | a wide clear flame, white to yellow | a bright lobe at the nozzle |

In thick air the jet is held to a narrow column, the air tears its edge, and it cools through orange before
it is spent. As the air thins there is less to hold it in and less to tear it: it opens out, its soot and its
sharp edge go, and what is seen is the light of the hot gas alone. With none, the gas fans out from the
nozzle's lip and cools as it spreads, and all that shows is a bright clear lobe at the nozzle, most of it
along the jet's line, gone within a few nozzles' widths: whatever burns, though each in its own colour.
(How fast the gas cools is reckoned by the time gone, not by the frame: reckoned by the frame, as at first,
a vacuum plume was twice as long at thirty frames a second as at sixty.)

## The ground

Gas that would go into the ground is turned along it instead, the way it was going if it was going any
way, and otherwise outward on every side: the flame of a rocket standing on its pad runs out over the pad
as a sheet of fire, and the smoke of [Rocket Smoke](https://github.com/IshiakiZ/ksp-rocket-smoke), where
that is installed, rolls up from it. The same is done for buildings and for other craft.

## What an engine burns

See [flames for other engines](Other-engines). What is burning sets the flame's colours, how bright it
is, and a little of its length and width:

| Fuel | Colours | How thick its gas is, against kerosene's |
| --- | --- | --- |
| kerosene | white, yellow, orange | 1 |
| hydrogen | white to pale blue | 0.08 |
| methane | white to blue and violet | 0.25 |
| the fuels that keep | white to pale pink | 0.3 |
| solid fuel | white, yellow, orange, and whiter than kerosene | 1.5 |
| monopropellant | pale yellow | 0.12 |
| fuel heated by a reactor | a faint red | 0.15 |

(These are Volumetric Explosions' to know since its 0.6.0: this mod says only which fuel, and how hard the
engine is running.)

## Starting and stopping

How hard an engine is running is taken from how much it burns of what it could, not from how hard it
pushes: a vacuum engine at sea level pushes little and burns as much as ever. A throttled engine's flame
is shorter and fainter.

The game lights an engine at full thrust at once and puts it out at once; a real one does neither (since 0.5.0;
"Engines start and stop as real ones do", on as installed):

* **Starting,** a liquid engine's thrust builds over a second or so: the flame grows out of the bell. A kerosene engine
  is lit by a squirt of triethylaluminium and triethylborane, which burn by themselves in air with the green of the
  boron: for the first half second its flame is that green (the flash at the nozzles of a Merlin or an F-1 as it starts;
  Volumetric Explosions 0.8.0's fire of its own, "an igniter's"), before the kerosene takes over. A solid motor's igniter
  fires down its whole bore at once: its flame comes out in a burst, nearly twice as bright for a fifth of a second.
* **Stopping,** the propellant in the lines and the chamber burns away: a liquid engine's flame falls back into the bell
  in a third of a second; a solid motor tails off over a second and a half, the last of its grain burning out unevenly,
  in chuffs. The gas already out goes on where it was going, as before.
* **Starving,** an engine whose tanks are running dry (the game's own measure: how much of the propellant it asks for it
  gets) gulps gas with its propellant: the flame flickers and stutters before it goes out.

## Jets (since 0.5.0)

A jet's own exhaust is next to nothing to see: hot clear air, which the game shimmers. With its afterburner lit (fuel
burnt again in the tail pipe) it is a long thin flame: blue-violet where it burns (the light of the CH and C2 radicals in
burning fuel), a row of yellow-white shock diamonds where the gas is squeezed and the fuel left in it lights again, and an
orange tail; by day most of what is seen is the diamonds. The Panther in its wet mode, the Whiplash and the RAPIER
breathing air, and any engine whose mode is named for an afterburner, burn so: Volumetric Explosions 0.8.0's fire of its
own, "an afterburner's", some seven nozzles long at full throttle. Dry jets and turbofans keep the game's own.

## A vacuum engine's bell (since 0.5.0)

An engine that works in thick air is cooled by its own fuel running through the walls of its chamber and nozzle, and its
bell stays dark. An engine made for vacuum carries a long nozzle extension that nothing cools but its own light: through
a burn it heats until it gives off as much as the gas gives it, some 1,400 to 1,500 K at full thrust, and glows dull red,
cherry, then orange (the Merlin Vacuum's niobium skirt seen from the second stage in every Falcon 9 film, the Apollo
service engine's); after the burn it cools within seconds, red again before it goes dark. Which engines: those that
push more than a third better in vacuum than at the ground (the Terrier, the Poodle, the Wolfhound, the Rhino, the
Cheetah; not the Swivel or the Mainsail). Which meshes: the engine's own that lie about its thrust's axis between its
throat and its mouth, each given an emissive colour of its own: a black body's at the bell's heat, invisible under
800 K. A skirt a millimetre thick holds little heat for what it gives off at these heats (some 1,600 J a square metre for
each degree, against 2.4 x 10^5 W off each side at 1,400 K): it comes to its heat within a few seconds and, the gas gone,
loses some 240 degrees a second at first and sixty at a thousand, dark again ten to fifteen seconds after the engine stops. A setting, "Vacuum engines' bells glow with heat".

## RCS puffs (since 0.6.0)

A monopropellant thruster (hydrazine broken down over a hot catalyst, which is what the game's monopropellant stands for)
throws out gas with nothing in it that glows. What shows in the films of spacecraft manoeuvring is the plume catching the
sun: propellant frozen as it left unburnt, most of it as each pulse begins, spreading from the nozzle. So it is lit as
small ice is: Henyey and Greenstein's phase function with g = 0.5 (light thrown mostly forward: six times as bright seen
towards the sun as side on, two fifths as bright seen with the sun behind), with a fifth of it all round; by how hard the
thruster fires, four times that for a sixth of a second as a pulse begins, gone within a few hundredths of a second as
the valve shuts; and none at all in a planet's shadow. A Vernor (fuel and oxidiser) glows faintly salmon at its nozzle as
well, sun or none. In air the jet is stopped within a short way (a third of its length at sea level) and mixes into the air
round it, and what it mixes with turns to vapour for a moment where it cools, as the white puffs of real boosters' cold-gas
thrusters in the films of their flights: a white ball at the end of the short jet, lit by the sun and the sky as a cloud is,
more of it the thicker the air. (Drawn as frost alone, a pod's jets in thick air by day were too faint and small to be seen at
all, with the game's own hidden.)

The explosions' air, where the flames burn, is far too coarse for a jet a few centimetres across, so each jet that fires
is drawn: a square along the jet's line, turned to face the camera about it, with a picture of a jet seen from the side,
and seen end on a round one. A jet let out into a vacuum spreads in a cone and its gas goes on at one speed, so as much of
it passes each step of the way: seen from the side as much light comes from each length of it, spread over a width that
grows with the way out. So it is brightest at the nozzle and fades as one over the way out, its spread a Gaussian in the
angle from its line, windowed to nothing well inside the square. (Fading as one over the square of the way out, tried
first, put all the light in a bulb at each thruster block.) Two metres long in a vacuum for a kilonewton of thrust, by the
square root of the thrust beyond.

Where the jets are drawn is reckoned as the flight's own cameras draw, not in the frame's scripts: where the Smooth Running
mod is on, the craft are carried on to the frame's own moment just before the cameras draw, up to forty metres a frame in
orbit, and jets placed earlier stood that far behind their nozzles.

While a part's jets are drawn so, the game's own RCS jets on it and Waterfall's plumes are hidden (with "Hide the game's own
flames"), as for the engines' flames; the setting "RCS puffs" off, they are back.

Tried (2026-10-24, the Mac, a craft with four RV-105s in an 80 km orbit): towards the sun, bright cones and a flash at each
pulse; side on, faint wisps; with the sun behind the camera, fainter still against the lit planet; in Kerbin's shadow,
nothing. A film of a turn under SAS, a push sideways and taps, looked at frame by frame: no flicker, jumps or jitter. On
Windows too (the PC, Direct3D 11, the same day: a Kerbal X's pod jets in orbit, nothing in Kerbin's shadow, soft cones in the
sun, the same firings filmed without flicker or jitter). In air (2026-10-25, a lone Mk1-3 pod on the pad by day): a small
white puff at each port that fires, half a metre or so for its 1 kN.

## The other flames

While a flame is burning for an engine, everything on that engine's part that is drawn with one of
Waterfall's shaders is hidden, and so is every particle effect on it except smoke (smoke is what has
"smoke" in its name, or in the name of what it hangs from). They are hidden, not removed: switch the mod
off, or the setting "Hide the game's own flames", and they are back.

The smoke is left, but moved (since 0.8.1). The game makes it at the nozzle, for its own flame of a few
metres; behind this mod's, some fifty metres for a Mainsail, it poured out through the fire and billowed from
its middle, where a real rocket's exhaust is clear while it burns and its trail begins at the tips of its
flame. So while a flame burns, each emitter of the game's smoke on its engine is moved down the jet to eight
tenths of the flame's length past the rim, where the flame thins into its tips, or to 1.5 m short of the
ground or the pad where the jet meets them first. It is put back where it was a moment after the flame goes
out, or when "Hide the game's own flames" is switched off. Where Rocket Smoke draws the smoke, the game's is
hidden and there is nothing to move.

## Smoke "half see-through" (issue #1)

A player saw the smoke go half see-through ([issue #1](https://github.com/IshiakiZ/ksp-engine-flames/issues/1), 2026-10-12, with
a picture of a methane engine's flame in a vacuum; when and where the smoke did it, not yet said). Looked for wherever it can
happen (the round of 2026-10-18 to 20): the one place found was a fast rocket's trail high up, seen from far off at dusk, its
newest part drawn as a row of dashes with the sky through the gaps, from 18 to 26 km up (2026-10-18). The engines' smoke was then
the explosions mod's particles (Volumetric Explosions), laid in patches two kilometres long at speed, and each patch had stopped laying a frame
before the next began: a stretch of 20 to 30 m left bare at every join, which from far off read as a broken, see-through line.
Mended in Volumetric Explosions 0.8.0 (a trail's next patch takes up its laying where the last one left off); filmed again at
dusk on 2026-10-20 with the same views (`tools/dev/scratch-2026-10-18b/duskdash.py`), the trail was whole in every picture.

## What it costs

Less than the flames it hides, where it was measured: a Kerbal X (a Mainsail and six Swivels) from the pad,
with Rocket Smoke's smoke in both, on an Apple M5 Pro at 1280 by 720 with Scatterer, EVE, TUFX, Waterfall,
Natural Light and Natural Weather installed, the game drawing as fast as it could, two flights each way
(0.3.0, 2026-10-10):

| | Standing on the pad | Its first 4 s | 4 to 8 s | 8 to 12 s | 12 to 16 s |
| --- | --- | --- | --- | --- | --- |
| The game's and Waterfall's flames | 53 frames a second | 35, 38 | 40 | 40 | 42 |
| These | 53 | 41, 40 | 44 | 44 | 46 |

The seven flames were about 6,000 bits of gas in one patch of air, three times what they were in 0.2.0. Not
measured: the camera inside a flame, a ship of dozens of nozzles, a slower computer.

Beside Volumetric Explosions 0.13's simulated air, which then makes Rocket Smoke's smoke while these flames stay
in the particle engine (0.8.1 and the other release builds, 2026-12-06, on Windows with Direct3D 11, an NVIDIA RTX
4080 SUPER at 1280 x 720, `high`; one Kerbal X each way, unfilmed, its outer boosters dropped at 0.6 s; frames a second
from the mean frame, the test's still pictures left out):

| | Standing on the pad | Its first 4 s | 4 to 8 s | 8 to 12 s | 12 to 16 s |
| --- | --- | --- | --- | --- | --- |
| The game's own flames | 233 frames a second | 91 | 57 | 52 | 46 |
| These | 256 | 74 | 51 | 51 | 44 |

So here they cost 0.7 to 2.5 ms a frame while the seven engines burn, the most in the first seconds; standing, the
two differ by no more than one flight differs from the next.

## What it does not do

* Shock diamonds that come of the gas itself: gas worked out in bits a third of a nozzle across does not
  form them. The ones in a hydrogen or methane flame are drawn where they would stand, in up to eight of a
  ship's jets; a kerosene or solid-fuel flame is too bright for any to show, as a real one's is to a camera.
* Light of its own where Natural Light or the Engine Lighting mod is installed: they light every running engine,
  whoever draws its flame, and this leaves it to them. Without them it lights the craft and the ground itself
  (the setting "Flames light what is round them": a lamp below each of the two strongest flames' bells, and one where
  a flame reaches the ground, as bright as the thrust and what burns make it, the fuel's colour). It lights the smoke
  of Rocket Smoke where Volumetric Explosions draws that as particles; in the simulated air that smoke is lit by
  the air's own flame at the nozzles, which it does not draw.
* Smoke. That is Rocket Smoke's; without it the game's own smoke is left, moved to where the flame ends (see
  above).
* Anything where Volumetric Explosions cannot draw a volume: there it says so and leaves the game's flames.
  (On Windows that mod's shaders are built for Direct3D, and the flames were seen there on 2026-10-10, by day
  and by night, liquid engines and solid boosters: as they were in 0.2.0. The bright flames of 0.3.0 were seen
  there on 2026-10-11, by day, with Volumetric Explosions 0.6.3's shaders built for Direct3D again that day:
  Kerbal X and Kerbal 1-5 from the pad, as on OpenGL on the same computer. Not at night, and no shock diamonds
  made out from 75 m. Since 0.7.0 the mod is made and tried on Windows alone, by day and by night.)
* More than four ships' flames at once, and no more than about 5,000 bits of gas a second from any one
  nozzle (some 1,300 alive at a time): a cluster of very many engines is drawn with fewer bits each as the
  scene fills up.
