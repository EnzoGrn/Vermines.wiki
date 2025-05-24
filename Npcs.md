# 🧠 NPC System

This page documents how the NPC (Non-Playable Character) routine system works in this project. NPCs autonomously move between points of interest (POIs) and can be interrupted to react dynamically to player presence or game events.

---

## 📦 Components

### RoutineManager

The `RoutineManager` is the central controller for managing all NPCs' behavior in the game.

#### Fields

* `List<NpcController> _npcs`: List of all NPCs to be managed.
* `List<PointOfInterest> _pointsOfInterest`: List of possible NPC destinations.
* `float _radiusOfAreaInterruption`: Radius around a position (like the player) that can trigger an interruption.
* `float _rateOfInterestForInterruption`: The probability factor of NPCs responding to an interruption.
* `Transform _interruptTransform`: The world location from which to compute the interruption radius.

#### Lifecycle

* On `Start`, the manager calculates the number of NPCs that can be interrupted based on `_rateOfInterestForInterruption`.

#### Core Methods

##### `StartRoutine()`

Starts the routine of all registered NPCs:

* Activates inactive NPCs.
* Triggers `StartRoutine()` on their controllers.

##### `StopRoutine()`

Stops all NPC activity:

* Deactivates NPC GameObjects.
* Calls `ResetNpc()` to stop animations and return to initial state.

##### `InterruptNpcRoutine()`

* Calculates a random subset of NPCs based on `_rateOfInterestForInterruption`.
* Commands them to move to a random point within a radius around `_interruptTransform.position`.

##### `ResumeNpcRoutine()`

* Resumes all interrupted NPCs' routines using their own internal coroutine logic.

##### `GetRandomDestinationSlot()`

* Picks a random `PointOfInterest` with an available slot.
* Reserves the slot so no two NPCs use it simultaneously.

---

### NpcController

Each NPC is driven by a `NpcController` component, responsible for movement, animation, and behavioral logic.

#### Fields

* `NavMeshAgent _agent`: Controls NPC movement using Unity's NavMesh system.
* `Animator _animator`: Handles walk animation.
* `bool _hasARoutine`: Determines if the NPC should be active in routines.
* `Camera _camera`: Used to determine the direction the NPC should face (relative to player camera).
* `bool _reversed`: Allows flipping the sprite direction on start.
* `float _arrivalThresholdInterruption`: Distance considered "close enough" for interruption arrival.

#### Lifecycle

* On `Start`, reverses orientation if flagged.
* Continuously updates facing direction in `Update()`.

#### Core Methods

##### `StartRoutine()`

* Locates the `RoutineManager`.
* Starts a coroutine that sends the NPC from slot to slot (not shown in full).

##### `ResetNpc()`

Resets the NPC to its original state:

* Stops movement.
* Frees current slot.
* Resets animations and facing direction.
* Moves the character back to its original spawn position.

##### `Interruption(Vector3 position)`

* Stops current behavior and redirects the NPC to a new position (e.g., toward the player or an event).
* Typically triggered by `RoutineManager.InterruptNpcRoutine()`.

##### `ResumeCoroutine()`

* Resumes the NPC’s routine after an interruption (implementation continues offscreen).

---

## 🔁 Behavior Summary

1. **Initialization**:

   * `RoutineManager` initializes all NPCs and sets interest thresholds.

2. **Routine**:

   * NPCs move between `PointOfInterest` slots via pathfinding.
   * They idle at each point for a random duration (idle time defined in their settings).

3. **Interruption**:

   * When an event (like a player entering an area) occurs, NPCs may stop their routines and move toward a point of interest (e.g., a crowd scene or investigating a noise).
   * Only a subset will react, based on the `_rateOfInterestForInterruption`.

4. **Resume**:

   * When the event ends, NPCs return to their usual routines.

---

## 🧭 Facing Logic

NPCs dynamically face toward their destination relative to the player’s camera:

* Uses cross product to determine whether the destination is on the left or right.
* Flips scale on X axis accordingly to simulate turning.

---

## 🧩 Dependencies

* Unity's **NavMesh** system.
* Unity **Animator** for walk animation.
* GameObjects tagged or structured as:

  * `PointOfInterest` with available `PointOfInterestSlot` components.
  * `Camera` named consistently (e.g., `"Main Travelling Camera"`).
