Here is the complete technical blueprint for **DRIVE**. No pre-written scripts—just the exact Godot nodes, built-in properties, and math concepts you need to build the entire game from scratch on your own.

---

### 1. The Scene Architecture (3 Scenes)

Build these three separate `.tscn` files so your project stays clean and modular:

* **`player_car.tscn` (Root: `CharacterBody2D`)**
* **Child 1:** `ColorRect` (or `Sprite2D` later when you draw your pixel art in Aseprite). Center it over `(0, 0)` so it rotates from the middle of the car, not a corner.
* **Child 2:** `CollisionShape2D` (`RectangleShape2D`) matching the car's hitbox.


* **`enemy_car.tscn` (Root: `Area2D`)**
* **Child 1:** `ColorRect` / `Sprite2D` (centered at `(0, 0)`).
* **Child 2:** `CollisionShape2D` (`RectangleShape2D`).
* **Child 3:** `VisibleOnScreenNotifier2D` — a built-in node that fires a signal the moment the car leaves the bottom of the screen so you can delete it automatically.


* **`main.tscn` (Root: `Node2D`)**
* **Children:** Your `PlayerCar` instance, a `Timer` node (for spawning traffic), and a `CanvasLayer` holding a `Label` (for your distance/score).



---

### 2. Player Movement & Car Tilting (The Feel)

Instead of stiff left/right sliding, you want the car to lean into turns when you steer:

* **Steering Input:** Use `Input.get_axis("ui_left", "ui_right")` inside `_physics_process(delta)`. This gives you `-1.0` (left), `0.0` (straight), or `1.0` (right).
* **Horizontal Movement:** Multiply that direction by your horizontal turn speed (`velocity.x = direction * turn_speed`), then call `move_and_slide()`. Use `clamp(position.x, min_x, max_x)` so you don't drive off the edges of the road.
* **The Visual Tilt (`rotation` / `rotation_degrees`):**
* Every `Node2D` has a `rotation_degrees` property (`0` is straight up, `-15` tilts left, `+15` tilts right).
* Instead of snapping instantly to `-15` or `15`, look up **`lerp(from, to, weight)`** (or `move_toward`) in the `F1` docs.
* Target angle = `direction * 15.0`. Every frame, smoothly interpolate `rotation_degrees` toward that target angle (e.g., `lerp(rotation_degrees, target_angle, 10.0 * delta)`). When you let go of the keys, `direction` becomes `0`, so the car smoothly straightens back out.



---

### 3. Traffic Cars & Screen Cleanup

Since the road scrolls downward, enemy cars just move down the Y-axis (`+Y` is down in Godot):

* **Moving Down:** Inside the enemy car's `_physics_process(delta)`, increase `position.y += speed * delta`. (Tip: give each spawned car a `randf_range(min_speed, max_speed)` in `_ready()` so some cars are faster than others).
* **Deleting Off-Screen Cars:** Select the `VisibleOnScreenNotifier2D` node on your enemy car, go to the **Node $\rightarrow$ Signals** tab on the right, and connect `screen_exited()` to the enemy script. Inside that function, call **`queue_free()`** (Godot's command to safely delete a node from memory).

---

### 4. Spawning Traffic Lanes (`Main.tscn`)

To stop enemy cars from spawning overlapping each other in impossible walls, use **fixed lanes** instead of pure random X positions:

* **Lane Array:** Create an Array of X-coordinates representing your road lanes (e.g., `var lanes = [350, 480, 610, 740]`).
* **Picking a Random Lane:** Call `lanes.pick_random()` inside your `Timer`'s `timeout` signal function.
* **Instantiating a Scene via Code:**
1. At the top of `Main.gd`, load the scene file into memory: `var enemy_scene = preload("res://enemy_car.tscn")`.
2. Inside the timer function, create a copy: `var car = enemy_scene.instantiate()`.
3. Set `car.position = Vector2(lanes.pick_random(), -100)` (above the top of the screen).
4. Spawn it into the world: `add_child(car)`.



---

### 5. Crash Detection & Game Over

* **The Signal:** On your `enemy_car.tscn` (`Area2D`), open the **Node $\rightarrow$ Signals** tab and connect **`body_entered(body: Node2D)`** to the enemy car's script.
* **Checking for the Player:** Inside `_on_body_entered(body)`, check if `body.name == "PlayerCar"` (or put your player in a `"player"` group and check `body.is_in_group("player")`).
* **Restarting on Death:** Calling `get_tree().reload_current_scene()` immediately resets the entire scene back to frame 1 when you crash.

---

### 6. Helpful `F1` Doc Keywords

If you forget exact syntax while coding, press **`F1`** inside Godot and search these exact terms:

* `CharacterBody2D` (for `velocity` and `move_and_slide`)
* `Area2D` (for `body_entered`)
* `Timer` (for `wait_time` and `timeout`)
* `PackedScene` (for `instantiate()`)
* `@GlobalScope` (for `lerp()`, `clamp()`, and `randf_range()`)

Lock in, start with the 3 scenes and rectangle placeholders, and get the car tilting and dodging first!