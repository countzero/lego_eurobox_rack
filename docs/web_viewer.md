# Web viewer

The web viewer shows the rack in 3D in the browser. It is one self-contained
file, `web/dist/index.html`, that opens by double-click and makes no network
request. The published copy is at
<https://countzero.github.io/lego_eurobox_rack/>.

## What it does

- Orbit, pan and zoom with mouse or touch (three.js `OrbitControls`).
- A toolbar of icon buttons at the top right, in this order: Reset
  (`rotate-left`) returns the view, closes the boxes and sets the ColorClips
  back to the current colours of `design/rack.json`, and puts an exploded
  rack together; Colours (`palette`) shows or hides the ColorClips panel
  (*ColorClips* below), which is hidden at the start on every screen; Explode
  (`bomb`) draws the rack apart or puts it together (*Exploded view* below);
  Full screen (`expand`, `compress` while full screen) is shown only on a
  touch screen (*Controls* below).
- The title at the top left is a link to the repository on GitHub, drawn as a
  panel as tall as the toolbar buttons. The buttons and the title are 80 %
  white, so the scene shows faintly through them. Below it a status line shows
  only while the model loads or when it fails to load.
- The view turns about the middle of the rack: the centre of the frame and
  the top plate (glTF extras `kind: "frame"` and `kind: "plate"`).
- Hovering a box shows "Open" or "Close". A click or tap pulls the box out to
  the side that was clicked: on its front half to the front, on its back half
  to the back (the rack is open at the back). A second click pushes it back.
  The inserts and the ColorClip rings move with the box. A model without
  `sides` pulls to the front only.
- The top plate is always shown; there is no toggle. The rack has no
  panels, so the inside is always visible.
- The shading is drawn to match the Blender renders: the tone mapping is
  Blender's AgX with the renders' look "AgX - Punchy" (`build_rack.py`),
  ported to a shader in `web/src/agx.js`, and the light is an environment map
  built in the page from three.js `RoomEnvironment` (no file, so it works
  offline). three.js's own AgX is not used: it is Troy Sobotka's earlier AgX
  without looks and shows the boxes washed out beside the renders. The port
  evaluates AgX's curves at the grid points of Blender's LUTs and interpolates
  between them as OpenColorIO does, so it stays within 1/255 of Blender's
  output without shipping the LUT files. The plate's plywood is a procedural texture
  computed in the browser from the plate's glTF extras `plywood` (grain and
  ply colours), so it follows the Blender material without an image file.
