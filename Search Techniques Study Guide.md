
# Search Techniques Study Guide: State Space vs Solution Space

A structured map of the search techniques in the course, grouped by *what space they search*. If you know the space, you know the technique's goal test, its move operator, what counts as "the answer", and what guarantees it can give.

## 1. The one-minute distinction

Every search algorithm moves through a graph. The confusion comes from the fact that **what a node stands for** differs between families.

- **State space search**: a node is a *state* of the world (often a partial solution). Edges are *actions/operators*. The goal is a *goal state* that passes a goal test. The answer is usually the **path** (sequence of actions) from start to goal. Cost is path cost.
- **Solution space search** (candidate-solution space, local search): a node is a *complete candidate solution*. Edges are *neighbourhood moves* that modify one solution into another (swap two cities, flip a bit, move a queen). There is no goal test; there is an **objective function** to optimise. The answer is the **node itself**, not the path taken to reach it.

Two questions settle most cases:

1. **Is the answer a sequence of actions, or a configuration?** Sequence (8-puzzle moves, route, plan) means state space. A configuration (a tour, a satisfying assignment, a schedule) can be searched either way.
2. **Does the start node matter?** In state space, the start is a fixed given state and the path from it is the product. In solution space, the start is an arbitrary initial guess and is discarded once you improve on it.

> Warning: the phrase "solution space" is also used in a second sense for AND-OR graphs and game trees (Section 8), where algorithms such as AO\* and SSS\* search the space of *partial solution graphs/trees*. Do not mix this up with local search.

## 2. The spaces at a glance

|  | State space | Solution (candidate) space | Game tree | AND-OR graph |
| --- | --- | --- | --- | --- |
| Node | A state, often partial | A complete candidate solution | A game position | A problem to be solved |
| Edge | Operator/action | Neighbourhood move | A legal move by MAX or MIN | Decomposition into subproblems |
| Goal | Goal test on a state | Best objective value (no test) | Best minimax value | Root marked SOLVED |
| Answer | A path | A node | A move (really a strategy) | A solution subgraph |
| Heuristic means | Estimated cost *to go* from this state to a goal | Quality of this whole solution (objective) | Static evaluation of a position | Estimated cost to solve this node |
| Typical guarantee | Completeness, optimality | None (local optimum) | Exact minimax value | Optimal with admissible h |

## 3. Same problem, two formulations

This is the best way to see the difference.

**TSP on n cities**

- *State space*: a state is a partial tour (a path visiting some cities). An operator appends one unvisited city. The goal is a complete tour returning to the start. Techniques: DFS, BnB, A\*, Nearest Neighbour (greedy, no backtracking).
- *Solution space*: a node is a complete tour (a permutation). The neighbourhood is, for example, 2-opt (reverse a segment). The objective is tour length. Techniques: hill climbing, iterated hill climbing, VND, beam search over tours.

**N-Queens**

- *State space*: place queens column by column; a state is a partial board; goal is n non-attacking queens.
- *Solution space*: all n queens are on the board already (one per column); a move relocates one queen; the objective is the number of attacking pairs, to be minimised to 0.

**SAT**

- *State space*: assign variables one at a time (partial assignment); backtrack on conflict.
- *Solution space*: a full assignment; move = flip one variable; objective = number of unsatisfied clauses.

**Contrast**: the 8-puzzle, route finding and planning are naturally state space, because the *sequence of moves is the answer*.

## 4. Group A: State space search

Common skeleton: keep an OPEN list of generated-but-unexpanded nodes and (optionally) a CLOSED list. Pick a node from OPEN, goal-test it, expand it, insert children. **The algorithms differ only in how OPEN is ordered.** Notation: b = branching factor, d = depth of the shallowest goal, m = maximum depth.

### 4.1 Uninformed (blind) search

**BFS** (OPEN is a FIFO queue)

- Complete (finite b). Optimal when all edge costs are equal.
- Time and space O(b^d). Memory is the practical killer.

**DFS** (OPEN is a LIFO stack)

- Not optimal. Not complete in infinite or cyclic spaces unless you add a depth limit or cycle check.
- Time O(b^m), space O(bm), which is linear and very cheap.

