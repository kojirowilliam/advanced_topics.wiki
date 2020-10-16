Last action is what direction agent is facing.
Block to the right is the "attached block"

### Moving towards corner
Hmm.  not sure if we want to do this?   It might be weird since certain enviornments might be impossible to get to the corner, let's start without moving to corners and see if we need it.   

### Sticking to the right
If there's no block in front of you and you're currently attached to a block, move forward.      
If there's no block in front of you but there's no new attached block, move to your right (coun ts as turning since now you're facing up/down.       
If there's a block or wall in front of and you're currently attached to a block, attach to the block in front of you (turning you to face right).      

#### Universal Compass Code
Move right. If there's a block move to next step:   
Move forward. If there's a block move to next step:   
Move left. If there's a block move to next step.   
Move back. If there's a block throw **error**.   

#### Directional Code
Turn towards right, move forward. If blocked, reset rotation, next step:   
Move forward. If blocked, reset rotation, next step:   
Turn towards left. If blocked, reset rotation, next step:   
Turn around, move forward. If blocked, throw **error**.   

### Spiraling
If you've returned to the place you were before, and you don't have previous blocks in both possible directions, try to move to the left of the attached block.    
If this succeeds, assume the space that you just left from is now a virtual attached block. If you're now touching a block to your left, attach to that block, doing a "270 degree turn" so this new block you just encountered is to your right. Cache or delete previous position memory and make a new version. Return to previous logic.