# Flextris Project Proposal

### Background

Flextris is a clone with a twist based on the popular classic game Tetris. The objective of the game is to use geometric forms called "tetriminos" and create as many horizontal lines of blocks as possible. A completed line disappears while adding to the score, and the blocks placed above fall one rank. 

The game never ends with victory and the player can only complete as much lines as possible with increasing speed of the tetriminos until an inevitable loss.

### Functionality & MVP

In Flextris, users will be able to: 
* Start, pause, and reset the game
* Use the up, down, left, and right arrow keys to move pieces around the grid
* Use the Q and W keys to rotate their pieces

Flextris will also have these additional mechanics:
* When a horizontal row is filled, the line clears and all blocks on top of it move down one
* When the pieces reach the top of the grid and additional pieces cannot fall, the game is over
* With each round, the tetriminos will fall faster
* A tally of the player's score will be displayed 

This project will also include:
* A production README

### Wireframes

### Architecture & Technologies

This project will be implemented with the following technologies:
* Javascript for game logic
* HTML, CSS, and Canvas for page design
* Node.js and Webpack to handle bundling of files

In addition to the entry file, there will be three scripts involved in this project:
grid.js: this script will handle the logic for creation and mechanics of the grid display as well as rendering it to the DOM
pieces.js: this script will handle the logic for creation of pieces


### Implementation Timeline

### Bonus Features