**DFID** (Depth-First Iterative Deepening: DFS with depth limit 1, 2, 3, ...)

- Combines BFS's completeness and optimality (unit cost) with DFS's O(bd) space.
- Time O(b^d). The repeated work at shallow levels costs only a small constant factor, because the last level dominates.
- Use it when the state space is large and the goal depth is unknown.

### 4.2 Informed (heuristic) search

A heuristic h(n) estimates the cost from n to the goal. g(n) is the cost paid so far.

**Best First Search** (OPEN sorted by h(n) only)

- Greedy: always expands the node that *looks* closest to the goal.
- Fast when h is good, but not optimal, and can wander without a CLOSED list.

**A\*** (OPEN sorted by f(n) = g(n) + h(n))

- Optimal if h is **admissible** (never overestimates: h ≤ h\*). With a CLOSED list, you need **consistency** (h(n) ≤ c(n,n') + h(n')) or must reopen nodes.
- Expands every node with f < C\* (the optimal cost), so a better h means fewer expansions.
- Space is exponential (it keeps all of OPEN), which is its main limit.

**WA\*** (Weighted A\*: f(n) = g(n) + w·h(n), w ≥ 1)

- w = 1 gives A\*; large w approaches greedy best-first.
- Trades optimality for speed: with admissible h the solution cost is at most w × optimal.
- Typically expands far fewer nodes than A\*.

**BnB** (Depth-First Branch and Bound)

- A depth-first search that keeps an upper bound U (cost of the best solution found so far). Prune any node whose f(n) = g(n) + h(n) ≥ U (valid when h is admissible).
- Linear space, like DFS. It is an *anytime* algorithm: it returns improving solutions and the final one is optimal once the search is exhausted.
- **A\* vs BnB**: both prune with f; A\* is best-first (little wasted work, huge memory), BnB is depth-first (small memory, may expand more nodes).

**IDA\*** (worth knowing): DFID where the bound is on f rather than depth. Optimal like A\*, with linear space.

## 5. Group B: Solution space search (local search)

Setup: a solution representation, a **neighbourhood function** N(s), and an **objective** f(s). There is no goal test, so these methods stop at a local optimum or when time runs out. They are generally **incomplete and not optimal**, but need tiny memory and give good answers fast on huge problems.

**Hill Climbing**

- Start at a (random or constructed) solution. Repeatedly move to the best neighbour (steepest ascent) or the first better neighbour. Stop when no neighbour improves.
- Keeps no memory beyond the current solution.
- Failure modes: local optima, plateaus (flat regions), ridges.

**Iterated Hill Climbing** (random restarts)

- Run hill climbing from many random starts and keep the best result.
- Probabilistically complete as the number of restarts grows. A simple remedy for local optima.

**Variable Neighbourhood Descent (VND)**

- Uses an ordered family of neighbourhoods N1, N2, ..., Nk (small and cheap first, larger later).
- Descend with N1 until stuck; then switch to N2. If an improvement is found, **return to N1**; otherwise try the next neighbourhood.
- Ends at a solution that is a local optimum with respect to *all* neighbourhoods. Key idea: a local optimum for one neighbourhood is often not one for another.
- Variable Neighbourhood *Search* (VNS) adds random "shaking" to escape; VND is the deterministic version.

**Beam Search** (width w)

- Keep the w best candidates at each step instead of one.
- w = 1 behaves like hill climbing; w = ∞ becomes breadth-first. Incomplete and not optimal.
- *Placement note*: beam search is a **hybrid**. The mechanism is local (a limited-width frontier), but the space depends on what the nodes are. Over partial solutions it is a pruned state-space search; over complete candidates it is a parallel hill climber. Follow the convention used in your lectures.

**Others you may meet**: Simulated Annealing (accepts worse moves with a probability that decreases over time), Tabu Search (a memory of recent moves to avoid cycling), Genetic Algorithms (a population with crossover and mutation).

**SMGS**: I am not certain what this expands to in your course, so I have not described it. If it is a local-search variant, it belongs in this group. Tell me the expansion and I will add it.

## 6. Constructive heuristics (bridge between the two)

