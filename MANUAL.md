# Fractal Atlas · English field guide

**Version 0.3** · [Downloads](README.md) · [Offline guide](Fractal-Guide.html)

[First light](#first-light) · [Find your way](#find-your-way) · [Shape and the camera](#shape-and-the-camera) · [Color and materials](#color-and-materials) · [Touch and gestures](#touch-and-gestures) · [Life and playback](#life-and-playback) · [Fusion](#fusion) · [Music](#music) · [Save, mutate and share](#save,-mutate-and-share) · [Six studio recipes](#six-studio-recipes) · [Shortcuts and fixes](#shortcuts-and-fixes) · [Formula directory](#formula-directory) · [Palette library](#palette-library) · [Atlas index](#atlas-index)

## First light

Start with a black silhouette surrounded by pastel bands. In a minute you will turn it into a metallic relief, bend its edges with the pointer and save a version you can reopen.

![Three Atlas starting points, from left to right — Ribbon coast, Supernova and Chrysalis.](art/cover.jpg)

*Three Atlas starting points, from left to right — Ribbon coast, Supernova and Chrysalis.*

### Open the studio

Download the project ZIP, extract it and open **Fractal.html** in a desktop browser with WebGL 2 enabled. Edge, Chrome and Brave are good starting points. The app runs offline. If you see source code on GitHub, download the file first. Keep this guide open in a second tab.

| Step | Action | What to look for |
| --- | --- | --- |
| 01 · Find | Open **Atlas**, type **Silk road** and choose the original tile without a suffix. | A Julia silhouette with pastel contours. If the play triangle is visible, click it to start. |
| 02 · Paint | Open **Lab → Color → Finish**. Switch from Paper contours to Chrome. | The same outline picks up reflective bands. Leave the palette alone for now. |
| 03 · Touch | Choose **Touch → Vortex**. Move in a small circle over an edge without holding a button. | The nearby orbit twists. A left drag moves the whole view. |
| 04 · Keep | Press **S**, name the scene and choose **Save here**. Click the camera for a PNG. | You now have an editable scene and a still image. Export JSON for a portable copy. |

> **Tip** · For a gentle first session, keep Camera spin and Camera breathing at zero. Set Animation speed to 0.25×. Press Z to soften the scene or Space to pause.

## Find your way

![Supernova on opening. The Lab is on the left, view controls on the right and playback along the bottom.](art/studio.jpg)

*Supernova on opening. The Lab is on the left, view controls on the right and playback along the bottom.*

| Location | Control | Action |
| --- | --- | --- |
| Top right | Atlas | Search 100 presets by scene, formula or finish. Scroll to load previews. Select a tile to leave Autopilot and open the scene. |
| Top right | My DNA | Open your local collection, import a file or set mutation locks. |
| Top right | Camera · ? · corners | Download the current canvas as PNG, open the Quick guide or toggle full screen. |
| Lab header | Undo · Reset scene | Undo steps back through up to 60 saved changes. Reset reloads the preset at the current index, including its original styling. |
| Lab edge | Chevron · Lab | Collapse the panel or bring it back. On narrow screens it starts closed. Scroll inside the panel for more controls. |
| Lab footer | Surprise me · bookmark | Generate a variation or save the current DNA. Locks live in My DNA. |
| Right rail | + · − · target | Zoom by a factor of 1.35 per click. The readout shows magnification. The target restores the preset center, zoom and angle while keeping your edits. |
| Bottom dock | Previous · play/pause · next | Step through the preset sequence or freeze visual time. Atlas lists new scenes first, so its order differs from playback. |
| Bottom dock | Speed · Autopilot · arrow · Music | Choose a time multiplier, start automatic changes, pick their timing or connect sound. |
| Lower corner | Leaf · eye | Zen slows and dims the scene and reduces pointer force. The eye hides controls. Move the pointer and use the eye again to restore them. |
| Status | FPS · resolution | Read the approximate rendering rate and canvas size. Some labels disappear in compact layouts. |
| Dialogs | × · outside · Esc | Dismiss the dialog. Visual time pauses while a dialog is open. Sound can continue. |

Hover to disturb, click for a burst and right-click to reverse its sign. Drag left to pan. Roll the wheel over a detail to zoom from 0.18× to 2,000×. With Symmetry above 1, wheel zoom stays centered. Close the Lab before framing a final shot because layout changes can shift the center.

## Shape and the camera

An **orbit** is the path one pixel takes as the formula repeats. Change **Formula** to load a suitable starting position and coefficients for another family. Your current finish and secondary field can still affect the result. Pick an Atlas tile for a complete preset.

### Explore detail

Click **Explore detail ↗** to sample the current frame. Fractal chooses among five high-contrast regions, zooms in 2.6× and adds up to 32 iterations. It stops Autopilot. Try Undo and explore again for a different crop. Near the zoom limit, fine lines can break into pixels.

| Control | Range | What to try |
| --- | --- | --- |
| Iterations | 16 to 420 | Maximum orbit steps. Increase when fine branches look cut off. Lower it if playback stutters. |
| Power | 2 to 8 | Exponent. Compare 2 and 3 on Mandelbrot. Magnet I and Sine Julia hide this control. |
| Real | -1.6 to 1.6 | Horizontal component of the complex constant. Start with a single small nudge. |
| Imaginary | -1.6 to 1.6 | Vertical component. Try moving this alone on Julia and watch where islands connect. |

**Fine step** sets the arrow increment for Real and Imaginary. Choose 0.01, 0.001, 0.0001, 0.00001 or 0.000001. Click or hold either arrow. The sliders still span the full range. Pause and turn off Touch to see tiny changes.

### More parameters

| Control | Range | What to try |
| --- | --- | --- |
| Escape radius | 2 to 20 | Distance at which an orbit is considered to have escaped. Newton hides it. Halley uses convergence instead. |
| Memory | -1 to 1 | Phoenix only. Weigh the previous point. A negative value reverses its contribution. |
| Rotation | -180 to 180 | Fixed rotation in degrees. Use Life for continuous spin. |
| Symmetry | 1 to 16 | 1 keeps the original plane. Higher values reflect a wedge around the center. |
| Aspect | 0.4 to 2 | Horizontal scale. Start at 1, then widen or compress the form. |
| Distortion | 0 to 1 | Bend coordinates before the orbit starts. Try 0.08 for a subtle change. |

![Magma drift with Symmetry set to 1, 5 and 9. Follow one bright ridge across the three frames.](art/fold.jpg)

*Magma drift with Symmetry set to 1, 5 and 9. Follow one bright ridge across the three frames.*

The **Palette** strip offers the current colors and quick alternatives. Click the three dots to open the full palette list.

## Color and materials

Choose **Finish** to decide which orbit features appear. Click the colored bar below it to choose a palette. To compare finishes fairly, pause on the same frame and keep Frequency and Phase fixed.

![Silk road with Paper contours, Chrome and Electric. Only the finish changes.](art/surface.jpg)

*Silk road with Paper contours, Chrome and Electric. Only the finish changes.*

| Control | Range | What to try |
| --- | --- | --- |
| Frequency | 0.1 to 3 | Controls the spacing of repeated colors. Raise it for finer bands. |
| Phase | 0 to 1 | Shift the starting position in the palette. One full turn returns to the beginning. |
| Brightness | 0.2 to 1.45 | Final light level. Reduce it when highlights lose detail. |
| Saturation | 0 to 2 | Zero gives grayscale. One keeps the original color intensity. |
| Contrast | 0.45 to 2 | Adjust the tone curve. Above 1 darkens midtones. Below 1 opens shadows. |
| Glow | 0 to 1 | Strengthen highlights where the finish uses them. Some matte finishes ignore it. |

### The 20 finishes

| Finish | Visual cue |
| --- | --- |
| Classic | Soft escape shading with fine lines and scattered points. |
| Paper contours | Flat colored bands with crisp dark seams. |
| Chrome | Reflective stripes and white highlights. |
| Silk stripes | Flowing color shaped by average orbit direction. |
| Cross trap | Light gathers where an orbit approaches either axis. |
| Gold leaf | Warm highlights catch raised edges. |
| Porcelain | White glaze interrupted by colored rings. |
| Woodcut | Hard cuts between light and shade. |
| Prism | Bright stripes alternate with white space. |
| Embers | Hot ridges over darker troughs. |
| Opal | Shifting hues follow orbit angle and rings. |
| Elevation | Shaded contour steps suggest height. |
| Ribbons | Sweeping stripes with dark edges. |
| Orbit rings | Concentric bands reveal passes near a circular boundary. |
| Etching | Hairline contours over pale paper. |
| Electric | Bright narrow lines over a dark base. |
| Basins | Colors separate convergence regions. Try Newton. |
| Pearl | Soft highlights over gently changing color. |
| Velvet | Rounded bands with subdued shadows. |
| Stained enamel | Segmented color with dark outlines and glossy rims. |

> **Tip** · A large black center is normal in Paper contours, Prism, Etching and Stained enamel. Switch to Orbit rings to inspect what happens inside.

## Touch and gestures

Open **Touch → Orbit interaction**. Start with a light sweep across a boundary. Hold still, circle once, then click. Try the same gesture with two different modes before changing the sliders.

| Mode | Gesture to try |
| --- | --- |
| Off | Disable pointer disturbances while keeping drag and wheel navigation. |
| Living field | Hover and sweep. Direction and turning both influence the orbit. |
| Vortex | Trace a circle for tangential motion around the pointer. |
| Attract | Pause near a narrow strand to draw the surrounding field inward. |
| Repel | Move along a boundary to push the field outward. |
| Current | Sweep horizontally and then vertically. The force follows your motion. |
| Chaos | Hover over a dense edge for small, rapidly changing distortions. |

| Control | Range | What to try |
| --- | --- | --- |
| Disturbance | 0 to 2 | Scale the impulse. Start at 0.4 and increase gradually. |
| Radius | 0.02 to 0.25 | Set the footprint. Small values isolate individual tendrils. |
| Viscosity | 0 to 1 | Smooth out differences in the moving trail. |
| Damping | 0 to 1 | Increase to make the trail fade sooner. |
| Propagation | 0 to 1 | Raise to send the impulse across the field faster. |

> **Tip** · Switching modes clears the old trail. If a reaction field is active, clicking can also seed the simulation. Undo cannot rewind a reaction.

## Life and playback

Use **Life** to separate internal change from camera motion. If the scene feels restless, first set both camera sliders to zero. Then adjust the rate and depth independently.

| Control | Range | What to try |
| --- | --- | --- |
| Evolution depth | 0 to 1.5 | How far the local orbit moves from its underlying shape. Zero removes this contribution. |
| Evolution rate | 0 to 2 | How quickly the evolving field develops. Other animation can continue at zero. |
| Animation speed | 0.05 to 3 | Overall visual clock. The dock offers 0.1×, 0.25×, 0.5×, 1×, 1.5×, 2× and 3×. Audio speed stays unchanged. |
| Constant drift | 0 to 0.05 | Make the complex constant wander slowly. Start at 0.001 on Julia. |
| Color cycling | -0.5 to 0.5 | Move through the palette over time. Negative values reverse direction. Zero holds the palette position. |
| Camera spin | -10 to 10 | Continuous rotation in degrees per second. The sign sets direction. |
| Camera breathing | 0 to 0.25 | Periodic zoom. Zero keeps magnification steady. |

### GPU resolution

| Setting | When to use it |
| --- | --- |
| Adaptive | Start here for live performance. Fractal reduces or restores resolution as the frame rate changes. |
| Native | Use display pixel density for a still. Check the resolution readout before saving. |
| Supersample 1.5× | Request extra pixels for thin lines. Native and supersampled buffers are limited to about 12.5 million pixels. |

### Autopilot

Click the arrow beside **Autopilot**. Choosing a profile starts playback immediately. Each interval is chosen within the range below. Transitions crossfade. Press A to stop automatic changes and keep working with the current scene.

| Profile | Time per scene |
| --- | --- |
| Meditation | 20–60 min |
| Ambient | 10–20 min |
| Relax | 5–10 min |
| Exploration | 2–5 min |
| Dynamic | 30–120 sec |
| Chaos | 5–30 sec |

Dynamic is the initial profile. Playback preserves several live settings, including spin, breathing, speed and Touch. Atlas restores more preset values than the arrow buttons. For a repeatable starting point, pick a tile and then use Reset scene.

## Fusion

Choose a **Secondary field** from the dropdown or click **Browse 26 fields** to read the descriptions. Choose a combination method below it. Selecting **No secondary field** removes the extra field and hides the strength controls.

| Control | Range | What to try |
| --- | --- | --- |
| Field strength | 0 to 1 | How strongly the field influences the image. Start at 0.15 and compare against zero. |
| Field scale | 0.2 to 3 | Scale the coordinates sampled by the field. Higher values usually fit more features in the frame. Hidden for the three chemistry fields. |

| Method | Where it acts | Try it when… |
| --- | --- | --- |
| Blend | Mix the base image with the secondary field after coloring. | You want to see the field itself while keeping the underlying orbit. |
| Warp | Displace the initial point before the first iteration. | You want bent contours without replacing the equation. |
| Modulate | Change the local constant and orbit coefficients throughout the calculation. | You want branching to change from place to place. |
| Feedback | Feed the previous rendered field back into the next orbit. | You want each frame to carry a trace of the last. Start low. |
| Coupling | Exchange state between the primary orbit and a driven nonlinear oscillator at each step. | You want a field and an orbit to evolve together. |
| Morph | Interpolate between the base recurrence and a second, driven complex recurrence. | You want to change the recurrence itself. Large settings can fill the frame. |

![Silk road with Penrose waves at strength 0.55. Warp, Modulate and Morph from left to right. The dark center on the right is a useful diagnostic.](art/fusion.jpg)

*Silk road with Penrose waves at strength 0.55. Warp, Modulate and Morph from left to right. The dark center on the right is a useful diagnostic.*

> **Tip** · If Morph hides the detail, reduce Field strength to 0.12, zoom out or switch from Paper contours to Opal. To isolate the base formula, also set Evolution depth, Constant drift and Distortion to zero, choose Touch → Off and stop audio.

### Field directory

| Group | Field | What it contributes |
| --- | --- | --- |
| Chaos | Clifford | Iterate sine and cosine in two dimensions. Changing one coefficient bends the filaments. |
| Chaos | De Jong | Cross-coupled trigonometric differences fold the plane into ribbons. |
| Chaos | Hénon | A quadratic map keeps the previous horizontal coordinate. Escaping values are bounded for display. |
| Chaos | Logistic cascade | Different growth rates and initial conditions create branching islands. |
| Chaos | Lorenz | A short three-dimensional trajectory is integrated independently at every point. |
| Chaos | Rössler | An expanding spiral couples to a nonlinear vertical oscillator. |
| Chaos | Duffing | A periodically forced double-well oscillator moves between two stable regions. |
| Physics | Wave interference | Three traveling waves meet and cancel. Frequencies respond to music. |
| Astrophysics | Binary gravity | Two moving, softened inverse-square sources pull the orbit in different directions. |
| Physics | Electric dipole | Two opposite charges generate a signed electric field. |
| Physics | Hooke lattice | Coupled elastic oscillators respond to local displacement. |
| Chemistry | Gray–Scott | Two virtual concentrations diffuse and react. Click to seed a local reaction. |
| Chemistry | Brusselator | An oscillating reaction with unequal diffusion creates traveling concentration fronts. |
| Chemistry | FitzHugh–Nagumo | Excitation and recovery spread through neighboring cells. Click to initiate a wave. |
| Nature | Phyllotaxis | A golden-angle spiral distributes seeds with the square root of their index. |
| Nature | Voronoi cells | Each point follows its nearest moving seed. Cell boundaries shift as neighbors exchange places. |
| Nature | Branching canopy | A recursive pair of contracting branches creates a fern-like field. |
| Geometry | Möbius map | Complex fractional linear transformations twist the plane around a moving pole. |
| Geometry | Hyperbolic disk | Map radial distance in a Poincaré disk to bands of expanding hyperbolic distance. |
| Geometry | Gielis superformula | Independent powers of sine and cosine sculpt shells and petals. |
| Geometry | Penrose waves | Five plane waves at pentagonal angles create a quasiperiodic interference pattern. |
| Geometry | Lissajous | Two perpendicular harmonics generate a looping vector field. |
| Fractals | Julia orbit | A second quadratic Julia orbit contributes its own escape structure. |
| Fractals | Burning Ship orbit | A second orbit folds both axes before squaring. |
| Fractals | Tricorn orbit | A second conjugate orbit evolves alongside the main fractal. |
| Astrophysics | Three bodies | Three gravitating masses evolve from figure-eight initial conditions. Their field bends the orbit. |

## Music

Press **M** and choose one source. Start a track before adjusting the response. Reopen Music to read the Bass, Mids and Highs meters. Close the dialog to see full motion again.

| Source or action | How it works |
| --- | --- |
| Open file | Choose a browser-supported audio file. Reopen Music to use the built-in player for playback, seeking and volume where available. |
| Share tab audio | Start playback in another tab. Select that tab in the browser picker, enable audio sharing and confirm. The browser requests a display stream. Fractal analyzes its audio locally. |
| Classical · synth arrangements | Select Prelude in C major, Canon in D or Ode to Joy to hear a built-in synthesized example. Selecting a new source replaces the previous one. |
| Stop audio | Disconnect the current source and clear its response. A shared tab can keep playing independently. Pausing visuals alone leaves the audio running. |

| Control | Range | What to try |
| --- | --- | --- |
| Sensitivity | 0 to 2 | Global visual gain. Start at 0.65. Reduce it if every band stays high. |
| Bass · branching | 0 to 2 | Emphasize broad branching from low frequencies, roughly 35–240 Hz. |
| Mids · curvature | 0 to 2 | Emphasize bending and curvature, roughly 240–2,500 Hz. |
| Treble · filaments | 0 to 2 | Emphasize fine filaments, roughly 2,500–15,000 Hz. |

> **Tip** · For a controlled test, set Mids and Treble to zero. Listen for a low pulse and watch a single edge. Bring the other two bands up one at a time. Music drives the orbit while the camera can remain still.

## Save, mutate and share

| What you need | Where to click | What survives |
| --- | --- | --- |
| A picture | Camera | A PNG of the rendered canvas at its current resolution, without the controls. No animation or editable parameters. |
| A local favorite | Bookmark or S → name → Save here | An entry in My DNA for this browser and storage location. Enter also saves. Names accept up to 48 characters. |
| A portable scene | S → Export JSON | An editable parameter file including the camera and animation time. Export is separate from Save here. |
| A previous version | My DNA → saved name | Reload the scene and leave Autopilot. Use the JSON button beside it to export that entry. |
| A shared file | My DNA → Import JSON | Load compatible Fractal DNA v1 or v2. Choose Save current afterward to keep a local copy. |
| Remove an entry | My DNA → × → Delete? | The second click confirms deletion. Undo does not restore a deleted library entry. |

JSON excludes live audio, pointer trails, feedback history and simulation grids. Replaying it can produce a different frame. Keep a PNG beside the JSON when the exact appearance matters. Export before moving the app, clearing browser data or switching computers.

### Lock during mutation

In **My DNA**, tick the groups you want to protect, close the dialog and press **R** for Surprise me. Locks apply to mutation. Selecting a preset can still replace those values.

| Lock | What it protects during Surprise me |
| --- | --- |
| Shape | Formula, camera, orbit parameters, drift and Fusion settings. |
| Color | Palette, finish, phase and frequency. |
| Touch | Viscosity, disturbance and radius. |
| Life | Evolution depth, evolution rate, color cycling and animation speed. |

> **Tip** · Lock Shape, Touch and Life to audition colors on one composition. Lock all four and Surprise me will ask you to unlock a group.

## Six studio recipes

For each experiment, search Atlas for the exact scene, select its unsuffixed tile and reset it. Turn off Autopilot. Change one group at a time and use Ctrl+Z to compare.

| Starting scene | Settings in order | What to watch |
| --- | --- | --- |
| Supernova · print | Touch → Off. Life → Evolution depth 0, Color cycling 0. Color → Paper contours, Sorbet, Frequency 1.3. Pause. | Inspect a pastel seam. Use Native or Supersample and save a PNG. |
| Silk road · porcelain | Color → Porcelain, Cobalt. Fusion → Penrose waves, Warp, strength 0.22, scale 1.2. | Switch to Modulate at the same strength. Compare the boundary with the central islands. |
| Magma drift · rosette | Shape → More parameters → Symmetry 9. Color → Embers, Lava. Life → Animation speed 0.25×. | Repeated flame tips change while the center stays fixed. Try Symmetry 5. |
| Spiral Tide · living reef | Fusion → Gray-Scott, Modulate, strength 0.35. Touch → Living field, Radius 0.08. Click twice near an edge. | Wait for a reaction front to develop. Keep playback running. |
| Lotus · petals | Fusion → Gielis superformula, Morph, strength 0.18. Color → Basins. Shape → Power 7. | The borders between root regions shift. Increase strength in small steps. |
| Blue Orbit · bass study | Music → Open file. Set Sensitivity 0.65, Bass 1.2, Mids 0.35, Treble 0.15. Life → both camera controls 0. | Close Music. Watch a branch during a low note. Switch off audio to compare. |

## Shortcuts and fixes

| Key | Action |
| --- | --- |
| Space | Pause or resume visuals. A focused button can receive Space instead. |
| ← / → | Previous or next scene. |
| + / − | Zoom in or out. |
| A | Toggle Autopilot. |
| M | Open Music. |
| Z | Toggle Zen. |
| R | Surprise me. |
| S | Save DNA. |
| Ctrl + Z | Undo a scene edit. |
| L | Collapse or expand the Lab. |
| F | Toggle full screen. |
| H | Hide or reveal controls. |
| ? | Open the Quick guide. |
| Esc | Dismiss a dialog or leave the hidden-controls view. Your browser may exit full screen first. |

If a shortcut does nothing, close the dialog and click a blank area of the Lab. Selectors, text fields, sliders and the audio player can keep keyboard focus.

### Troubleshooting

| Symptom | First things to check |
| --- | --- |
| WebGL 2 error | Enable graphics acceleration in the browser, restart it and reopen the extracted HTML. Try a different WebGL 2 browser. |
| Nothing moves | Close open dialogs. Press Play if the browser requested reduced motion. Raise Evolution depth and Evolution rate. |
| The image keeps changing | Stop Autopilot and sound. Choose Touch → Off. For a still, press Space. Feedback depends on prior frames. |
| Low frame rate | Choose Adaptive, lower Iterations and switch to No secondary field. Reduce window size if needed. |
| No audio response | Check that the source is playing and the meters move. Share a tab with audio enabled or try a local file. Close Music to resume the visuals. |
| All black or all white | Use Center camera, reduce Field strength and try Classic. Reset scene if needed. Zoom out when a single region fills the screen. |
| Missing favorites | Reopen the same file in the same browser profile. If local storage is unavailable or was cleared, import an exported JSON copy. |
| PNG looks different | Hiding the controls can recenter the view. Set the final layout first, pause, then export. |

## Formula directory

Each row gives an Atlas search term for a working example. Compare two families with the same finish. The name Memory also appears as a separate slider in Phoenix.

| Formula | Atlas example | Orbit behavior |
| --- | --- | --- |
| Julia | Spiral Tide | Each pixel starts its own orbit with the same complex constant. |
| Mandelbrot | Glass Garden | Each pixel contributes its position w at every iteration. |
| Burning Ship | Archipelago | Fold both axes before raising the orbit to a power. |
| Tricorn | Triad | Complex conjugation reverses the imaginary axis. |
| Phoenix | Resonance | Each step keeps a weighted memory of the preceding point. |
| Newton | Lotus | Newton iteration for a perturbed polynomial. Color shows the root and convergence rate. |
| Celtic | Lace | Fold the real part after exponentiation. |
| Magnet I | Tidal Lock | A rational map with a fixed point at one. |
| Perpendicular | Cathedral | Fold one coordinate, then reflect the other. |
| Buffalo | Copper Reef | Two folds create a network of sharp branches. |
| Sine Julia | Silk | Iterate the complex sine with a complex multiplier. |
| Spider | Arachne | The parameter evolves with the orbit. |
| White Buffalo | Jade arch | Fold both components of the powered point toward positive values. |
| Heart | Pistil | Fold the horizontal input before applying the power. |
| Celtic mirror | Raven | Reflect the powered real component and reverse the imaginary sign. |
| Perpendicular ship | Clay banks | Fold the imaginary input upward. |
| Quill | Petal ink | Force the real output of the power to the negative side. |
| Shark fin | Cinder | Fold the imaginary output downward. |
| Baroque | Ice flower | Fold the input into the lower right quadrant. |
| Alternator | Echo | Conjugate the input on alternate steps. |
| Duet | Sundial | Alternate the ordinary power and a two-axis fold. |
| Talisman | Contour | Alternate a real fold and an imaginary sign reversal. |
| Cubic braid | Vine | Add a linear term to the chosen power. |
| Memory | Fossil | Feed part of the previous point back into the orbit. |
| Inversion | Vitreous | Add an inverse term around the origin. |
| Lattice | Gates | Place two poles symmetrically about the origin. |
| Petals | Torch | Start each pixel as a Julia orbit and fold both input axes. |
| Mirror Julia | Hibiscus | Conjugate the Julia input at every step. |
| Glass coral | Rosarium | Add an inverse-square term to the Julia power. |
| Halley | Meridian | Use a damped root-finding step. Compare Basins and Classic. |

## Palette library

The first 12 palettes are the original set. The next 17 each have three additional editions. Mist lifts shadows, Nocturne darkens midtones and Solar shifts the channel balance. Each strip below follows the nine color stops in order.

| Palette | Stops |
| --- | --- |
| Boreal Tide | 050812 081934 115781 36d8ce e2fff1 ffbb77 bf5060 462152 11132d |
| Nebula | 080518 211052 623bbe bf80ff fff5ff ff91bb c44871 451b54 160e35 |
| Liquid Gold | 080706 22150c 82401c ffae3a fffed3 ffce72 c97725 57361c 1b1511 |
| Pacific | 03091b 021f48 145bbb 24b2ff e2ffff 68f6e8 038da3 13397a 111433 |
| Cherry Blossom | 120716 47152b ab3350 ff7484 fff5e9 ffc1ae c67ec9 603373 201733 |
| Emerald | 030f10 03302d 047253 00df85 f1ffd6 c5ff64 61a955 066a66 092632 |
| Solar | 120606 48102b a62129 ff6120 fffac2 ffde55 fd6e45 802745 2e0b29 |
| Ultraviolet | 06071b 161a51 373de2 8d6cff f9f5ff f674fe 8a23ae 4f177e 111432 |
| Bioluminescence | 000a0c 063448 038188 10eece f6fffb a7ffd5 0da8c1 034f78 022231 |
| Moonlight | 06080c 172137 4d596a aabccc ffffff e2ecf4 82879c 39394b 1b1b22 |
| VGA 90 | 000015 0000aa 0055ff 00ffff ffff55 ff5555 ff00ff 5500aa 00004a |
| Sunset | 090919 20204d 794b9d ff7085 fff4ba ffa761 d44a61 551b52 1f1641 |
| Sorbet | ffc9b0 fff3bf b9efc7 92ebee abb8fd e0b3fc ffaecc fff3dd f5ba94 |
| Cobalt | 030418 151f60 1f56d7 ffffff c3d3eb 090916 ffffff 8096bb 08144b |
| Glacier | 041126 10314f 537d9f a2c3d5 edffff 66c4bf 326868 0e2736 071332 |
| Kiln | 250906 7a2314 c95227 ff9761 fdd3ac fcf1db 9dc9e6 50799c 54312b |
| Poppy | 080505 a50d14 ff362b ffb931 fff1c4 640c14 0c0710 040408 070707 |
| Pearl | fffdf7 fbe6dc e6c4c6 d6adaf fff9ec ffffff e8d8d7 fff9ff fdf5e9 |
| Festival | 2c063b 9105bd ff18bd ff55bb fffc53 fffbc5 e69937 98125f 520b62 |
| Fir | 030609 10432a 00d855 a8ef9a fffffa fffbea dd1225 770315 000000 |
| Reef | 001520 005364 03b8bd 88ffff ffffee 19dce2 006d81 021821 010607 |
| Brocade | 0c1026 1a2b45 4c5873 a87443 fac574 fff3cb d9a664 714a36 192242 |
| Spectrum | ffffff ffffff 100f23 e21d53 ffd62c 29ce87 1765ed 1a0920 ffffff |
| Lava | 060204 17020a 570409 c50b02 ff3412 ffac28 ffe8b0 c3280b 1a0204 |
| Copper | 260b10 5e1805 9d3605 e06f04 ffad05 ffd785 a74a13 661e06 350b09 |
| Lichen | 0c1423 1a3044 375663 85a696 d0e0b7 f4f7cb 9cb39a 42555c 15202c |
| Orchid | 130526 321048 76267d cd5386 fe8784 ffd57c fffec2 913847 400d4b |
| Iris | 170945 3828ae 787dfa 49e9ec eaffff cea6ff f64297 8f2373 3b0c55 |
| Clay | 261a19 663430 c55d4c e69a69 f7d5aa f8f1dc 92b6aa 365659 192433 |
| Sorbet · Mist | ffdec6 fff8d1 dcf5d7 c9f3f3 d5d3fe f0d0fd ffcdda fff8e7 fad4b2 |
| Cobalt · Mist | 816359 8a748d 8f96e2 ffffff e1e4f1 846657 ffffff c0bece 846d7d |
| Glacier · Mist | 826b63 887f80 a9aeba d1dae1 f6ffff b3dad1 99a192 87796e 836d6b |
| Kiln · Mist | 92664c bd7756 e49463 ffbf8d fee4c3 fef6e5 cedeed a8acb8 aa7f66 |
| Poppy · Mist | 84644b d26956 ff8266 ffd46b fff6d5 b26856 866553 82634d 83654c |
| Pearl · Mist | fffef9 fdf0e6 f3dad6 ebccc5 fffbf1 ffffff f3e7e2 fffbff fef9ef |
| Festival · Mist | 966572 c864cf ff70cf ff96ce fffd83 fffdd5 f3c06f cc6c8c a9688e |
| Fir · Mist | 81654e 888a66 80e785 d3f5b6 fffffb fffdf0 ee6c62 bb6357 806147 |
| Reef · Mist | 806e5e 80948f 81d3cf c3ffff fffff3 8ce9ea 80a4a4 81705f 80654c |
| Brocade · Mist | 866b63 8d7c79 a6979a d3a978 fddb9b fff8da ecc88f b88f6e 8c7677 |
| Spectrum · Mist | ffffff ffffff 886a61 f17383 ffe667 94e1a9 8ba0f2 8d665e ffffff |
| Lava · Mist | 83624a 8b624f ab634e e26849 ff8154 ffcc64 fff1c6 e17a4f 8d624a |
| Copper · Mist | 936853 af704b ce824b f0a64a ffcc4b ffe6a7 d38f55 b3744c 9a684e |
| Lichen · Mist | 866d61 8d7f78 9b968f c2c8b3 e8eccb fafada ced0b6 a1968a 8a7567 |
| Orchid · Mist | 896463 996b7b bb78a1 e694a8 ffb5a6 ffe5a1 fffed3 c8847b a0697d |
| Iris · Mist | 8b6679 9c7ac5 bcaefb a4f1f1 f4ffff e7c8ff fb8ab4 c7779a 9d6885 |
| Clay · Mist | 937159 b3816a e29b7e f3c093 fbe5c2 fcf6e6 c9d2c2 9b9687 8c776c |
| Sorbet · Nocturne | c48488 c6ba97 6fb593 4ab4bc 5e79d5 9874de c26aa6 c6bdba b5706c |
| Cobalt · Nocturne | 000202 030c1e 082a88 c7d1e8 7895c1 010203 c7d1e8 37527b 010911 |
| Glacier · Nocturne | 010505 040f15 1b3c57 56819f aed1e5 29807a 0d2928 030a0b 010608 |
| Kiln · Nocturne | 040107 2c0518 77172a c14a4b c18f84 c2bab7 5289b3 193954 170b15 |
| Poppy · Nocturne | 000102 4e0220 bb0d36 c36637 c6b89d 1d0214 010203 000101 010101 |
| Pearl · Nocturne | c7cddd c0abb8 a1809a 8c667f c7c7ce c7d1e8 a599af c7c9e8 c3c1c9 |
| Festival · Nocturne | 060612 3c1380 b91595 bd2793 c7bc44 c7c69e 9f4834 420a36 140a2b |
| Fir · Nocturne | 000101 051108 0d8c14 5eb163 c7d1e1 c7c9cb 8b052e 280218 000000 |
| Reef · Nocturne | 010403 051d1c 0b7265 44d1d1 c7cfd0 0f9f95 072e2f 010503 000100 |
| Brocade · Nocturne | 010506 040c12 162134 572d2d bc7955 c6bba5 8f5845 28151e 040a11 |
| Spectrum · Nocturne | c7d1e8 c7d1e8 020406 920b3e c48636 11853b 0835a3 020308 c7d1e8 |
| Lava · Nocturne | 000001 020105 160111 6e0125 bb0931 c25835 c6aa88 6e0625 020005 |
| Copper · Nocturne | 050208 1a0212 49091e 94232b c25531 c49062 531121 1f0313 09010a |
| Lichen · Nocturne | 020506 050d12 0e1f26 3c5d59 88a086 b7c1a3 4f6a61 111e24 030709 |
| Orchid · Nocturne | 010408 080818 2a1143 7c215a be4161 c48d5c c7ca9b 3f102a 0c081c |
| Iris · Nocturne | 020712 0b1660 3045c7 1db1ab aad1e4 8267df af1b6f 3c0f41 0b0920 |
| Clay · Nocturne | 060409 200c1a 732036 9f4d4b b99181 bcbab8 476f6d 0d1e21 04090c |
| Sorbet · Solar | dab8e6 ffe6ee fffdc5 ffffb9 ffffcf fffff2 ffecf6 fffaf8 cda0d6 |
| Cobalt · Solar | 04120a 416231 89d761 ffffff ffffda 634817 ffffff b4c697 10391d |
| Glacier · Solar | 0d1f0f 4c5c28 b4be73 ffffbc fffffd fff78c 9b914a 44481f 0f2815 |
| Kiln · Solar | 12071b 642f5d bd5e9c ffa8d6 fff3ed fffffb ffffbc 91a76c 3c2d47 |
| Poppy · Solar | 060507 63287b bb58c2 ff93c7 fffff6 824854 4d3714 291d09 070707 |
| Pearl · Solar | fef9fc fff6f5 ffefe3 ffe5d3 ffffff ffffff ffffea ffffff f8edf7 |
| Festival · Solar | 122a31 5799a3 a6b2f1 e5d1f3 ffc4d2 fffff6 f680b5 625d8a 224657 |
| Fir · Solar | 050805 58481c d7a822 ffebad ffffff ffffff 9748a9 4d265c 000000 |
| Reef · Solar | 0e1c0a 5e7524 c3e546 ffffb8 ffffff f7ff63 8fa430 363510 040703 |
| Brocade · Solar | 0f1f14 4b532c 999460 de8991 ffc9d9 fffff8 fba3bb 7c5362 1f3826 |
| Spectrum · Solar | ffffff ffffff 54461d b678be ff9dc6 f3d451 91eb63 342f20 ffffff |
| Lava · Solar | 030305 2e1e17 633145 a03b90 d658bd ff88c4 ffebed 7f2b8c 0a0313 |
| Copper · Solar | 140e1f 532245 9b3e74 ed5ca3 ff75b9 ffd5e1 ac4e7f 5a244b 180a27 |
| Lichen · Solar | 111e13 4e542b 91884c f5d194 ffffd2 fffff0 f0cba3 74704e 1c281c |
| Orchid · Solar | 091b19 404d3d 848b7f d4acc0 ffc0e1 ffcfdf fffff3 7a597d 1d3744 |
| Iris · Solar | 0d3226 529a62 c0fba9 ffff87 fffffb ffffe7 c0a5df 6b708a 1b3e43 |
| Clay · Solar | 1e1922 694859 c37ba5 ffafc7 fff2e9 fffff8 efd7a1 716e45 202e21 |

## Atlas index

Use Atlas to search by the names below. The numbers follow the previous and next buttons, starting with Spiral Tide. The opening scene is Supernova. A suffix marks an alternate edition.

| No. | Scene | Formula | Finish | Palette |
| --- | --- | --- | --- | --- |
| 001 | Spiral Tide | Julia | Classic | Boreal Tide |
| 002 | Glass Garden | Mandelbrot | Classic | Nebula |
| 003 | Lotus | Newton | Classic | Liquid Gold |
| 004 | Archipelago | Burning Ship | Classic | Pacific |
| 005 | Constellation | Julia | Classic | Cherry Blossom |
| 006 | Resonance | Phoenix | Classic | Bioluminescence |
| 007 | Triad | Tricorn | Classic | Ultraviolet |
| 008 | Lace | Celtic | Classic | Sunset |
| 009 | Blue Orbit | Julia | Classic | Pacific |
| 010 | Stained Glass | Newton | Classic | Emerald |
| 011 | Sea Valley | Mandelbrot | Classic | Boreal Tide |
| 012 | Double Helix | Julia | Classic | Liquid Gold |
| 013 | Tidal Lock | Magnet I | Classic | Pacific |
| 014 | Cathedral | Perpendicular | Classic | Liquid Gold |
| 015 | Copper Reef | Buffalo | Classic | Sunset |
| 016 | Silk | Sine Julia | Classic | Nebula |
| 017 | Arachne | Spider | Classic | Bioluminescence |
| 018 | Ribbon coast | Mandelbrot | Chrome | Cobalt |
| 019 | Salt terraces | Mandelbrot | Paper contours | Glacier |
| 020 | Saffron delta | Mandelbrot | Elevation | Kiln |
| 021 | Silk road | Julia | Paper contours | Sorbet |
| 022 | Burnished star | Tricorn | Gold leaf | Brocade |
| 023 | Ink garden | Mandelbrot | Prism | Spectrum |
| 024 | Magma drift | Julia | Embers | Lava |
| 025 | Snow lines | Celtic | Etching | Pearl |
| 026 | Jade arch | White Buffalo | Elevation | Lichen |
| 027 | Pistil | Heart | Ribbons | Fir |
| 028 | Raven | Celtic mirror | Silk stripes | Cobalt |
| 029 | Clay banks | Perpendicular ship | Paper contours | Clay |
| 030 | Petal ink | Quill | Stained enamel | Festival |
| 031 | Cinder | Shark fin | Elevation | Copper |
| 032 | Ice flower | Baroque | Opal | Glacier |
| 033 | Echo | Alternator | Pearl | Iris |
| 034 | Sundial | Duet | Gold leaf | Brocade |
| 035 | Contour | Talisman | Paper contours | Sorbet |
| 036 | Vine | Cubic braid | Woodcut | Lichen |
| 037 | Fossil | Memory | Velvet | Kiln |
| 038 | Vitreous | Inversion | Porcelain | Cobalt |
| 039 | Gates | Lattice | Orbit rings | Reef |
| 040 | Torch | Petals | Cross trap | Poppy |
| 041 | Hibiscus | Mirror Julia | Ribbons | Orchid |
| 042 | Rosarium | Glass coral | Porcelain | Cobalt |
| 043 | Meridian | Halley | Basins | Brocade |
| 044 | Chrysalis | Julia | Stained enamel | Festival |
| 045 | Night wire | Julia | Electric | Reef |
| 046 | Origami | Burning Ship | Paper contours | Copper |
| 047 | Paper wings | Mandelbrot | Etching | Pearl |
| 048 | Azulejo | Newton | Chrome | Cobalt |
| 049 | Halo | Magnet I | Orbit rings | Spectrum |
| 050 | Seahorses | Mandelbrot | Silk stripes | Reef |
| 051 | Velour | Julia | Velvet | Orchid |
| 052 | Winter sun | Tricorn | Elevation | Brocade |
| 053 | Lacquer | Mandelbrot | Cross trap | Poppy |
| 054 | Electric fern | Spider | Electric | Iris |
| 055 | Iron rose | Halley | Gold leaf | Poppy |
| 056 | Mosaic | Julia | Woodcut | Clay |
| 057 | Chiffon | Sine Julia | Ribbons | Sorbet |
| 058 | Supernova | Mandelbrot | Paper contours | Sorbet |
| 059 | Aquifer | Mandelbrot | Elevation | Glacier |
| 060 | Parchment | Perpendicular | Etching | Pearl |
| 061 | Ribbon coast · Tide | Mandelbrot | Ribbons | Iris · Solar |
| 062 | Salt terraces · Flame | Mandelbrot | Ribbons | Lava · Mist |
| 063 | Saffron delta · Veil | Mandelbrot | Velvet | Fir · Nocturne |
| 064 | Silk road · Aurora | Julia | Embers | Kiln · Solar |
| 065 | Burnished star · Grove | Tricorn | Paper contours | Sorbet |
| 066 | Ink garden · Prism | Mandelbrot | Velvet | Copper · Mist |
| 067 | Magma drift · Relic | Julia | Chrome | Lava |
| 068 | Snow lines · Bloom | Celtic | Chrome | Poppy · Solar |
| 069 | Jade arch · Tide | White Buffalo | Elevation | Lichen |
| 070 | Pistil · Flame | Heart | Chrome | Lichen · Mist |
| 071 | Raven · Veil | Celtic mirror | Orbit rings | Brocade · Nocturne |
| 072 | Clay banks · Aurora | Perpendicular ship | Ribbons | Pearl · Solar |
| 073 | Petal ink · Grove | Quill | Prism | Spectrum |
| 074 | Cinder · Prism | Shark fin | Ribbons | Copper |
| 075 | Ice flower · Relic | Baroque | Stained enamel | Spectrum · Nocturne |
| 076 | Echo · Bloom | Alternator | Opal | Reef |
| 077 | Sundial · Tide | Duet | Basins | Glacier · Mist |
| 078 | Contour · Flame | Talisman | Silk stripes | Iris |
| 079 | Vine · Veil | Cubic braid | Electric | Lava · Nocturne |
| 080 | Fossil · Aurora | Memory | Pearl | Sorbet |
| 081 | Vitreous · Grove | Inversion | Basins | Kiln · Mist |
| 082 | Gates · Prism | Lattice | Gold leaf | Clay · Mist |
| 083 | Torch · Relic | Petals | Porcelain | Fir |
| 084 | Hibiscus · Bloom | Mirror Julia | Paper contours | Reef · Solar |
| 085 | Rosarium · Tide | Glass coral | Electric | Poppy · Mist |
| 086 | Meridian · Flame | Halley | Woodcut | Sorbet · Nocturne |
| 087 | Chrysalis · Veil | Julia | Elevation | Lichen · Nocturne |
| 088 | Night wire · Aurora | Julia | Silk stripes | Brocade · Solar |
| 089 | Origami · Grove | Burning Ship | Elevation | Copper |
| 090 | Paper wings · Prism | Mandelbrot | Cross trap | Cobalt · Nocturne |
| 091 | Azulejo · Relic | Newton | Chrome | Cobalt |
| 092 | Halo · Bloom | Magnet I | Gold leaf | Spectrum · Solar |
| 093 | Seahorses · Tide | Mandelbrot | Opal | Festival · Mist |
| 094 | Velour · Flame | Julia | Ribbons | Orchid |
| 095 | Winter sun · Veil | Tricorn | Gold leaf | Brocade |
| 096 | Lacquer · Aurora | Mandelbrot | Gold leaf | Poppy |
| 097 | Electric fern · Grove | Spider | Woodcut | Fir · Mist |
| 098 | Iron rose · Prism | Halley | Ribbons | Kiln · Nocturne |
| 099 | Mosaic · Relic | Julia | Elevation | Clay |
| 100 | Chiffon · Bloom | Sine Julia | Chrome | Copper · Solar |