- The look follows [Web Awesome](https://webawesome.com) (MIT): its default
  theme and native styles are bundled as CSS only, with native buttons and
  Web Awesome classes and tokens and no web components, fonts or icons
  fetched from the network. Headings keep Web Awesome's heading weight,
  tooltips and the box hint its tooltip tokens, and keys its `kbd` style; the
  page text is `--wa-font-size-s` (14 px) instead of the body's 16 px, since
  it is a compact tool over a 3D view.

## Exploded view

Explode moves every node that carries a glTF extra `explode` from its place
by its offsets, one per step and the steps one after the other (glTF axes, in
its parent's space), over 1.8 s with the boxes' easing, and back. The offsets
come from `rack.json` → `explode` through the Blender drivers
(`docs/design.md` → *Contracts*). First the boxes slide straight out to the
front, then their levels spread apart upwards, so none passes through the rack;
then the castor plates, the frames, the top bars and the plate move up, the
front and the
back frame apart, the angles towards the middle of their bay, every screw out
of its hole, every nut and washer the other way, the end caps out of the
bars, the inserts up out of their boxes and the rings off the handles.

- Open boxes close first; a box's pull and the explode offset add up.
- While exploded, hovering a box shows "Assemble", and a click on a box, Enter
  or Space puts the rack together.
- The camera fits the exploded rack when it explodes and the assembled one
  when it comes back, keeping its direction. The ground and the sun's shadow
  are sized for the exploded rack from the start.
- Under `prefers-reduced-motion` the move ends in the frame it starts.

## ColorClips

The panel picks the ColorClip colour of each level; all three boxes of a level
take it, on both handles.

- One row per level, L6 at the top, each with the nine colours aidB sells as
  swatches (`rack.json` → `color_clips.colours`), named in English by their
  `name` (for example "Light green"). The order list adds the article number.
- There are no presets; "Reset" sets the colours of `color_clips.levels`, the
  ones the model and the parts list use.
- Below the rows: the weakest step between two neighbouring levels of
  different colour (CIEDE2000, marked below 20, where two levels are hard to
  tell apart) and the packs to order per colour with their article numbers.
- The choice lives in the URL fragment as `#c=` and four base64url characters
  (`A`–`Z`, `a`–`z`, `0`–`9`, `-`, `_`). Each level is its index in
  `Object.keys(color_clips.colours)` (0 to 8); the six indices form one
  base-9 number with L1 as the lowest digit (9⁶ = 531441 > 64³, < 64⁴),
  written big-endian in base64url. Example: blue, turquoise, turquoise,
  purple, purple, purple (3, 4, 4, 2, 2, 2) gives
  3 + 4·9 + 4·81 + 2·729 + 2·6561 + 2·59049 = 133041, that is `#c=Agex`.
  The width follows the number of levels in `rack.json`, so a link of three
  characters from the five-level rack before roadmap 0025 is ignored.
- The current colours of `rack.json` write no fragment at all, so a plain
  link and "Reset" show them. Any other pick rewrites the fragment without a
  history entry; a link with a fragment opens with that choice, and an edited
  fragment applies at once.
- The old form `#clips=<L1>,<L2>,<L3>,<L4>,<L5>,<L6>` with the keys of
  `color_clips.colours`, for example
  `#clips=blue,lightgreen,lightgreen,purple,purple,purple`, still opens and is
  rewritten to `#c=`. A fragment that does not decode to six known colours
  is ignored and the panel starts at the current colours. The fragment never
  leaves the browser, so the link works on GitHub Pages and offline alike.
- The picker only previews: it changes neither `rack.json` nor the model. The
  screen colours are read from aidB's photos (`UNVERIFIED`), so the real rings
  may differ.

## Controls

The buttons are native `<button>` elements with Font Awesome Free icons,
named by `aria-label`; Colours carries `aria-expanded` and `aria-controls`,
Explode and Full screen `aria-pressed` under a constant name. A tooltip on
hover and on keyboard focus shows the name and key ("Reset Esc", "Colours C",
"Explode E"). Each button is 2.75rem (about 44 px) square.

| Input                         | Where                                | Does                                             |
| ----------------------------- | ------------------------------------ | ------------------------------------------------ |
| Esc                           | anywhere                             | hides a hint, closes the panel or resets (below) |
| C                             | the view or a toolbar button focused | shows or hides the ColorClips panel              |
| E                             | the view or a toolbar button focused | draws the rack apart or puts it together         |
| Arrow keys                    | the view focused                     | move the box cursor over levels and columns      |
| Enter or Space                | the view focused                     | pulls the box out to the front or pushes it back |
| Shift+Enter                   | the view focused                     | pulls the box out to the back                    |
| Shift+arrow keys              | the view focused                     | turn the view by 15°                             |
| `+` and `−`                   | the view focused                     | zoom in or out by a factor of 1.25               |
| Click or tap on a box         | the view                             | opens or closes it at once                       |
| Click or tap off the boxes    | left or right third of the view      | turns the view 45° to that side, after 300 ms    |
| Double click or tap off a box | the view                             | centres the view on that point and zooms in      |

- Esc first hides a shown tooltip or box hint; else, with the focus in the
  ColorClips panel, closes it and returns the focus to Colours; else resets.
- The box cursor is the hover highlight; Left and Right follow the screen, also
  when the rack is seen from behind. Each step is announced ("Level 3,
  column 2, closed").
- In full screen the browser takes the first Esc to leave full screen.
- Full screen shows only where the screen is touch (`pointer: coarse`) and the
  browser grants full screen to the page (`document.fullscreenEnabled`).
  iPhone Safari grants it only to video, so the button is not shown there; a
  desktop has F11.
- The single click waits 300 ms so that it is not the first half of a double
  tap; Reset zooms back out.

How the page meets WCAG 2.2 Level AA, and how that is checked, is in
`docs/accessibility.md`.

## Building

```powershell
npm --prefix web ci
npm --prefix web run build   # writes web/dist/index.html
npm --prefix web run watch   # rebuilds on every change to web/src or the model
```

`web/build.mjs` bundles three.js, Web Awesome's CSS, `web/src/main.js` and the
model with esbuild into `web/dist/index.html`. `web/src/clips.js` imports
`color_clips`, `levels`, `inserts` and `frame` from `design/rack.json`, which
esbuild inlines, so a change there needs a rebuild:

- The model is inlined deflated (`deflate-raw` from `node:zlib`); the browser
  unpacks it with `DecompressionStream` before `GLTFLoader.parse`. The build
  stops when `web/rack.glb` deflated exceeds 110 kB (`MODEL_LIMIT_KB`; not
  checked for a `RACK_GLB` stand-in).
- Inside the file the meshes are compressed with `KHR_meshopt_compression`,
  which three.js's `MeshoptDecoder` (`three/addons/libs/meshopt_decoder.module.js`,
  a WebAssembly module inlined in the script) unpacks during the parse.
- `web/src/style.css` imports Web Awesome's `themes/default.css` and
  `native.css` from `node_modules`; esbuild inlines them. They reference no
  remote font or icon (their icons are inline SVG data URIs).
- The favicon is inlined as a data URI.
- The toolbar icons are Font Awesome Free 7.3.1 SVGs (icons CC BY 4.0),
  inlined through esbuild's `text` loader for `.svg`.
- The licences of three.js, Web Awesome and Font Awesome Free, and the notice
  of meshoptimizer, whose decoder three.js ships, go into an HTML comment.
- A literal `</script` in the bundle is escaped.

The model is `web/rack.glb`, exported by `blender/export_web.py` from the
`rack.blend` that `blender/build_rack.py` writes (step 0003).
The build stops with a message if it is missing. The environment variable
`RACK_GLB` points the build at another file, for example a stand-in model:

```powershell
$env:RACK_GLB = 'D:\path\to\standin.glb'
npm --prefix web run build
Remove-Item env:RACK_GLB
```

## The model contract

The viewer relies only on the node names and extras of `docs/design.md` →
*Contracts* → *Model objects and the web export*:

| Read from                   | Used for                                                         |
| --------------------------- | ---------------------------------------------------------------- |
| `kind: "box"`               | the clickable boxes                                              |
| `level`, `column`, `class`  | the ColorClip level of a box                                     |
| `travel`                    | how far a box moves                                              |
| `pull_axis`                 | the direction towards the front (`[0, 0, 1]`, glTF +z)           |
| `sides`                     | the sides a box pulls out to, `["front", "back"]` (schema 3)     |
| `kind: "plate"`, `plywood`  | the top plate, always shown, and its procedural plywood          |
| `kind: "clip"`              | the rings the ColorClips panel recolours                         |
| `kind: "fastener"`, `"cap"` | screws, nuts, washers and end caps, which a click passes through |
| `explode`                   | the node's move in the exploded view                             |
| scene extras `outer_mm`     | the scene framing                                                |

A screw, nut, washer or cap carries its extras on its glTF mesh, not on its
node; `GLTFLoader` merges them into the object's `userData`. The model needs
`KHR_mesh_quantization` (16-bit positions, 8-bit normals) and
`KHR_meshopt_compression`, which three.js's `GLTFLoader` reads once
`setMeshoptDecoder` has given it the decoder.

The inserts and the ColorClip rings are children of their box node, so moving
the box node moves them too. The viewer clones the materials under every box,
so recolouring the rings of one level leaves the other levels alone. A change to these names or extras needs a change
to `web/src/main.js`.

## Publishing

`.github/workflows/pages.yml` runs on every push to `main`, which happens at
every release (`docs/releases.md`), and on demand. It runs `npm ci` and
`npm run build` in `web/` with the committed `web/rack.glb` (Blender does not
run in CI) and deploys `web/dist` to GitHub Pages through the `github-pages`
environment, which accepts only `main`.

## Performance

The viewer draws a frame only when something changed, and draws it in one of
two ways (`web/src/view.js`, the render loop in `web/src/main.js`):

- **Moving**: while the camera, a box or a view change is in motion, and on a
  resize, each frame is drawn with 4× MSAA into a half-float target at a
  pixel ratio of at most 1, then stretched onto the canvas. Pixel count costs
  most on an integrated GPU, so the samples per pixel are kept and the pixels
  are cut.
- **Still**: once nothing moves, the first frame restarts a TAA accumulation
  (three.js `TAARenderPass`) at the screen's own pixel ratio, and each further
  frame adds one jittered sample until 32 are gathered. After that nothing is
  drawn until the next change, so an idle page costs no GPU time.
- The canvas has no MSAA of its own and keeps its size between moving and
  still frames; it only receives finished frames, and resizing it per frame
  would stall.
- On a touch screen (`pointer: coarse`) the still frame is drawn at a pixel
  ratio of at most 1 too, to spare a phone's GPU.
- The sun's shadow map is redrawn only when something that casts a shadow may
  have changed: a box sliding, the model loading or a requested frame, not on
  every camera move.
- A change that is not a motion (a highlight, a ring colour, the model
  loaded) requests a frame through `web/src/redraw.js`; the loop takes the
  request and starts a new still frame.
- The orbit has no damping, so the view stops with the hand and no frames are
  drawn for a glide after it. The middle mouse button pans (the wheel already
  zooms).
- With `prefers-reduced-motion` set, the camera and box tweens finish in one
  frame.

## Browser requirement

The viewer needs WebGL, WebAssembly (for the meshopt decoder) and
`DecompressionStream` with the `deflate-raw` format: Chrome and Edge 103 or
later, Firefox 113 or later, Safari 16.4 or later.