**Nearest-Neighbour Heuristic for TSP**

- Start at a city; repeatedly move to the nearest unvisited city; finally return to the start.
- Formally this is a **state-space** method: states are partial tours and the operator appends a city. But it is a single greedy path with **no backtracking and no OPEN list**, so it is not complete and not optimal. Runs in O(n²).
- Tours are often noticeably worse than optimal (commonly quoted at around 25% on random instances), and the last edges can be very long.
- Its real role: produce a decent starting tour, then improve it with solution-space search (2-opt hill climbing, VND). This is the standard **construct, then improve** pipeline.
- Related constructive heuristics: greedy edge, nearest/cheapest insertion.

## 7. Group C: Game tree search (adversarial)

Two players, MAX and MIN. The question is the best *move*, and strictly the answer is a **strategy**, a tree that includes a reply to every opponent move.

**Minimax**

- Depth-first traversal of the game tree. Leaves get utility (or a static evaluation at the depth limit); MAX nodes take the maximum of their children, MIN nodes the minimum.
- Time O(b^m), space O(bm).

**Alpha-Beta**

- Returns exactly the **same root value** as minimax, but skips branches that cannot affect it. α is the best value MAX can already guarantee and β is the best MIN can guarantee; cut off when α ≥ β.
- With perfect move ordering the time is about O(b^(m/2)), which roughly doubles the searchable depth. Worst case is no better than minimax. So **move ordering matters**.

**SSS\***

- A **best-first** (not depth-first) search of a game tree that works on partial *solution trees (strategies)*. It keeps an OPEN list of states (node, status, value), where status is Live or Solved and the value is an upper bound, and it always expands the entry with the highest bound.
- Returns the same minimax value as alpha-beta, and **never examines a node that alpha-beta prunes** (under the same ordering).
- The price is OPEN-list memory that is exponential, which is why alpha-beta is used in practice.
- Mental model: SSS\* is to alpha-beta roughly as A\* is to depth-first search with bounds.

## 8. Group D: AND-OR graphs (problem reduction)

Nodes are problems. An OR edge gives alternative ways to solve a problem; an AND edge group requires *all* subproblems to be solved. A solution is a **sub-graph (a tree)**, not a path.

**AO\***

- Maintains a *current best partial solution graph*, expands one non-terminal leaf of it, then **propagates the revised cost estimates back up** towards the root and re-selects the best partial solution.
- Terminates when the **root is marked SOLVED**, not when a goal leaf is first reached.
- Optimal if h is admissible. It generalises A\* to AND-OR structures, and shares the best-first, bound-propagating flavour of SSS\*.

This is the second sense of "solution space": AO\* and SSS\* search among *partial solutions*, whereas local search (Group B) moves between *complete candidate solutions*.

## 9. Master comparison

| Technique | Space | Order / mechanism | Complete | Optimal | Memory |
| --- | --- | --- | --- | --- | --- |
| BFS | State | FIFO | Yes | Yes (unit cost) | O(b^d) |
| DFS | State | LIFO | No (cycles/infinite) | No | O(bm) |
| DFID | State | Repeated depth-limited DFS | Yes | Yes (unit cost) | O(bd) |
| Best First | State | Sort by h | No | No | Exponential |
| A\* | State | Sort by g + h | Yes | Yes (admissible h) | Exponential |
| WA\* | State | Sort by g + w·h | Yes | Within w × optimal | Exponential |
| BnB | State | DFS + bound pruning | Yes | Yes when exhausted | O(bd) |
| Nearest Neighbour | State (constructive) | Greedy, no backtracking | n/a | No | O(n) |
| Hill climbing | Solution | Move to better neighbour | No | No | O(1) extra |
| Iterated HC | Solution | Restarts | Probabilistic | No | O(1) extra |
| VND | Solution | Switch neighbourhoods | No | No (local optimum wrt all N) | O(1) extra |
| Beam search | Hybrid | Keep w best | No | No | O(w) |
| Minimax | Game tree | DFS | Yes | Exact value | O(bm) |
| Alpha-Beta | Game tree | DFS + α/β cuts | Yes | Exact value | O(bm) |
| SSS\* | Game tree (solution trees) | Best-first | Yes | Exact value | Exponential |
| AO\* | AND-OR graph | Best partial solution graph | Yes | Yes (admissible h) | Exponential |

