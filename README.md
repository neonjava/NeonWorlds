# NeonWorlds

A fast and powerful world management plugin for modern Minecraft, fully supporting Paper, Folia, Canvas, and Neon server platforms!

## What is NeonWorlds?
NeonWorlds is a high-performance, multithreading-compatible plugin that gives server administrators full control over their Minecraft worlds. Unlike traditional world management plugins, NeonWorlds is built specifically to support Regionized multithreading environments (like Folia and Canvas) without compromising on speed or safety. 

Whether you need to instantly clone a world, import existing dimensions, or safely take backups on a highly concurrent server, NeonWorlds handles it flawlessly.

## Features
- **Modern Architecture**: Native 1.21.11+ support with full Regionized multithreading compatibility.
- **World Management**: Create, delete, clone, import, load, and unload dimensions dynamically.
- **Teleportation & Spawns**: Easily set world spawns and safely teleport players across dimensions.
- **Robust Backup System**: Built-in, zero-downtime world backup and restoration utilities.
- **High Performance**: Designed to run seamlessly without causing lag spikes or blocking the main server thread.

## Commands
* `/world create` - Generate a new world.
* `/world clone` - Instantly duplicate an existing world.
* `/world import` - Import an existing world folder.
* `/world load` / `/world unload` - Load or safely unload dimensions from memory.
* `/world teleport` - Seamlessly travel between worlds.
* `/world setspawn` / `/world spawn` - Manage world spawn points.
* `/world delete` - Safely and permanently delete a world.
* `/world backup` - Manage, create, and restore world backups.
* `/world info` / `/world list` - View detailed information about loaded dimensions.

Created and maintained by neonjava.
