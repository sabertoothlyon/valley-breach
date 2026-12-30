# Valley Breach — Parkbreach in Kualoa Valley

The actual [Parkbreach](https://sabertoothlyon.github.io/parkbreach/) game —
its dinosaur models, UI, species roster, contracts, research, rides, guests,
storms, FPS breach escape and hidden Easter eggs — with only the map swapped:
the [KDLP](https://sabertoothlyon.github.io/kdlp/) USGS 3DEP 1 m lidar terrain
(HI_NOAAMauiOahu_2020_B20, U.S. public domain, aggregated to a 20 m grid) of
Kualoa Ranch.

The Parkbreach 42×42 build grid sits empty on a flattened north Kaʻaʻawa
Valley plateau, so every Parkbreach system keeps its flat-ground behaviour,
while the full valley rises around it at near-true scale: Koʻolau pali, the
yellow ridge-crest ranch boundary to Puʻu ʻŌhulehule, ranch roads and tour
stops, Mōliʻi Pond, Mokoliʻi and Kāneʻohe Bay, with a Kualoa minimap and
compass. Zoom right out to see the whole property shape.

Live: https://sabertoothlyon.github.io/valley-breach/

## Play
- Build pens, stock dinosaurs, keep visitors happy, take contracts, grow
  your rating and make the park pay — exactly as in Parkbreach.
- Lakes and hills are player-built Parkbreach tiles; the valley starts empty.
- Roam the park in first person, and survive the breach when the storm hits.
- Park saves to localStorage (separate from Parkbreach's save).

Three.js r128 and its postprocessing examples are vendored in `assets/`
(same versions Parkbreach loads from CDN) so the game also runs offline of
the CDN. `assets/dem.bin` is the gzipped KDLP elevation grid.

## Library dinosaurs

T. rex, Velociraptor, Triceratops, Stegosaurus, Brachiosaurus,
Spinosaurus, Pteranodon and the marine plesiosaurs (Mosasaurus,
Tylosaurus, Elasmosaurus and kin) use the static CC0 models from Andy's
[rigged-models library](https://sabertoothlyon.github.io/rigged-models/)
(Grab3D source, decimated to ~24k triangles), vendored in
`assets/models/` and lazy-loaded per species over the procedural
placeholder, which remains the fallback. They are animated procedurally:
gait bob/roll, vertex-shader tail/head sway, wing-flap bend, swim
undulation and roar pitch. Other species keep their Parkbreach models.
