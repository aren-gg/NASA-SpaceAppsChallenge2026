# Marsivity

**Run a Mars outpost in Gale Crater, built on real NASA data.** Our entry for the NASA Space Apps Challenge 2026 *Junior Astronaut Mission Trainer* challenge.

Marsivity is a Unity survival and mission-training game. You play an astronaut at an outpost near Curiosity's Bradbury Landing site. You split limited power between life support, temperature and radiation shielding. You also grow food, ride out dust storms and solar flares, and drive a rover out to do field science. The terrain, radiation, temperature and solar events come from real mission datasets.

<p align="center">
  <img src="tools/ui_mockups/bg/hangar_tracks.png" alt="The astronaut standing outside the outpost garage at dusk, with solar panels and habitat modules behind" width="80%">
</p>

---

## Screenshots

### In the game

| | |
| --- | --- |
| ![The astronaut in the central hub under the dome tree, with doors to Garage-03 and Resources-02](tools/ui_mockups/bg/hub_tree.png) | ![The outpost garage at night, seen from the surface](tools/ui_mockups/bg/hangar_tracks.png) |
| **Command hub.** The central dome, with the tree and doors to each wing. | **On the surface.** The garage, solar array and habitat modules at dusk. |
| ![The resources room, seen from the rover seat, with the water tank and seed counter](tools/ui_mockups/bg/resources_room.png) | ![The astronaut at the sprayer, shovel and lamp racks in the greenhouse](tools/ui_mockups/bg/tool_shed.png) |
| **Resources room.** The water supply and the seed counter. | **Tool racks.** Pick up a tool with **E** and it goes onto your hotbar. |

### Interface

![The HUD, shop, pause menu and home screen designs](tools/ui_mockups/approved_chakra.png)

