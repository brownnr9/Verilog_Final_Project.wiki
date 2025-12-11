### Objective
The initial objective of this project is to create a minimal-feature working bean bag catch game. Our interpretation of this is written in the next section. The input will be taken from the FPGA push buttons and be output to a VGA monitor.

### Features
Some of the ideas were taken from [Club Penguin Bean Catchers](https://clubpenguin.fandom.com/wiki/Bean_Counters). [Video of original game](https://youtu.be/1hdRXOtn6ts?si=qW7E1cuFL5hz0GFo)
+ Included
    * There are two types of projectiles the player can interact with.
        * Green collectables
        * Red obstacles
    * Projectiles' arch paths have a randomly changing amplitude.
    * Collectables snap to being carried when the player collides with them.
    * Carrying collectables decreases player's movement speed incrementally.
    * Collectables can be deposited into the bank to earn points, which are displayed on screen.
    * When player collides with obstacles the lives, displayed as hearts, decreases until none are left. Then game over screen is displayed.

+ Not included
    * Multiple levels.
    * Multiple of each type of projectile on screen simultaneously.
    * Increasing speed of projectiles.

+ Undecided
    * More points if multiple lines are eliminated with one Tetromino.
    * Quick-drop
    * Play forever or stop at certain number of lines eliminated.
    * Whether there is time to move the Tetromino after it hits the "ground".
    * Falling speed gets faster every certain amount of lines eliminated.
    * User can choose whether to spin clockwise or counterclockwise.
    * User gets certain amount of points per eliminated line.
    * Spawn point follows the above guideline.

### Development plans
The things we need to learn and utilize are the following:
* How to output to the VGA monitor.

1. Start by changing color of VGA screen.
2. Show simple square.
3. Make square move.
4. Make square move from button input.
5. Make obstacle and collectable.
6. Detect when the player touches each type of projectile.
7. Allow player to carry collectables.
8. Make bank and allow player to deposit collectables.
9. Make projectiles have randomized paths.
10. Add start, end, and instruction screens.
11. Add life and score counter.
