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


Formulate the problem using the framework that was presented in class. Your answers below
should be written AND include your data structure, if required.
What are the:

States are represented as [[circles on left, polys on left], [circles on right, polys on right], boolean basketSide]
if basketSide == True, then the basket is on the right of the chasm. elif basketSide == False, then the basket is on the left of the chasm.
`[[3, 3], [0, 0], False]`

1. Initial State
[[3 circles on the left of the chasm, 3 polys on the left of the chasm], [0 circles on the right of the chasm, 0 polys on the right of the chasm], the basket is on the left of the chasm]
`initial_state = [[3, 3], [0, 0], False]`

2. Goal Test
The goal_state is predetermined and is [[0 circles on the left of the chasm, 0 polys on the left of the chasm], [3 circles on the right of the chasm, 3 polys on the right of the chasm], the basket is on the right of the chasm]
`goal_state = [[0, 0], [3, 3], True]`

A function inside the Flatland_Problem class that's in the state of a node and returns True if the state is the goal_state and False otherwise.
`    def goal_test(self, state):`
        `'''`
        `Returns True if the goal isn't reached and False if it reached.`

        `Parameters`
        `----------`
        `state : list`
        `[[circles on left, polys on left],[circles on right, polys on right],boolean basketSide]`
        `The current state of the environment.`

        `Returns`
        `-------`
        `bool`
        `True if the goal isn't reached and False if the goal is reached.`
        `'''`

        `if state == goal_state:`
            `return True`
        `else:`
            `return False`

3. Actions

4. Path Cost