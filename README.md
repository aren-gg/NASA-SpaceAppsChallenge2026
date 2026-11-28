# Marsivity

**Run a Mars outpost in Gale Crater, built on real NASA data.** Our entry for the NASA Space Apps Challenge 2026 *Junior Astronaut Mission Trainer* challenge.

Marsivity is a Unity survival and mission-training game. You play an astronaut at an outpost near Curiosity's Bradbury Landing site. You split limited power between life support, temperature and radiation shielding. You also grow food, ride out dust storms and solar flares, and drive a rover out to do field science. The terrain, radiation, temperature and solar events come from real mission datasets.

<p align="center">
  <img src="docs/screenshots/screen_home.png" alt="The Marsivity title screen over the outpost's command dome and wings" width="90%">
</p>

---

## Screenshots

All screenshots are from the game itself, captured by its built-in play-through mode (see [Taking screenshots](#taking-screenshots)).

### Life at the outpost

![The HUD in the resources wing: sol clock, life-support bars, credits and the tool hotbar](docs/screenshots/screen_hud.png)

*The HUD: sol and time (top left), life support with oxygen, water and food (bottom left), credits, and the tool hotbar.*

| | |
| --- | --- |
| ![The seed shop: buy lettuce, tomato and watermelon seeds, add plots and sell the harvest](docs/screenshots/screen_shop.png) | ![The astronaut at the greenhouse tool shed, with a prompt to add the shovel to the hotbar](docs/screenshots/screen_held_hydro_sprayer.png) |
| **Seed shop.** Buy seeds, sell the harvest and add greenhouse plots. | **Tool shed.** Look at a tool and press **E** to add it to the hotbar. |
| ![Ripe crops marked READY in the greenhouse beds](docs/screenshots/garden_ripe.png) | ![The astronaut in the command hub under the dome tree](docs/screenshots/hub_tree.png) |
| **Greenhouse.** Sow, water, and harvest when the crops are ready. | **Command hub.** The dome at the centre of the outpost. |

### Out on the surface

| | |
| --- | --- |
| ![Driving the rover back to the garage at night, with the speed and battery panel](docs/screenshots/screen_rover.png) | ![The astronaut beside the rover and its tracks, with the outpost behind](docs/screenshots/terrain_tracks.png) |
| **Rover.** 50 km/h top speed and a 120 km range. It recharges in the garage. | **Gale Crater at night.** The rover leaves tracks in the terrain. |

![The pause menu with the controls and settings](docs/screenshots/screen_pause.png)

*The pause menu lists the controls and settings for volume, camera sensitivity, text size and HUD size.*

---

## Features

- **The outpost.** Ten rooms you can walk into: airlock, EVA prep and lab, command hub and galley, medical bay, crew quarters, storm shelter, energy room, life support and greenhouse. → [docs/outpost.md](docs/outpost.md)
- **Power tradeoffs.** Three power channels: *Life control*, *Temperature* and *Radiation shielding*. Solar panels produce electricity, and when you draw more than they produce, the batteries run down. A physical three-knob Arduino dashboard is also supported. → [docs/hardware.md](docs/hardware.md)
- **Radiation.** Each sol's cosmic-ray dose comes from Curiosity RAD, and solar flares are replayed from NASA DONKI. Your total dose is tracked against the NASA-STD-3001 career limit.
- **Weather and time.** Mars24 sets the sun's position, with a 20-minute day–night cycle. Weather includes clear skies, solar flares, dust storms, heat storms and cold nights. → [docs/data/weather-events.md](docs/data/weather-events.md)
- **Food.** Buy lettuce, tomato and watermelon seeds with credits, then sow, water and harvest them in the greenhouse. Eat the crops, or sell them to expand the greenhouse.
- **Field science.** Survey science sites, mark them, drill cores and photograph them. Then analyze the cores in the lab to earn research points for upgrades. You can also send status reports to a simulated Houston.
- **Real terrain.** Gale Crater at 1:1 scale, streamed in chunks from USGS HRSC/MOLA and HiRISE elevation data. → [docs/data/terrain-data.md](docs/data/terrain-data.md)
- **Missions.** Choose a mission of one Martian month, half a year or a full year. Missions include warnings, save and load, and an end-of-mission debrief.

## Getting started

**Requirements:** Unity **2022.3.62f3** (URP 14) and Windows for the packaged build.

1. Clone the repository.
2. In Unity Hub, open the `My project/` folder.
3. Open `Assets/Scenes/Mars.unity` and press **Play**.
4. Choose **Start mission**, then choose how long the mission lasts.

To make a standalone Windows build, choose **Mars → Build Survival Game** in Unity. It writes `Artifacts/MarsOutpost/MarsOutpost.exe`; keep the rest of that folder next to it.

## Controls

| Control | Action |
| --- | --- |
| WASD / mouse | Walk / look |
| Shift / Space | Sprint / jump |
| Scroll | Camera zoom (first or third person) |
| Ctrl | Shift lock on / off |
| 1–3 | Choose a tool |
| Left click / R | Use the tool / next seed |
| E | Pick up, use or harvest; get in or out of the rover |
| Q / B | Put the selected tool back / put all tools back |
| P | Pause / resume |
| F5 / F9 | Save / load |
| Esc | Menu / back |
| In the rover | W / S drive, A / D steer, Space brake, E step out |

The pause menu (Esc) shows these controls in the game. More design notes are in [docs/play-survival.md](docs/play-survival.md).

## Taking screenshots

The game has a play-through mode that walks the astronaut through the outpost, uses the tools, plays the greenhouse loop and drives the rover. It saves screenshots and a `qa-result.txt` report, then quits. Build the game first (in Unity: **Mars → Build Survival Game**), then run:

```bash
.\Artifacts\MarsOutpost\MarsOutpost.exe --qa --qa-out="$PWD\docs\screenshots" -screen-width 1920 -screen-height 1080
```

Don't touch the mouse or keyboard while it runs.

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