## 10. How to classify a technique in an exam

1. **Is there an opponent?** Then game tree search: minimax, alpha-beta, SSS\*.
2. **Do edges mean "decompose into subproblems"?** AND-OR: AO\*.
3. **Is the answer a path/plan?** State space (Group A).
4. **Is the answer a complete configuration, with an objective to optimise and no goal test?** Solution space (Group B).
5. **Does the algorithm build the answer step by step from nothing?** Constructive, which is state space (Nearest Neighbour). **Does it start from a full answer and tweak it?** Solution space.
6. **Which guarantee is asked?** Only Group A and the game/AND-OR algorithms can promise optimality. Group B cannot.

## 11. Frequent confusions

- **Hill climbing is not "greedy best-first".** Best-first keeps an OPEN list and can backtrack to any earlier node; hill climbing keeps one current solution and never goes back.
- **"Heuristic" means different things.** In state space, h estimates the *remaining cost to the goal*. In solution space, the objective evaluates the *whole solution's quality*.
- **Operators vs neighbourhoods.** An operator applies an *action* with preconditions and a cost; a neighbourhood move *edits* a complete solution, and is usually always legal.
- **A\* vs BnB**: same bound idea; A\* is best-first, BnB is depth-first.
- **DFID vs IDA\***: DFID deepens on depth, IDA\* deepens on f = g + h.
- **Minimax vs alpha-beta**: identical answer, different work. SSS\* also gives the same answer.
- **Beam search** can mean different things depending on the space; check what the nodes represent.
- **Local optimum vs global optimum**: only Group B suffers local-optimum traps in the sense of stopping early; A\* and BnB are never fooled this way.

## 12. Runnable demo: the same TSP in two spaces

This builds a tour with Nearest Neighbour (state-space style), then improves it with 2-opt hill climbing (solution space). Hill climbing only accepts improvements, so its result can never be longer than its starting tour.

```python
import random, math
random.seed(1)
pts = [(random.random(), random.random()) for _ in range(12)]
d = lambda a, b: math.dist(pts[a], pts[b])
def length(t): return sum(d(t[i], t[(i + 1) % len(t)]) for i in range(len(t)))

def nearest_neighbour(start=0):          # build city by city
    tour, left = [start], set(range(len(pts))) - {start}
    while left:
        nxt = min(left, key=lambda c: d(tour[-1], c))
        tour.append(nxt); left.remove(nxt)
    return tour

def hill_climb_2opt(tour):               # move between full tours
    best, improved = tour[:], True
    while improved:
        improved = False
        for i in range(1, len(best) - 1):
            for j in range(i + 1, len(best)):
                cand = best[:i] + best[i:j + 1][::-1] + best[j + 1:]
                if length(cand) < length(best) - 1e-12:
                    best, improved = cand, True
    return best

nn = nearest_neighbour()
print("Nearest Neighbour      :", round(length(nn), 3))
print("NN + 2-opt hill climb  :", round(length(hill_climb_2opt(nn)), 3))
rnd = random.sample(range(len(pts)), len(pts))
print("Random + 2-opt climb   :", round(length(hill_climb_2opt(rnd)), 3))
```

Things to try: change the seed, or run the random start several times and keep the best (that is iterated hill climbing).

## 13. Last-minute revision checklist

- State space: node = state, edge = action, answer = path, goal test exists. Members: BFS, DFS, DFID, Best First, A\*, WA\*, BnB, IDA\*, Nearest Neighbour (constructive).
- Solution space: node = full candidate, edge = neighbourhood move, answer = node, objective but no goal test. Members: hill climbing, iterated hill climbing, VND, simulated annealing, tabu, beam search (hybrid).
- Game tree: minimax, alpha-beta, SSS\*. Same value, different search order and memory.
- AND-OR: AO\*. Solution is a subgraph; stop when root is SOLVED.
- Only admissible-heuristic methods (A\*, BnB, AO\*) promise optimality; local search never does.
