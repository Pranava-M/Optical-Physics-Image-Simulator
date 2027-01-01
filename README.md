# Optical Physics Image Simulator for Fluid Particles

Makes pictures of a thin film of flowing oil between two glass plates, with solid particles and air
bubbles in it. Every picture comes with a ground-truth file: the exact place, size and class of
everything in it. Kanopy's Project 1 counter can be tested against those answers.

![Painted attempt, real photo, and the simulator](docs/comparison.png)

*Second picture: a real bubble photo from BubbleBench. Fourth: a BubGAN image, made by a neural
network trained on real photos. Credits are in NOTICE.md.*

## Set up

Needs Python 3.10 or newer. Open a terminal in this folder.

Windows:

    py -m venv .venv
    .venv\Scripts\python -m pip install -r requirements.txt
    .venv\Scripts\python -m pytest

Linux, Mac or WSL:

    python3 -m venv .venv
    .venv/bin/python -m pip install -r requirements.txt
    .venv/bin/python -m pytest

Below, `python` means that same `.venv` Python. Only the install step needs the internet. No graphics
card is needed. The first run is slower, because Numba compiles the ray caster once.

## Use it

| I want to | Command |
|---|---|
| Make the picture Kanopy asked for | `python -m oilsim render` |
| Save a copy with every object boxed too | `python -m oilsim render --answers` |
| Make 100 of them, each with its truth file | `python -m oilsim render --count 100 --out output/run.png` |
| Choose exact particle sizes | `python -m oilsim render --sizes 4,6,14 --particles 90` |
| Fill the oil to an ISO 4406 code | `python -m oilsim render --iso 20/18/15` |
| Check saved pictures against their truth files | `python -m oilsim check output` |
| Choose bubble sizes | `python -m oilsim render --bubbles 80 --bubble-um 20,150` |
| Look at the edge glow close up | `python -m oilsim render --preset closeup` |
| Switch the edge glow off | `python -m oilsim render --ring 0` |
| Make moving frames | `python -m oilsim sequence --preset preview --frames 10 --fps 100` |
| Make AI training data (YOLO and COCO) | `python -m oilsim dataset --preset closeup --images 500` |
| Check whether a camera is good enough | `python -m oilsim plan --iso 20/18/15` |
| Change any setting | `python -m oilsim settings`, edit the file, then `render --config settings.json` |
| Try it in a web page | `python -m oilsim web`, then open http://127.0.0.1:5000 |
| See a small counter being tested | `python examples/simple_counter.py` |

The standard picture has 5400 x 5400 pixels and takes about 10 seconds. `--preset preview` is smaller and
faster, but too coarse for the smallest particles. For a code that starts with a dash, write `--iso=-/18/13`.

## The ground-truth file

`render` writes a CSV and a JSON file next to each picture, plus a mask picture.

| Column | Meaning |
|---|---|
| `cls` | `particle` or `bubble` (`water` only if you add droplets) |
| `x_px`, `y_px` | centre in pixels; 0,0 is the middle of the first pixel |
| `x_um`, `y_um` | centre in micrometres from the top-left corner of the 1 cm square |
| `z_um` | height; 0 is the middle of the film, + is towards the background glass |
| `diameter_um` | diameter of the circle with the same area (the ISO 4406 way) |
| `longest_um` | longest dimension (the microscope way) |
| `size_class` | `4-6um`, `6-14um` or `14um+` |
| `visible` | false if the object is too faint, too small or hidden behind another |

The JSON file also holds the ISO 4406 code a perfect counter should report. In `iso_report`, a number has a `≥` in
front when fewer than 20 particles of that size were counted, as the standard asks (`>=` on screen). The file also lists objects just outside the
picture whose blur still reaches its edge.

## How it works

The problem: [docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md). Flowcharts: [docs/CONTROL_FLOW.md](docs/CONTROL_FLOW.md). Every error found so far and its fix:
[docs/ERRORS_AND_FIXES.md](docs/ERRORS_AND_FIXES.md). Results: [docs/DESIGN_AND_RESULTS.md](docs/DESIGN_AND_RESULTS.md).

1. Every pixel sends a cone of rays from the lens through the front glass into the film.
2. A ray that meets a bubble bends (Snell's law), reflects (Fresnel equations) or is totally reflected.
3. The ray leaves in a new direction. If the lamp is there, the pixel is bright. If not, it is dark.
4. Focus blur, lens diffraction, motion blur and camera noise are added.

The edge glow is never drawn by hand. It is the ring lamp, mirrored by the bubble's edge, where oil meets
air at a shallow angle and all light is reflected. The square and any particle behind a bubble are seen bent
and shrunk through it, as in real life.

## Files

| File | Job |
|---|---|
| `oilsim/optics.py` | Ray caster (NumPy and Numba), Snell, Fresnel, glass plates |
| `oilsim/scene.py` | Settings, checks, placing objects |
| `oilsim/render.py` | Picture, blur, noise, labels |
| `oilsim/iso4406.py` | ISO codes and particle sizes |
| `oilsim/export.py` | Truth files, YOLO, COCO |
| `oilsim/check.py` | Checks saved pictures without using the drawing code |
| `oilsim/plan.py` | Camera check |
| `oilsim/cli.py`, `web.py` | Commands and web page |
| `experiments/` | The attempts that failed, and the checks behind every claim |

## Known limits

- **Not yet compared with Kanopy's own camera.** Lamp, lens and film depth are sensible guesses until they are measured.
- **No lasers.** Lasers create fringes that ray physics cannot show. With an almost laser-like lamp, a 4 um particle
  comes out about 2.3 um too small (`experiments/wave_check.py`).
- Bubbles are perfect spheres that fit inside the film. Bubbles squashed between the plates are not modelled.
- **Very small bubbles.** Ray physics gives their glow up to about 28% too weak below 10 um and about 13% too weak
  above that, compared with exact wave theory (`experiments/mie_check.py`).
- Through a bubble you see the square and solid particles bent correctly, but not other bubbles.
- Values for steel, rust and carbon are approximate. Rough surfaces are simplified.
- Dust or scratches on the glass are not drawn.
