# Map Generation

### Map Generation Flags

Map generation flags are used to tell the generator how to handle deciding whether a stage or child stage of generation should be executed.

| Stage                                                                     | Description                                                                                                                                                                                                                         |
|---------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![EVALUATE](https://shields.io/badge/EVALUATE-40BE46)                     | Execution of this stage runs and outputs its generative values.                                                                                                                                                                     |
| ![EVALUATE_ALL](https://shields.io/badge/EVALUATE__ALL-1b9e21)            | Ignore the execution flags of children and run ![EVALUATE](https://shields.io/badge/EVALUATE-40BE46) on them following the parent.                                                                                                  |
| ![DEFER:<STEP_NAME>](https://shields.io/badge/DEFER:<STEP__NAME>-dbc730)  | Defer the execution of this stage into it's own threaded context until another is done. Useful for swapping order if necessary. This will behave like ![EVALUATE_ALL](https://shields.io/badge/EVALUATE__ALL-1b9e21) when executed. |
| ![BAKED_DATA](https://shields.io/badge/BAKED__DATA-3094db)                | Execute the stage and save its output to the SaveGameSystem so that it can be baked into the scene on save. This stage will never be executed on loading an existing save.                                                          |
| ![PASS](https://shields.io/badge/PASS-d99c3b)                             | Ignore the current stage and move to its first child.                                                                                                                                                                               |
| ![PASS_ALL](https://shields.io/badge/PASS__ALL-bd8226)                    | Pass this and all child stages.                                                                                                                                                                                                     |
| ![DO_IF_<CONDITION>](https://shields.io/badge/DO__IF__<CONDITION>-8d51b0) | A special flag which is a function that accepts a bool or lambda which evaluates to one. If true, the stage executes, otherwise passes.                                                                                             |

> [!TIP]
> A special ![ORDER(n)](https://shields.io/badge/|ORDER(n)-e3e3e3) operator may be added to any flag, where `n` is the place in the queue with which to execute. The first default stage has an order of `0` and each stage increments by `10`. This is mostly useful for modding to allow stages to insert anywhere arbitrarily. There is one limitation in that the order is only respected within it's parent's execution context. A child stage starts its own order at `0` and can't be shifted outside of its parent.

> [!IMPORTANT]
> `DEFER` starts its own bifurcated worker thread. This means that it is no longer aware of generative passes following its deferring and exists to help with parallelizing stages which no longer care about what the rest of the generation is doing. If you need to change the order without changing thread context, use the `|ORDER` modifier.

## Step 0: `CONFIGURE_GAME`

| Flag Name        | On New Game                                           | On Save Game                                          | Order |
|------------------|-------------------------------------------------------|-------------------------------------------------------|-------|
| `CONFIGURE_GAME` | ![EVALUATE](https://shields.io/badge/EVALUATE-40BE46) | ![EVALUATE](https://shields.io/badge/EVALUATE-40BE46) | `0`   |

1. Load the scene from disk, either as a fresh copy for a new map or from disk.
2. If this is a new game, merge the player defined configurations into the scene.
3. Reload all computed values, ensuring they are either the same, or if flagged, update the existing scene.
4. Determine generation flags so that the generation process only executes math it needs to. New maps always do a full generation.
5. Load any custom stages from modded content and place them at the end of generation.
6. Load any custom flags from modded content and apply using their rules. 
7. Evaluate execution order tree of generation stages.
8. Initialise scene and begin generation.

## Step 1: `PLANETARY_CLIMATE`
                                                                                                               
| Stage Name          | On New Game                                    | On Save Game                                   | Order |
|---------------------|------------------------------------------------|------------------------------------------------|-------|
| `PLANETARY_CLIMATE` | ![PASS](https://shields.io/badge/PASS-d99c3b)  | ![PASS](https://shields.io/badge/PASS-d99c3b)  | `10`  |

`<Task does nothing>`

### Step 1.a: `PRECESSIONAL_CLIMATE`

| Stage Name             | On New Game                                                | On Save Game                                   | Order |
|------------------------|------------------------------------------------------------|------------------------------------------------|-------|
| `PRECESSIONAL_CLIMATE` | ![BAKED_DATA](https://shields.io/badge/BAKED__DATA-3094db) | ![PASS](https://shields.io/badge/PASS-d99c3b)  | `0`   |

Builds latent `Sandbox.GameData.MapConfig` computed properties which refer to global climate data. This data is mostly related to orbital mechanics and so can be baked into save data.

1. Derive `AverageGlobalTemperature` as a `float` representing one of the climate pinning constants.
2. Derive `GeneticDiversity` between `0f -> 1.0f` to as a pinning constant to cap how much life can exist on the world.
3. Derive `PlanetaryAlbedo` between `0f -> 1.0f` which determines how much solar radiation reflects off the surface.
4. Derive `ClimateLapseRate` between `-1f -> 1.0f` to determine how climatic factors falloff toward the poles. Positive values are "colder", negative are "hotter". Values should only be positive where the orbital equator shifts 45 degrees above the rotational equator.

### Step 1.b: `ALTITUDE_CLIMES`

| Stage Name        | On New Game                                                | On Save Game                                  | Order |
|-------------------|------------------------------------------------------------|-----------------------------------------------|-------|
| `ALTITUDE_CLIMES` | ![BAKED_DATA](https://shields.io/badge/BAKED__DATA-3094db) | ![PASS](https://shields.io/badge/PASS-d99c3b) | `10`  |

Determines what sort of climatic regions will appear at certain altitude thresholds. Stored in `Sandbox.GameData.MapConfig`

1. Find `SeaElevation` value based on how hot and arid the planet is. It defaults to `0` and tends toward minimum or maximum (`+-256`) altitude, depending.
2. Find `SnowElevation` based on where the sea level sits and how that would affect land temperatures. Begins at a default of `144` and refers to being at the equator. This lowers predictably as latitude rises.
3. Derive how `SnowElevation` will fall off with increasing latitude and save a `SnowElevationDropOff`.
4. Calculate `ElevationTreeDropOff` which determines how far the tree-line is below `SnowElevation`. This is governed by `ClimateLapseRate` and `AverageGlobalTemperature`.

### Step 1.c: `LATTITUDE_CLIMES`

| Stage Name         | On New Game                                                | On Save Game                                  | Order |
|--------------------|------------------------------------------------------------|-----------------------------------------------|-------|
| `LATTITUDE_CLIMES` | ![BAKED_DATA](https://shields.io/badge/BAKED__DATA-3094db) | ![PASS](https://shields.io/badge/PASS-d99c3b) | `20`  |

Create horizontal banding regions which determine the types of climates that will generate most strongly within their bounds.

1. Considering the `PlanetInclination` and `AverageGlobalTemperature`/`PlanetaryAlbedo`, determine `HorizontalClimateOffset` (`-1.0f` -> `1.0f`). The further away from zero, the more south/north lines are effected, and it will affect all lines on the relevant hemisphere.
2. Derive `TropicLine` between `0f -> 1.0f` to set values on how far the tropic lines are from the equator (`0f`) to the pole (`1.0f`).
   a. If `TropicLine` is below 0.6, create a proportionate `ArcticLine` from the pole.
   b. If `TropicLine` goes above 0.6, create a proportionate `ArcticLine` out from the equator. This will negate a `ArcticLine`
   c. If `TropicLine` is absolute 0, create a `BorealHellLine` near the pole.
   d. If `TropicLine` is exactly 1, create a `ScorchLine` near the equator.
3. In either of the above scenarios, create `TerminalZoneLines` which indicate a small band where temperate climes can exist. Up to two can exist, one for each hemisphere. Depends.
4. If we have `TerminalZoneLines`, the zones between it and `BorealHellLine` or `GlassLine` become a `GradientZone` where biomes distribute based on the delta of temperatures between a `TerminalZone` and it's hot/cold outer limits.

## Step 2: `CONTINENTS`

| Stage Name    | On New Game                                    | On Save Game                                   | Order |
|---------------|------------------------------------------------|------------------------------------------------|-------|
| `CONTINENTS`  | ![PASS](https://shields.io/badge/PASS-d99c3b)  | ![PASS](https://shields.io/badge/PASS-d99c3b)  | `20`  |

`<Task does nothing>`

### Step 2.a: `TECTONIC_PLATES`

| Stage Name         | On New Game                                                | On Save Game                                   | Order |
|--------------------|------------------------------------------------------------|------------------------------------------------|-------|
| `TECTONIC_PLATES`  | ![BAKED_DATA](https://shields.io/badge/BAKED__DATA-3094db) | ![PASS](https://shields.io/badge/PASS-d99c3b)  | `0`   |

Generate large tectonic plates using a force-directed lloyd-relaxed grid and store the computed shapes. This is the first and most macro of voronoi layers.

1. Extrapolate the size of the planet from the current map width and decide how many tectonic cores there need to be.
2. Scatter random seeded points across the map into points known as a `CratonicCorePoint`. This is bound by the above constraint.
3. Compute a voronoi grid of large tectonic plate-like structures.
4. Shift the seeded `CratonicCorePoint`s toward the plate centroids (via lloyd-relaxation)
5. Apply the force vectors of each adjoining plate with repulsion to prevent bunching.
6. Simulate tectonics via assignment of velocity and drift to each plate centroid, adjusting boundaries where the plates diverge/converge.
7. Iterate on the above steps until we reach stable deformation. This can be adjusted with `WorldConfig.TectonicWarpFactor`.
8. Bake all plates & their velocities/directions into `WorldConfig.TectonicPlates`.

----------------------

2. `CONTINENTS` @TODO: this process depends heavily on how I decide to process voronoi triangles, since it's entirely dependant (prior to `BIOGEOGRAPHIC_BOUNDS`) on a singular voronoi-like output.
    3. `CRATON BOUNDS`           -> Create bounding areas around tectonically viable areas to signal where continental cratons lay. These will be small areas representing the oldest parts of continental crust.
    4. `VORONOI CRATONS`         -> Generate a voronoi structure that clusters its tiles heavily around continental cratons & their constituent splines.
    5. `CRATON BLEND`            -> Heuristically blend cratons into a singular continental structure where tectonically relevant, forming full continental structures on the map. Here we can determine which Voronoi cells are Oceanic or Terrestrial.
    6. `BIOGEOGRAPHIC_BOUNDING`  -> Create Biogeographies, special macro-scale zones which determine the type of life which can appear, separated by geography.

3. `ELEVATION`        (single pass stage)
    1. `TECTONIC HEIGHT MAP` -> Form a low-resolution elevation map, raising elevations inside voronoi cells to determine a REGION. This is where the generation ensures OceanClamp is mostly respected. Other passes may create further out features.
    2. `BAY CARVING`         -> Carve large gulfs and bays to add interesting, low-depth oceanic features to the continental shape.
    3. `RIDGE CARVING`       -> Find relevant tectonic splines and create noise ridges to determine where mountain spines and ocean trenches occur. This can also form island archipelagos where tectonic upward thrusting ridges cross a bay or gulf.
    4. `MACRO EROSION`       -> Erode some terrestrial elevation where the "age" of the land rises, such as around continental cratons.
    5. `RIVER CARVING`       -> Use Hydrological noise to carve smaller ridges to determine hydrological basins. River systems are formed from these.
    6. `GET WEIRD`           -> Use distributed 'weirdness' noise that determines which biomes get swapped in for stranger counterparts or whether coastlines get an additional elevation pass. This happens slightly more often as you move away from 0,0.
    7. `WEIRD ELEVATION`     -> Add cooked noise to generate biome-specific elevation features in areas where the weirdness allows it.
    8. `NOISY TOPOLOGY`      -> Create fractal Brownian motion which malforms the divisions between REGION to form geologically sensible & interesting topology. This process will need to be aware of plate tectonics, hydrology & weirdness. This may form isolated local geological depressions to the landscape.

4. `GEOLOGY` @NOTE: Skip this for the beta, since we'll need more robust generative and visualisation tools in order to extract meaningful structures here.
    1. `FIND BASEMENT`       -> Drill "down" below a tile using a special blended noise map to determine whether the rock basement lies and what type of rock it constitutes. Aware of tectonics, hydrology, weirdness and altitude clime.
    2. `RAISE BASEMENT`      -> This should add geologically sensible outcroppings of basement rock into the world, rising it out of the ground & adding some elevation to add random land variances.
    3. `CAVE CARVE`          -> Carve out holes inside the geological substructure from -256 to the surface elevation. Aware of Sea Level & plate tectonics.
    4. `AQUIFER CARVE`       -> Carves underground hydrological aquifers & fills them with water. At any altitude this carving intersects with an existing cave fills the cave to the height of the intersection.
    5. `SOIL CONSTITUTION`   -> Determine the makeup of the regolith layer for any relevant region where the rock basement does not meet the surface (such as on mountains). This should be climate, hydrology aware.
    6. `FORM NODES`          -> Determine ore deposits for various mine-able minerals between the regolith layer base and the -256 elevation.
    7. `CARVE CONCRETION`    -> Sprinkle geodes and other precious random pocket materials around the map at various layers. More common as you move away from 0,0.

5. `ECOLOGY`     (multipass)
    1. `FILL RIVERS` -> Use ecology factors to flood fill river basins. Any geological depressions the river system intersects removes the river system from its interior and fills them as lakes up to the basin maximum.
    2. `RIVER DELTAS` -> Find the intersection between any sufficiently large river basin system and its termination of flow (almost always ocean) and form a hydrologically relevant delta system there.
    3. `BIOME ASSIGNMENT` -> Using various factors like River boundaries, clime, wetness & plate tectonics (possibly others), as well as a global Windiness noise to assign boundaries of biomes at a Precinct level resolution.
    4. `BIOME WEIRDNESS` -> Shift biomes using the weirdness noise scale into their stranger counterparts.
    5. `BIOME BLEND` -> Use noise to blend the edges of biomes together noisily at a tile level where they don't already have defining hard boundaries (like a river).
    6. `FILL MATERIALS` -> Fill the tile with the relevant, biome aware material. Ignore any tiles that have a material assigned from a previous pass.

6. `BIOLOGY`
    1. `MAKE_LIFE_BUCKETS` -> Determine the amount of buckets for special life can exist as well as how much they can be filled.
    2. `FLORA PASS` -> Create biome aware flora covering for the tile, based on whether the tile is empty, how far it is from a Capital Location and how high the planetary BiophysicalDegradation is.
    3. `FAUNA PASS` -> Populate the world with biome aware fauna spawners and give an initial population count to create when they are discovered nearby in the world during play. These spawners will have conditions in which how effectively they operate and allow population levels to change. Wiping out habitats will cause spawners to become "Extinct", which tuning the environment can cause excessive breeding.
    4. `FUCK_EAT_SHIT_KILL` -> Simulate time having passed for the life living (creating animal corpses, further managing plant populations, creating animal relevant POIs).

7. `AEONTHROPOLOGY` (multipass)
    1. `FACTION_HISTORY` -> Create a number of factions (the number and tuning knobs for each are determined by the player/defaults), and wind the clock forward to create a historic structure, ending when the current Faction configuration is reached. This marks objects and POIs for later generation in `FACTION_STRUCTURES`
    2. `FACTION_BORDER_BOUNDS` -> Factions have their world borders formed. This is done at a Precinct level, with high-noise geography-aware scattering to add some variance. Borders should not cross, but should instead find an appropriate midpoint. If the borders do randomly cross to a significant enough degree on both axes (along the length of the border as well as incursion into each other's territory), and Contended Border will be created. This determines a faction's Capital Location - a point where they center their culture on and build their most valuable structures near.
    3. `GENERATE CULTURE` -> Create a faction's culture from it's Faction Core as well as Capital Location. This can alter the landscape based on the Core's cultural basis. This may determine the nature of various zones within the faction bounds, including determining the status of any Contended Borders.
    4. `FACTION STRUCTURES` -> Build faction structures from various pre-determined structural templates. These must loosely fit inside geographical bounds, but can sometimes alter the landscape in order to fit themselves. Each structural template determines how much this happens.

8. `STRUCTURES` (multipass)
    1. `GEOLOGICAL STRUCTURE` -> Randomly place predetermined geological map structures that affect elevation. These must be climate aware.
    2. `ARTIFICIAL STRUCTURE` -> Place artificial structures around the world at depths determined by their relative age. 1 century old or less sits on the surface, each century roughly buries it uniformly until it hits basement rock. Certain hard coded markers can then allow some structures to cross into the basement rock.
    3. `POI STRUCTURE` -> Sprinkle quest relevant POI structures around the map at heavily deterministically random locations.

9. `HISTORY`
   1. `HUMAN PASS` -> Raise the BiophysicalDegradation by carving sections out of Flora or Fauna populations and creating relevant structures (such as a lumber mill or meat slurry farm. You get the gist).
   2. `FUCK ME DRUNK` -> Populate the world's faction with random Aeons. The populations are determined prior and each faction receives a number of aeon templates in which to quickly randomise off. The population is created where up to 3 Aeons can be created on a single tile (for whatever reason).
   3. `MAKE DRAMA` -> Heuristically determine the current state of politics between factions as well as the player's faction.
   4. `GET NEEDY` -> Generate quests and quest locations around the world in a way that makes sense for player progression. This may spawn new Aeons if needed.