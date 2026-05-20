# 🚴 Procedural Animation & Real-Time Physics System

A high-performance animation system that creates realistic, real-time character movements based on vehicle physics and environmental interactions. 

Instead of using pre-made animation clips, this system dynamically calculates joint angles using **Inverse Kinematics (IK)** and mathematical formulas on every frame.

---

### 🌟 Key Features

* **Physics-Driven Responsiveness**: Integrated with a custom **Spring Module**. The player's upper body and hand movements dynamically react to inertia, acceleration, and jumping force. High jumps create heavier, bouncy physics feedback upon landing.
* **Math-Based Inverse Kinematics (IK)**: Uses trigonometric algorithms (`math.acos` and `math.atan2`) to dynamically bend and position arms and legs. This ensures character limbs always lock perfectly onto vehicle grips and pedals.
* **Real-Time Tilt & Lean**: Calculates local velocity on the `Heartbeat` loop. When steering or moving sideways, the character’s torso and head automatically lean into the turns for realistic weight shifting.
* **Adaptive Raycast Terrain Alignment**: Uses raycasting to measure floor distance and normal angles, allowing the vehicle and character setup to smoothly adapt to slopes, hills, and uneven surfaces.
* **Optimized Replication**: Anchors standard character parts locally while maintaining smooth, non-laggy client network ownership to preserve server performance.

---

### 🛠️ Technical Breakdown

1. **The Core Loop**: Runs continuously inside `RunService.Heartbeat` to sync with the physics engine.
2. **Spring Accumulation**: The script tracks sudden velocity changes (like launching or falling from a high jump). It shoves that force into a spring algorithm to generate physical "juice" and bounce on the character’s torso (`LowerTorso` and `UpperTorso`).
3. **Procedural Limb Binding**: Instead of hardcoded animations, the script actively overrides `RightHand.CFrame` and `LeftHand.CFrame`, forcing the limbs to organically stick to the item grips.

---

### 📂 Technical Stack

* **Language**: Luau (High-Performance Roblox scripting).
* **Architecture**: Physics-based procedural solvers.
* **Dependencies**: Custom Spring Module, RunService, CollectionService, Raycasting API.

---

*Part of my 6-year journey as a Roblox Game Developer (2021 - 2026), dedicated to crafting immersive, responsive, and highly polished gameplay mechanics.*
