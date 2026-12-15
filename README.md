# Ghost-Instrument
Ghost instrument by Estella Hurlock files (code and sounds)

# Ghost

Ghost is a digital musical instrument by Estella Hurlock, built for the IDMT module at Queen Mary University of London. Seven copper stars laid out like the Pleiades are played by touch, shadow and a tapping. It runs on a Bela Gem Stereo with C++ code and needs no laptop.


## How it plays
- **Stars:** each of the seven stars has four copper pads read by a Trill Craft. Touching a star plays its sound. More skin on the pads is louder. Rolling a finger up or down bends the pitch by up to one semitone. Rolling away from the centre fades from the harmonic sound to an inharmonic texture.
- **The eye:** a light sensor in the lid measures the room's brightest light in the first second. Uncovered, the direct sound melts into granular grains from the last two seconds of play. Covering it brings the direct sound back.
- **The tap:** a piezo under the lid detects a firm tap. One tap freezes the grains so you can play over them, and the next releases them in a burst of very short grains.

## Hardware
- Bela Gem Stereo
- Trill Craft touch sensor (28 of 30 channels used)
- Light sensor (LDR) with a 10 kΩ resistor, into analogue input 0
- Piezo disc, into audio in left
- Copper tape stars in a laser-cut birch plywood body

## Running it
1. Copy `render.cpp` and the `audio` folder into a new Bela project.
2. Don't touch the stars or cover the eye while Ghost starts.
3. Build and run in the Bela IDE, or set the project to run on boot.

## Files
- `render.cpp`: the Ghost code
- `audio/`: 21 sounds (an attack, a loop and a texture for each of the seven stars, in G Phrygian from G3)
