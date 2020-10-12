Use randint for directions when bumped. Including the direction it just went to because it doesn't maintain state.  
We are going to use the same environments. Make a random environment generator. Then optimize the agent
from there. Use nested arrays and numbers to represent objects. 

Agent:
* Doesn't Maintain State
* Implement a Model-Based Agent:
 * Simple Reflex Agent that can Maintain State
 * If it maintains state, we don't have to make the agent move around randomly, but can prioritize moves.

Will: We're trying to optimize for steps so we should write a dumb pathfinding algorithm to reduce number of steps. Random bumping works, but we don't want to be retracing steps over and over. We'd be losing 75% efficiency bc of randomness.

A wrapping strategy could work very well. The bot keeps to the right wall for the entire map, once we get back to where it started we now assume every box that we previously tracked is now a wall and we wrap again. This will let us spiral inwards and save a lot of time. I can implement this part.

Pseudo-code for cells:
`
EMPTY = 0
DIRT = 1
OOB = 2
WALL = 3

class Cell:
  pass

foo = Cell()
foo.contents = EMPTY # DIRT #OOB #WALL

world  = []
for i in range(7):
  col = []
  for j in range(6):
    temp_cell = Cell()
    temp_cell.contents = #assign whatever the contents should be
    col.append(temp_cell)
    world.append(col)
`


Config Generator:
* Going to restrict the walls and the obstacles. Walls have to be placed around