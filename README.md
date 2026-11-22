# Villager Swarm

A Fabric mod for Minecraft 1.21.1. Run `/villagers follow` and the villagers around you chase you. They run faster than you sprint and leap up ledges to reach you.

These lines come from a real `gradlew runGameTest` run. The test that has a villager chase a target across a stone floor prints the speed line:

```
[11:57:59] [Server thread/INFO] (Minecraft) Started game test server
[11:57:59] [Server thread/INFO] (Minecraft) 4 tests are now running at position 11833845, -59, -13264630!
[11:57:59] [Server thread/INFO] (Minecraft) Running test batch 'defaultBatch:0' (4 tests)...
[11:57:59] [Server thread/INFO] (Minecraft) [    ]
[11:57:59] [Server thread/INFO] (Minecraft) [    ]
[11:57:59] [Server thread/INFO] (Minecraft) [++__]
[11:57:59] [Server thread/INFO] (Minecraft) [STDOUT]: villagerswarm top speed: 6.907361813132869 blocks/s
[11:57:59] [Server thread/INFO] (Minecraft) [++++]
[11:57:59] [Server thread/INFO] (Minecraft) ========= 4 GAME TESTS COMPLETE IN 724.5 ms ======================
[11:57:59] [Server thread/INFO] (Minecraft) All 4 required tests passed :)
```

## Commands

| Command | Effect |
|---|---|
| `/villagers follow` | Villagers within 64 blocks chase you |
| `/villagers follow <radius>` | Same, with a radius from 1 to 256 |
| `/villagers stop` | Releases them |

The mod answers `/villagers follow` with the count it found, as in "3 villagers are following you", and `/villagers stop` with "Villagers released".

Villagers you spawn after running the command join in once they're inside the radius. A villager that is trading with a player stays put, so the trade screen doesn't close. While you're dead the swarm waits, and it picks up again when you respawn. Leaving the server ends it.

The commands need operator rights (permission level 2, the same as `/summon`). In singleplayer you need cheats turned on.

## Install

1. Install Fabric Loader for 1.21.1.
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) and `villagerswarm-1.0.0.jar` in your `mods` folder.

The mod runs on the server side. On a multiplayer server, only the server needs it.

## How it works

Villagers use Minecraft's Brain AI, while most other mobs use the goal system. Every 4 ticks the mod writes the player into each villager's `WALK_TARGET` and `LOOK_TARGET` memories, which overrides their work and wander tasks. Each villager runs at about 6.9 blocks/s. A sprinting player does 5.6.

A villager on the ground leaps when you stand at least 1 block above it within 12 blocks, or when something blocks its way. The mod sizes the launch from gravity and air drag so the villager lands near you.

## Build

Fabric Loom needs JDK 25 to run. The mod itself compiles for Java 21.

```
gradlew build         # jar lands in build/libs
gradlew runGameTest   # runs the in-game tests on a headless server
```

The four game tests check that a villager runs to a target and leaps onto a 3-block ledge, that the follow and stop commands work, and that a player without operator rights can't start a swarm.

## License

MIT
