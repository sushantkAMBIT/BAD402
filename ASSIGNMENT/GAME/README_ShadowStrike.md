# 1. Name of the Game

`Shadow Strike: AI Maze Assassin`

# 2. AI Methods Used

- `A* Pathfinding`
  Used for shortest-path movement when the player clicks a destination tile.

- `Stealth-Aware Path Planning`
  The route system tries to choose paths that avoid guard vision tiles whenever possible.

- `Target Lock and Dynamic Replanning`
  When a guard is clicked, the assassin keeps tracking that same guard and recalculates the route as the guard moves.

- `Enemy Vision and Facing Logic`
  Guards turn toward the player and detect or shoot when the player enters their visible area.

- `Random Patrol Movement`
  Guards move unpredictably through the maze, which makes the stealth challenge different each time.

# 3. Brief Explanation of the Game

`Shadow Strike` is a top-down stealth maze game. The player controls an assassin inside a maze filled with moving guards.

- Clicking any free tile makes the player move there using the shortest path.
- Clicking a guard locks that target, and the assassin keeps chasing that guard until the player clicks somewhere else.
- Guards can shoot the player if they see him.
- The player must move carefully and kill guards from behind.
- The game includes health, lives, multiple waves, and pause support.

This game demonstrates AI concepts through pathfinding, target tracking, enemy vision, and safe route selection.

# 4. How to Run

Make sure Python is installed, then run:

```bash
python shadow_strike_assassin.py
```

# Controls

- `Mouse Click on Tile` - move to that location
- `Mouse Click on Guard` - lock target and chase for backstab
- `P` or `Pause Button` - pause or resume the game
- `Enter` - start or restart
- `R` - reset the game


## FUNCTIONS
A* pathfinding: implemented in shadow_strike_assassin.py (line 426) find_path(...). The A* scoring step is at shadow_strike_assassin.py (line 452) where it does priority = new_cost + self.manhattan(nxt, goal). The heuristic function is shadow_strike_assassin.py (line 604) manhattan(...).

Safe path planning / danger avoidance: implemented in shadow_strike_assassin.py (line 487) find_safe_path(...). This builds paths that avoid guard vision when possible, using shadow_strike_assassin.py (line 477) all_guard_vision_cells(...).

Targeted stealth routing behind enemies: implemented in shadow_strike_assassin.py (line 543) find_guard_chase_path(...). It chooses the best tile behind or beside a guard using shadow_strike_assassin.py (line 529) guard_chase_tiles(...).

Vision cone / line-of-sight style detection: implemented in shadow_strike_assassin.py (line 581) guard_vision_cells(...). This creates the cells a guard can see in front of it.

Detection and shooting response: implemented in shadow_strike_assassin.py (line 359) update_guard_fire(...). The actual detection check is at shadow_strike_assassin.py (line 368) where it checks whether the player is inside guard_vision_cells(guard).

Random patrol movement: implemented in shadow_strike_assassin.py (line 264) update_guards(...) and shadow_strike_assassin.py (line 280) random_guard_step(...). The random choice happens at shadow_strike_assassin.py (line 293) with random.choice(preferred).

Player-tracking / facing toward target: implemented in shadow_strike_assassin.py (line 564) direction_toward(...), and used at shadow_strike_assassin.py (line 278) so guards face toward the player after moving.

Backstab rule-based AI/stealth logic: implemented in shadow_strike_assassin.py (line 517) backstab_tile(...), shadow_strike_assassin.py (line 526) can_backstab(...), and shadow_strike_assassin.py (line 573) perform_backstab(...).

Path recalculation / decision switching: implemented in shadow_strike_assassin.py (line 342) recalculate_player_path(...). It uses shadow_strike_assassin.py (line 345) find_guard_chase_path(...) when a guard is selected, and shadow_strike_assassin.py (line 349) find_safe_path(...) for normal movement.
