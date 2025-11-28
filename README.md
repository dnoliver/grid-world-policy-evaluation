# Problem

Consider the following small Gridworld problem.

| 1   | 2   | 3   | 4   |
| --- | --- | --- | --- |
| 5   | 6   | 7   | 8   |
| 9   | T   | 10  | 11  |
| 12  | 13  | 14  | 15  |

All states except the shaded one are non terminal states. This an undiscounted episodic MDP (γ=1) Actions leading out of
the grid leave state unchanged Reward is −1 until the terminal state is reached There are 8 possible actions for each
state (north, north east, north west, east, south east, south west, west)

| Action     | Emoji | Movement |
| ---------- | ----- | -------- |
| North      | ⬆️    | (-1, 0)  |
| North-East | ↗️    | (-1, +1) |
| East       | ➡️    | (0, +1)  |
| South-East | ↘️    | (+1, +1) |
| South      | ⬇️    | (+1, 0)  |
| South-West | ↙️    | (+1, -1) |
| West       | ⬅️    | (0, -1)  |
| North-West | ↖️    | (-1, -1) |

Agent follows uniform random policy: π(n|·) = π(ne|·), π(nw|·), π(e|·) = π(s|·) π(se|·), π(sw|·), = π(w|·) = 0.125

\*Evaluate the random policy given above for three iterations (k=1, 2, 3) and improve the policy in each iteration.