*The approved interface design: HUD, shop, pause menu and home screen, drawn over in-game captures. It is a design mockup, so the shipped HUD may differ (see [play-survival.md](docs/play-survival.md#the-hud)).*

### The outpost

| | |
| --- | --- |
| ![The outpost exterior: a central dome with greenhouse, power and life-support wings](tools/blender/preview/v2_exterior.png) | ![The MR-01 rover parked beside the airlock](tools/blender/preview/rover_34.png) |
| **The habitat.** A central dome with wings for agriculture, power, life support, the lab and more. | **MR-01 rover.** 50 km/h top speed and a 120 km battery range. It recharges on the pad. |
| ![The greenhouse interior with its arched glass roof](tools/blender/preview/v2_greenhouse_interior.png) | ![A wing corridor leading to the Command-01 door](tools/blender/preview/v2_energy_interior.png) |
| **Greenhouse.** Crops use water and power to produce food. | **Wing corridor.** Every wing connects back to the command hub. |

### Tools and terrain

![The 15 low-poly expedition tools](Task_assets/mars_tools_sheet.png)

| | |
| --- | --- |
| ![Hillshade of the 1 m HiRISE terrain around Bradbury Landing](docs/data/gale_bradbury_1m.preview.png) | ![Hillshade of Gale Crater from the 200 m HRSC/MOLA model](docs/data/gale_crater_200m.preview.png) |
| **1 m HiRISE terrain** around the outpost at Bradbury Landing. | **200 m HRSC/MOLA terrain** of Gale Crater at full 1:1 scale. |

---

## Features

- **The outpost.** Ten rooms you can walk into: airlock, EVA prep and lab, command hub and galley, medical bay, crew quarters, storm shelter, energy room, life support and greenhouse. → [docs/outpost.md](docs/outpost.md)
- **Power tradeoffs.** Three power channels: *Life control*, *Temperature* and *Radiation shielding*. Solar panels produce electricity, and when you draw more than they produce, the batteries run down. A physical three-knob Arduino dashboard is also supported. → [docs/hardware.md](docs/hardware.md)
- **Radiation.** Each sol's cosmic-ray dose comes from Curiosity RAD, and solar flares are replayed from NASA DONKI. Your total dose is tracked against the NASA-STD-3001 career limit.
- **Weather and time.** Mars24 sets the sun's position, with a 20-minute day–night cycle. Weather includes clear skies, solar flares, dust storms, heat storms and cold nights. → [docs/data/weather-events.md](docs/data/weather-events.md)
- **Food.** Plant, water and harvest leafy and staple crops. Crop water use is based on KSC Veggie / CEA estimates.
- **Field science.** Survey science sites, mark them, drill cores and photograph them. Then analyze the cores in the lab to earn research points for upgrades. You can also send status reports to a simulated Houston.
- **Real terrain.** Gale Crater at 1:1 scale, streamed in chunks from USGS HRSC/MOLA and HiRISE elevation data. → [docs/data/terrain-data.md](docs/data/terrain-data.md)
- **Missions.** Choose a mission of one Martian month, half a year or a full year. Missions include warnings, save and load, and an end-of-mission debrief.

## Getting started

**Requirements:** Unity **2022.3.62f3** (URP 14) and Windows for the packaged build.

1. Clone the repository.
2. In Unity Hub, open the `My project/` folder.
3. Open `Assets/Scenes/Mars.unity` and press **Play**.
4. Choose **Start mission**, then choose how long the mission lasts.

If you have the packaged build, run `Artifacts/MarsOutpost/MarsOutpost.exe` and keep the rest of the build folder next to it.

## Controls

| Control | Action |
| --- | --- |
| WASD / mouse | Move / look |
| Shift / Space | Sprint / jump |
| 1–9, 0 / mouse wheel | Choose a tool |
| Left click / R | Use the tool / its second action |
| E | Pick up a tool; get in or out of the rover |
| Q / B | Put the selected tool back / put all tools back (inside) |
| F / G | Eat / drink |
| X | Stop the current task |
| Tab | Outpost console (power, tasks, field log, radio, learning) |
| H | Daily task help |
| P / Esc | Pause / pause menu |
| F5 / F9 | Save / load |
| F3 | Terrain data panel |

The full guide, with the HUD, daily routine and every tool, is in [docs/play-survival.md](docs/play-survival.md).

## Repository layout

| Path | Contents |
| --- | --- |
| `My project/` | The Unity project: scenes, C# scripts (`Assets/Scripts/`) and bundled data (`Assets/StreamingAssets/`) |
| `tools/` | Python scripts that fetch and build the data (RAD, REMS, DONKI, heightmaps), Blender scripts for the models, and UI mockups |
| `Task_assets/` | Low-poly tool models (OBJ), previews and the script that generates them |
| `Base_assets/` | Habitat module models and previews |
| `docs/` | Design, data and challenge-alignment notes |

### Rebuilding the data

```bash
python3 tools/build_schedule.py
```

```bash
python3 -m unittest discover -s tools/tests
```

Fetching fresh data online (RAD, REMS, DONKI with a `NASA_API_KEY`) is covered in [tools/README.md](tools/README.md) and [tools/SPEC.md](tools/SPEC.md). Without a network connection, the builders fall back to cached inputs.

## Data sources

| Source | Used for |
| --- | --- |
| Curiosity **RAD** (PDS) | Daily cosmic-ray dose |
| Curiosity **REMS** and **InSight** | Daily temperature range and curve |
| NASA **DONKI** (CCMC) | Solar flare events |
| USGS **HRSC/MOLA blended DEM**, 200 m | Gale Crater terrain |
| USGS **MSL Gale merged DEM**, 1 m (HiRISE) | Ground around Bradbury Landing |
| NASA **Mars24** | Sun position and Mars time |
| **NASA-STD-3001** Vol. 1 | Radiation career dose limit |
| KSC **Veggie / CEA** | Crop water use |

Where values are modelled or synthetic instead of observed, the game labels them. See [docs/data/mission-environment.md](docs/data/mission-environment.md) for the details and limitations, and [docs/challenge-alignment.md](docs/challenge-alignment.md) for how the game maps to the challenge goals.

## Credits

All datasets, references, libraries and fonts are credited in [CREDITS.md](CREDITS.md). The same credits appear on the in-game Credits screen.

Made for the [NASA Space Apps Challenge 2026](https://www.spaceappschallenge.org/2026/challenges/junior-astronaut-mission-trainer/).
