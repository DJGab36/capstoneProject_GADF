# Adventure Game

COMP2400 Object-Oriented Programming capstone: a text-based dungeon adventure game written in C#.

Explore connected rooms, light your way with a Lamp, avoid the Grue in the dark, unlock doors, pull a Lever, get past a Goblin, and recover the Treasure.

## Requirements

- [.NET 11 SDK](https://dotnet.microsoft.com/download) (the projects target `net11.0`)
- Git

Check your SDK version with:

```cmd
dotnet --version
```

## Clone, build, test, and run

```cmd
git clone https://github.com/DJGab36/capstoneProject_GADF.git
cd capstoneProject_GADF
dotnet restore
dotnet build
dotnet test
dotnet run --project src/AdventureGame
```

`dotnet test` runs the xUnit test suite (101 tests). All tests should pass.

## How to play

Commands are case-insensitive.

| Command | Purpose |
|---|---|
| `GO <direction>` | Move NORTH, SOUTH, EAST, or WEST |
| `LOOK` | Describe the current room |
| `TAKE <item>` | Pick up an item |
| `DROP <item>` | Drop a carried item |
| `USE <item> [ON <target>]` | Use a carried item, for example `USE LAMP` or `USE WEAPON ON GOBLIN` |
| `OPEN <object>` | Open a door or chest (a carried compatible key is used automatically) |
| `INTERACT <object>` | Interact with a mechanism such as a lever |
| `INVENTORY` | List carried items |
| `QUIT` | Leave the game |

Beware: attempting an action in an unlit room can wake the Grue. Only retreating the way you came, switching on a carried Lamp, or quitting is safe in the dark.

## Winning walkthrough

From a fresh game:

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
TAKE WEAPON
INTERACT LEVER
GO NORTH
GO EAST
TAKE POTION
USE POTION
USE WEAPON ON GOBLIN
GO EAST
TAKE CHEST KEY
OPEN TREASURE CHEST
TAKE TREASURE
```

## Project structure

```text
capstoneProject_GADF/
├── src/AdventureGame/          Game source code
├── tests/AdventureGame.Tests/  xUnit tests
├── AdventureGame.slnx          Solution file
├── RTM.MD                      GDD requirement traceability matrix
└── README.md
```

## Development history

The game was built incrementally, one lesson per branch (`lesson-01` through `lesson-10`, then `last-revision`), each merged into `main` after building and passing all tests. See the commit history for each step.

## Requirement traceability

See [`RTM.MD`](RTM.MD) for how each Game Design Document requirement maps to source code and tests.