# Valley Breach — Kualoa Dinosaur Park

Build a dinosaur park in the real Kualoa valley. Terrain is the USGS 3DEP
1 m lidar DEM (HI_NOAAMauiOahu_2020_B20, U.S. public domain) aggregated to a
20 m grid, with the ridge-crest ranch boundary to Puʻu ʻŌhulehule, Mōliʻi
Pond, Mokoliʻi, dense low-poly forest, minimap and compass — the KDLP look,
with Parkbreach-style park mechanics instead of tours.

## Play
- **Enclosure**: tap valley floor to place a circular paddock (120/170/230 m).
- **Hatch**: pick a species (Compsognathus → T. rex), tap inside a paddock.
  Appeal draws guests; danger tests fence integrity.
- **Viewing / Power / Food**: decks multiply income; fences need power;
  hungry dinosaurs get restless.
- **Contracts**: accept and complete for cash and rating.
- **Breaches**: weak fences, power/food shortfalls and trade-wind storms can
  let dinosaurs escape. Tap an escaped dinosaur in Look mode to recapture.
- **Drone / Truck**: fly or drive the valley. God view: drag orbit,
  pinch/scroll zoom, WASD / two-finger pan.
- Park saves to localStorage automatically.

Live: https://sabertoothlyon.github.io/valley-breach/

## Fences & hatchery
Enclosures are hand-drawn: tap posts or drag-draw a polygon, undo/cancel,
then Close & Build. Cost is $7 per metre of fence plus an $800 gate (red
gate posts, crossbar and door on the first edge). Capacity and dangerous-
species rules use the polygon's real area; dinosaurs are contained by the
polygon, and the minimap draws your fence shape.

Dinosaurs are not spawned in paddocks. Eggs incubate at the Hatchery, a
transport truck drives the crated dinosaur to the paddock gate, and it is
released just inside.
