# HUJI Invaders

A Jack arcade game created for nand2tetris Project 9. Move the Hebrew University logo and shoot the porcupines invading the campus.

## Play

- Left/right arrows: move
- Space: start, shoot, or restart after game over
- P: pause control (implemented; not runtime-tested)

Each hit earns one point. A porcupine colliding with the player at the bottom ends the game.

## Run

Compile all five `.jack` files with the nand2tetris Jack compiler, then load the resulting directory in the VM Emulator with the built-in Jack OS enabled.

## Files

- `Main.jack`: game loop, input, score, collisions, starfield
- `Player.jack`: player movement
- `Porcupine.jack`: enemies
- `Bullet.jack`: projectiles
- `Logos.jack`: sprite drawing

## Attribution

This is a course project. Original source attribution and license notices are preserved in the source headers. Personal names, student IDs, and email addresses from the submission AUTHORS file have been removed.

The game has not been runtime-tested as part of this publication preparation.
