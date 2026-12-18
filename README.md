# OptiBench — a virtual optics bench for schools without labs

An interactive, browser-only optics bench. Move the object, watch the three
principal rays trace themselves through convex/concave lenses and
concave/convex mirrors, and read the lens/mirror equation straight off the
picture.

**The hook: Predict Mode.** The rays and the image are hidden; you click where
you think the image tip will land, then physics reveals the answer and keeps
your streak. It targets the classic optics misconceptions (virtual images are
"fake", magnification always means bigger, convex mirrors form real images).

Teacher presets drop the object onto the canonical cases (4F, 2F, between F
and 2F, F, inside F). Zero dependencies, one file, runs offline.

Live: https://alonefounder.github.io/optibench/

## Physics

New-Cartesian sign convention. Lens: 1/v − 1/u = 1/f. Mirror: 1/v + 1/u = 1/f.
Rays traced geometrically (parallel ray, centre/axial ray, focal ray); virtual
images shown with dashed backward extensions.

## Credits

Original work built for the STEM for Tomorrow hackathon, with a little help
from Fo (Wajo AI) with Akshay Wagh. No external libraries, no pre-existing
code, no AI image generation.

## License

MIT
