State ideas for the Flatland problem

[[# of circles on left, # of polys on left], [# of circles on right, # of polys on right], boolean basketSide]
ex. initial state [[3,3], [0,0], false] = 3 circle and polys and basket on the left
`august_state = [[3,3], [0,0], false]`

state: array of 3 numbers
[#ofcircle, #ofpolys, 1 or 0]
ex: initial state = [3,3,1] --> goal [0,0,0] - [0,0,1]
actions - [#ofcircles, #ofpolys,1] ==> initialState -action => resulting state on the left side
right side = [3-countOfCirclesLeft, 3 - countOfPolysLeft, 0]
valid state = countOfCircles>= countOfPolys; [2,1,1] -> [1,2,1]

carry 2 polys from the left
`action = [0,2,1] `

invalid on left side ([1, 3, ...])
res_state = [3,3,1] - [2,0,1] = [1,3,0]

