[<- Home](https://github.com/GlitchedCode/gameofliferemastered/wiki)

## What it's all about

Game of Life: Remastered is a reimagined version of the game of [*Life*]( https://en.wikipedia.org/wiki/Conway's_Game_of_Life) originally invented by John Horton Conway, that aims to expand the original ruleset and to add new kinds of units and states.

The entirety of this project does **not** strictly adhere to the mathematical definition of *cellular automaton*, the abstraction for units and their interface provides the tools to implement the original *Life* and most other rules based on a 2D space, but also the opportunity to run a simulation with more than one *Species* (*units that act upon different rules*), settings for hostile and friendly species, a food chain, and states that can alter the units' behavior.

## *Life* in a nutshell

Life is a particular type of cellular automaton, a simulation running on a 2D board comprised of singular, indivisible units (or cells) that can have two states: dead or alive. Thus, Life allows no interaction from the observer, aside from setting the board's initial state. The simulation runs on a basis of discrete time steps, or turns, which are the smallest amount of time in which the board's state may change. When computing the next turn, each cell's state for the next turn is determined using the following rules:
+ Any live cell with two or three neighboring live cells lives on.
+ Any dead cell with exactly three neighboring live cells becomes alive.
+ All other cells either die or stay dead on the next turn.

### Sources

- [Wikipedia article on The Game of Life](https://en.wikipedia.org/wiki/Conway's_Game_of_Life)
- [Quick Tip: Use Quadtrees to Detect Likely Collisions in 2D Space](Quick Tip: Use Quadtrees to Detect Likely Collisions in 2D Space)
- [ConwayLife's Wiki](https://conwaylife.com/wiki/Main_Page)