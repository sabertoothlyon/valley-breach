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

## Enclosures & hatching

Gameplay follows Parkbreach: preset enclosures (Small $4,500 / Medium
$8,000 / Large $14,000) placed with a tap — no fence drawing. Pick a
species and tap inside a paddock to hatch it there. Capacity and
dangerous-species rules use the enclosure size; fence integrity,
upgrades, storms, breaches and recapture work as in Parkbreach.

## Full Parkbreach port
- **47 species** from Parkbreach (herbivores, pack hunters, apex, hybrids,
  flyers that circle their pen, marine species that swim Mōliʻi Pond),
  with herd cohesion, grazing/sleep cycles, stalk pauses and fence-testing.
- **Ranger station** (cheaper recapture, slower fence decay) and
  **Research lab** (unlocks hybrids; apex need a contract or research).
- **10 contracts**, including herd, sky & sea, research and full-valley goals.
- **🚶 FPS Roam**: first-person walk (WASD/arrows + drag look, Shift sprint,
  `?fps` deep link). When a dinosaur breaches, FPS becomes the **escape
  phase**: carnivores stalk and charge you — tranq the escapee (3 hits,
  aim with the crosshair) for a bonus, or black out trying.
- **9 Easter eggs** hidden around the valley (Jeep #12, Barbasol can,
  East Dock sign, Explorers #04/#05, Jeep #18, unfinished visitor center,
  triceratops field, maintenance shed) — walk/drive/fly near one to find it.
