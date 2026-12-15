# Lode Runner

A C++ remake of the classic arcade puzzle-platformer, built with SFML as the final project of an Object-Oriented Programming course.

Pair project by Avia Asulin and Ofek Revach.

## Gameplay

- Collect every coin in the level while avoiding the enemies.
- Climb ladders, hang from poles and dig holes in the floor to trap enemies.
- Some levels have a countdown timer. When it runs out you lose a life and the level resets.
- You start with 3 lives.

**Controls:** Arrow keys to move and climb, `Z` to dig left, `X` to dig right.

## Architecture

```
GameObject (abstract)
├── MovingObject  (speed, gravity)
│   ├── Player
│   └── Enemy
└── StaticObject  (Wall, Floor, Ladder, Pole, Coin)
```

- **GameController** runs the game loop: input, update and rendering.
- **Board** holds all game objects and updates the level state.
- **LevelLoader** parses the level file and turns each level into an independent `LevelData` structure, keeping loading logic separate from `Board`.
- **Collider** handles collisions with **Double Dispatch**, so every pair of object types can react differently and new types are easy to add.
- **ResourceManager** is a **Singleton** that loads and caches textures, sounds and fonts.
- **Hud** and **Menu** handle the on-screen information and the main menu.

## Notable features

- **Time-based movement:** all movement is scaled by `deltaTime`, so speed is the same on every machine.
- **Gravity:** a player or enemy that is not standing on a floor, ladder or pole falls until it lands on something solid.
- **Digging:** diggable floor tiles can be removed. After a normal death they stay dug; after a timeout the whole level resets.
- **Enemy AI:** enemies switch between *patrol* and *chase* states based on their distance from the player, and use ladders and poles to reach the player along complex paths.
- **Game balance:** the player is slightly faster than the enemies and digging is not instant, so the game rewards planning, not just running.
- **State-based sprites:** the player and enemies use different textures for walking, climbing and hanging.

## Tech stack

C++17, SFML, CMake, STL (`std::vector`, `std::map`, `std::unique_ptr`, `std::optional`)

## Building

Requires CMake and SFML.

1. Open the project folder in Visual Studio (File → Open → Folder). Visual Studio detects `CMakeLists.txt` automatically.
2. Select the preset and build.
3. Run the game. Resources are loaded with relative paths from the `resources` folder.

## Known limitations

- No transition animations between movement states.
