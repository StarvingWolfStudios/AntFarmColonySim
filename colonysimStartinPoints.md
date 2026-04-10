# Project: AgentSim (Infinite 2D Ant Farm)

## 1. Core Vision
* **Goal:** A zero-player simulation that runs for 24+ hours.
* **Perspective:** 2D Top-Down (Grid-based or semi-free movement).
* **Expansion:** Additive development—start with "Eat/Sleep," grow into "Craft/Build/Evolve."

---

## 2. Technical Stack (Godot 4.x)
* **Language:** GDScript (Python-like syntax).
* **World Gen:** `FastNoiseLite` (Procedural generation).
* **Rendering:** `TileMapLayer` for terrain; `Sprite2D` or `CPUParticles2D` for agents/resources.
* **Data:** `JSON` or `.tres` (Resources) for long-term logging and saving.

---

## 3. Immediate "Day One" Architecture

### A. The Agent State Machine
Don't overcomplicate. Use a simple `match` statement for the "Brain."

```gdscript
# Agent.gd
var hunger: float = 0.0
var energy: float = 100.0
var state: String = "IDLE"

func _process(delta):
    # Stats decay
    hunger += 1.0 * delta
    energy -= 0.5 * delta

    match state:
        "IDLE": 
            if hunger > 50: state = "SEARCHING_FOOD"
            elif energy < 20: state = "SEARCHING_BED"
        "SEARCHING_FOOD":
            find_nearest_in_group("food_sources")
        "SEARCHING_BED":
            find_nearest_in_group("beds")
```

### B. The Procedural "World Manager"
To keep it infinite, use a Dictionary to store chunk data so you don't crash the RAM.

```gdscript
# WorldManager.gd
var world_map = {} # Key: Vector2i(chunk_x, chunk_y), Value: ChunkData
var noise = FastNoiseLite.new()

func get_tile_at(global_coords: Vector2):
    # Logic to check if chunk exists, if not, generate it
    pass
```

---

## 4. 24-Hour Simulation Stability
Since this runs while you sleep/work, implement these "Safety Valves":

1.  **The Population Governor:**
    * If `population < 5`: Speed up food spawn rates.
    * If `population > 200`: Introduce a "Sickness" or "Old Age" variable to prune the herd.
2.  **Background Optimization:**
    * Set `Engine.max_fps = 15` when the window is unfocused to save your GPU.
    * Use **Signals** for events (e.g., `signal agent_died`) instead of checking every agent every frame.

---

## 5. Development Roadmap (The "Tinker" List)

### Phase 1: The Basics (Tonight's Goal)
* [ ] Create a `World` scene with a `ColorRect` background.
* [ ] Spawn 10 "Agents" (ColorRects or simple Sprites).
* [ ] Implement a `Timer` that increases `hunger`.
* [ ] Create a `Food` node in a "food_sources" group.

### Phase 2: Procedural Growth
* [ ] Implement `FastNoiseLite` to determine where grass vs. dirt is.
* [ ] Make food only spawn on "Grass" tiles.
* [ ] Implement a "Camera" you can drag around to check on different pockets of the world.

### Phase 3: The "History" Log
* [ ] Create a UI CanvasLayer with a RichTextLabel.
* [ ] Write a function that appends events: `[12:00] Agent 04 has died of starvation.`
* [ ] Save this log to `user://simulation_log.txt` so you can read it after work.

---

## 6. Ideas for "Year Two" (The Dwarf Fortress Path)
* **Genetics:** Agents pass on `speed` or `stomach_size` to offspring.
* **Biomes:** Add a "Temperature" noise map. Cold kills agents unless they find "Wool."
* **Memory:** Agents remember the `Vector2` of the last 3 food sources they found.
* **Construction:** If `energy` and `food` are high, agents drop a "Foundation" tile.

---

> **Quick Tip for the Work Shift:** > If you're stuck on logic without a PC, sketch out the **Resource Tree**. 
> *e.g., Wood + Stone = Fire. Fire + Meat = Cooked Food (Better hunger replenishment).* > This "Data" is what makes sims feel alive!
