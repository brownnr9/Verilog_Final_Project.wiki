### Objective
The initial objective of this project is to create a minimal-feature working Tetris game. Our interpretation of this is written in the next section. ~~The input will be taken from a PS/2 keyboard and be output to a VGA monitor.~~

### Features
Some of the ideas were taken from the [Tetris Guidline](http://tetris.wikia.com/wiki/Tetris_Guideline).
+ Included
    * The field is 10x22 with rows above 20 hidden.
    * There are 7 types of Tetrominos.
    * Filled rows will be eliminated.

+ Not included
    * "Ghost piece" function
    * Hold piece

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
* ~~How to use the module for processing input signals from the PS/2 keyboard.~~
* How to use the SRAM.
* How to output to the VGA monitor.

The first step will be to get a general idea of how these 3 components work. Then we will come up with black-boxes of the algorithm. We will have to know what input we expect from the keyboard and what output the VGA pins expect. After the algorithm is completed and fairly well debugged, we will then start working on the inputs and outputs. The actual coding of these 2 components are thought to be less harder than the algorithm.

1. Start by changing color of VGA screen.
2. Show simple Tetrominoes.
3. Make them move
4. Show Tetrominoes from spawn point and fall until it hits the bottom
5. ~~Move from mouse/keyboard input~~
6. Stop when hitting another
7. Delete line when row is completed
8. Add point when deleting row
9. Change falling speed
