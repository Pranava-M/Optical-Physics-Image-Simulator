# Problem statement

Build a Python program that makes physically correct pictures of oil with dirt particles and air bubbles in it, and
gives the exact answer for every picture.

## The problem

Machines need clean oil. A camera can count the dirt in the oil, but air bubbles look like dirt and get counted too.
The oil then looks dirtier than it really is.

Kanopy's Project 1 is a counter that must tell dirt and bubbles apart. To test it, Kanopy needs pictures where the right
answer is already known. In a real photo, nobody knows the exact place, size and type of every object.

## What the program must do

| Kanopy asks for | What it means |
|---|---|
| Python image generator with a command line | You type one command and get a picture |
| Thin film of flowing liquid between two glass plates | The scene that the camera looks at |
| Accurate refraction and reflection | Light must bend and reflect as in real life |
| Edge glow on bubbles | It must come from the light physics, not from painting |
| 1 cm x 1 cm square on the background glass | A ruler, to turn pixels into real sizes |
| Solid, opaque particles of 4, 6 and 14 um and more | The sizes used by the ISO 4406 cleanliness standard |
| Round air bubbles | The objects that confuse a counter |
| A truth file for every picture | Place, size and type of each object |
| Python 3.10 or newer, with Blender or a NumPy and Numba ray caster | We chose the ray caster |

## What is not part of this project

- Counting the particles. That is Project 1.
- Real photos. Kanopy has not shared its camera, lamp or film thickness yet, so those settings are sensible guesses.
