The sure test is to ask of each move: **after making it, is there a legal move that takes me back to exactly the state I started from?** If yes for every state, the moves are reversible. If you can find even one counterexample, they are not.

## Step 1: Fix what "state" means
Before testing reversibility, write down the state representation. The test is about states, not about physical actions.

- Rabbits (RR_LL): state = the arrangement of 5 positions, e.g. `RR_LL`
- Water jugs (8, 5, 3): state = (a, b, c) water amounts in each jug
- Knight: state = square on the board

## Step 2: Apply the undo test
Take a move from state S to state S′. Ask: does the rule set contain a move from S′ back to S?

**Knight:** a knight goes from A to B by an L-shape. From B, the same L-shape in the opposite direction lands on A. The move rule is symmetric, so every move is reversible.

**Water jug:** from (8,0,0), pour into the 5-jug until it's full → (3,5,0). To undo, pour the 5-jug back into the 8-jug. That works here, so *this* move is reversible. The irreversibility comes from the **pouring rule**: you pour until the source is empty or the target is full. Take (3,5,0) → pour 8-jug's 3 into the 3-jug → (0,5,3). Fine, still reversible by pouring back. The failure appears when the "stop" condition erases information. For example, from (6,2,0), pour the 5-jug... the question is always the same: does the *reverse pour* land exactly on the old state? If pouring stops because the target filled up, you can usually reverse it. If it stops because the source emptied, you may not be able to reverse it exactly in one step. So test specific cases, and if any state fails, the system is not fully reversible. If the problem also allows "empty a jug onto the ground", that move is clearly **irreversible**: no rule can bring back the water that was thrown away.

**Rabbits (RR_LL):** a right-facing rabbit moves only right (slide or hop), a left-facing rabbit moves only left. Take `RR_LL` → `R_RLL` (the right rabbit slides into the gap). To undo, that rabbit would have to move **left**, which it is not allowed to do. So the moves are **irreversible** (they are one-directional by rule).

## Quick checklist for the exam
1. Is the rule symmetric (if A→B is allowed, is B→A allowed)? Knight, sliding tile puzzle: yes.
2. Does any move **destroy information**? (discarding water, overwriting, deleting) → irreversible.
3. Is any move **direction-restricted**? (rabbits only forward, a one-way action) → irreversible.
4. To *prove* irreversible, give **one concrete counterexample**: a state S, a move to S′, and a reason no move returns to S. To *prove* reversible, show the **inverse move exists for every move in general**.

## Is the rabbit problem state space or solution space?
It is a **state space** problem. Each arrangement of rabbits and the gap is a state, and legal moves are the edges between states. You search from the start state `RR_LL` to the goal state `LL_RR`. A solution is a *path* through that space (a sequence of moves), not a point in it.

"Solution space" usually refers to problems where you're searching directly over **candidate answers** (for example, placing 8 queens or assigning values to variables), where a complete assignment is itself the answer and there is no sequence of moves. In RR_LL, the answer is the *sequence of moves*, so you model it as state space.

## One more useful consequence
If all moves are reversible, the state-space graph is **undirected**, so you must avoid loops by tracking visited states. If some moves are irreversible, the graph is **directed**, so you can get stuck in dead ends, and the rabbit problem is a good example of this: a wrong move can leave you with no way back.

If you'd like, I can write out the full state-space graph for RR_LL so you can see exactly where dead ends occur.
