# AI: Search Methods for Problem Solving — Glossary of Course Terminology (Weeks 2–8)

> Compiled from the lecture transcripts and S. Baskaran's algorithm sheets (Weeks 2–6) for Prof. Deepak Khemani's course. Definitions follow the **way the course uses each word**, which sometimes differs slightly from textbooks.
> **Format:** GitHub Markdown + LaTeX. **Wk** = week where the term is introduced or mainly used.
> **Legend:** 🧪 very likely to be tested (definition, notation or a "what is the difference between…" question) · ⚠️ easy to confuse · 🔎 standard meaning added by me (the lecture uses the term but gives the definition only loosely).

## Contents

1. [Foundations and notation (Week 2)](#1-foundations-and-notation-week-2)
2. [Blind search: DFS, BFS, DFID (Week 2)](#2-blind-search-dfs-bfs-dfid-week-2)
3. [Heuristic search and local search (Weeks 3–4)](#3-heuristic-search-and-local-search-weeks-34)
4. [Solution-space problems: SAT and TSP (Weeks 3–4)](#4-solution-space-problems-sat-and-tsp-weeks-34)
5. [Stochastic and population methods (Week 4)](#5-stochastic-and-population-methods-week-4)
6. [Optimal search: Branch & Bound, Dijkstra, A\* (Week 5)](#6-optimal-search-branch--bound-dijkstra-a-week-5)
7. [Variations of A\* and space saving (Week 6)](#7-variations-of-a-and-space-saving-week-6)
8. [Game playing (Week 7)](#8-game-playing-week-7)
9. [Automated planning (Week 8)](#9-automated-planning-week-8)
10. [Confusable pairs — quick contrast table](#10-confusable-pairs--quick-contrast-table)
11. [Notation cheat-sheet](#11-notation-cheat-sheet)
12. [Alphabetical index](#12-alphabetical-index)

---

## 1. Foundations and notation (Week 2)

| Term | Definition | Wk |
|---|---|---|
| **State** 🧪 | A description of one situation of the problem (a node of the search graph). In planning, a *set of predicates that are true*. | 2 |
| **State space** | The (implicit) graph of all states, joined by moves. A state may be reachable by many paths. | 2 |
| **Search space / search tree** 🧪 | The **tree** an algorithm unrolls from the start state; the same state can occur many times unless pruned with CLOSED. ⚠️ Not the same as the state space. | 2 |
| **Start state `S`, goal `G`** | Conventional names. The goal may be *described* ("some jug holds 4 L") rather than named. | 2 |
| **`MoveGen(N)`** 🧪 | Function returning the **list of neighbours** of node $N$ (generates the graph on the fly — the graph is *implicit*). Its order is the "move-generation order" the quiz grader checks. | 2 |
| **`GoalTest(N)`** 🧪 | Function returning true/false: is $N$ a goal? Performed when a node is **removed** from OPEN (inspected), not when generated. | 2 |
| **Neighbour / successor / child** | A node returned by `MoveGen`. | 2 |
| **Generate and test** | Generate candidates, test each with `GoalTest`, stop at a goal. The basis of all search here. | 2 |
| **Search problem (planning vs configuration)** 🧪 | *Planning problem*: the answer is the **path / sequence of actions** (water jugs, 8-puzzle). *Configuration problem*: the answer is a **state** satisfying a description (N-Queens, SAT, map colouring, TSP tour). | 2 |
| **OPEN** 🧪 | List of nodes **generated but not yet inspected** (the frontier / candidates). | 2 |
| **CLOSED** 🧪 | List of nodes **already inspected**. Introduced to avoid loops and repeated work; later also used to rebuild the path. In DFS/BFS it is **cons-ed**, so printed it is *newest first*. | 2 |
| **Node pair `(node, parent)`** 🧪 | Item stored in OPEN/CLOSED so the path can be rebuilt. Triples add depth `(node, parent, depth)` (DFID) or $h$ `(node, parent, h)` (Best-First). | 2 |
| **Parent pointer** | Back-link from a node to the node it was generated from; used by Dijkstra/A\* instead of node pairs. | 2/5 |
| **`MakePairs(nodeList, parent)`** | Turns a list of nodes into a list of `(node, parent)` pairs, preserving order. | 2 |
| **`RemoveSeen(nodeList, OPEN, CLOSED)`** 🧪 | Drops every node that already occurs in OPEN **or** CLOSED; keeps `MoveGen` order. | 2 |
| **`ReconstructPath(nodePair, CLOSED)`** | Walks parent links back to the start, using `SkipTo` to find each parent in CLOSED; returns the path start→goal. | 2 |
| **`SkipTo(parent, nodePairs)`** | Drops elements from the front of a list until the pair whose node equals `parent` is at the head. | 2 |
| **Simple-Search-1 / -2** | Non-deterministic search (pick *some* node from OPEN). Version 2 adds CLOSED and `MoveGen(N) − CLOSED`. Version 1 can loop forever. | 2 |
| **Cons (`:`)** 🧪 | Put an **element** at the **head** of a list: `3 : [2,1] = [3,2,1]`. | 2 |
| **Append (`++`)** 🧪 | Join **two lists**: `[o,u,t] ++ [r,u,n] = [o,u,t,r,u,n]`. ⚠️ `:` takes element + list, `++` takes list + list. | 2 |
| **`head` / `tail`** | First element of a list / the list without its first element. | 2 |
| **List vs tuple** | List: any number of items; tuple: fixed number, possibly of different kinds. `first`, `second` select tuple components; `_` is a "don't care". | 2 |
| **Node order** 🧪 | The order in which nodes are added to / removed from OPEN and CLOSED. The auto-grader marks answers **wrong with no partial marks** if node order differs. | 2 |
| **Tie-breaking rule** 🧪 | When several nodes have the same (best) cost, **sort them alphabetically by node label** and take from the head (Week 3 sheet). | 3 |
| **Branching factor $b$** | Average/uniform number of children per node. | 2 |
| **Depth $d$** | Depth of the (shallowest) goal; start node is at depth 0. | 2 |
| **Evaluation criteria** 🧪 | Four ways to judge an algorithm: **time, space, quality of solution, completeness**. | 2 |
| **Completeness** 🧪 | The algorithm **systematically searches the whole space**, so it finds a solution whenever one exists (finite-length path). | 2 |
| **Quality of solution** | In Weeks 2–4: number of moves (BFS gives the fewest). In Week 5+: **path cost**. | 2/5 |
| **Sense of direction** 🧪 | Being drawn towards the goal. DFS/BFS/DFID/B&B/Dijkstra have **none** (blind); Best-First, A\* have it (through $h$). | 3 |
| **Blind (uninformed) search** | Uses no knowledge about where the goal lies (DFS, BFS, DFID, B&B). | 2 |
| **Informed (heuristic) search** | Uses a heuristic $h$ to guide the search. | 3 |
| **Implicit graph** | The graph is not stored; `MoveGen` produces neighbours as needed. | 2 |

---

## 2. Blind search: DFS, BFS, DFID (Week 2)

| Term | Definition | Wk |
|---|---|---|
| **DFS (Depth-First Search)** 🧪 | Pick the **head** of OPEN; add new children at the **front**: `OPEN ← newPairs ++ (tail OPEN)` (OPEN is a **stack**). Linear space; not shortest; can be lost on infinite branches. | 2 |
| **BFS (Breadth-First Search)** 🧪 | Same but children at the **back**: `OPEN ← (tail OPEN) ++ newPairs` (OPEN is a **queue**). Shortest path (fewest moves); exponential space. | 2 |
| **Stack / queue** | LIFO / FIFO structures. A stack makes DFS, a queue makes BFS. | 2 |
| **Depth-bounded DFS (`DB-DFS`)** | DFS that does **not generate children** of nodes with `depth = depthBound`. | 2 |
| **`depthBound`** | The depth cut-off, raised by 1 each round in DFID (start 0). | 2 |
| **DFID (Depth-First Iterative Deepening)** 🧪 | Repeated DB-DFS with bounds 0, 1, 2, …: shortest-path guarantee of BFS with **linear space**; extra work about $\tfrac{b}{b-1}$. | 2 |
| **`count` / `previousCount`** 🧪 | `count` = number of nodes added to OPEN in one DB-DFS (`count + length newPairs`). DFID stops when a path is found **or** `previousCount = count` (nothing new was generated ⇒ finite space exhausted). `count` starts at −1. | 2 |
| **DFID-N** 🧪 | Line 21 `RemoveSeen(neighbours, OPEN, CLOSED)`: opens **only new nodes**, never reopens. **May miss the shortest path.** | 2 |
| **DFID-C** 🧪 | Line 21 `RemoveSeen(neighbours, OPEN, [])`: also **reopens** nodes in CLOSED but not OPEN. **Guarantees shortest path**; CLOSED used only to rebuild the path (needs depth). | 2 |
| **Reopening a node** | Generating a node again although it is in CLOSED (not in OPEN). | 2 |

---

## 3. Heuristic search and local search (Weeks 3–4)

| Term | Definition | Wk |
|---|---|---|
| **Heuristic function $h(n)$** 🧪 | A static, cheap **estimate** of how close $n$ is to the goal (distance-to-go). "Can see the map but not the river." | 3 |
| **Hamming distance (8-puzzle)** | Number of tiles **out of place**. | 3 |
| **Manhattan distance** 🧪 | Sum of horizontal + vertical grid distances (of each tile / to the goal); no square roots. | 3 |
| **Euclidean distance** | Straight-line distance, used on maps. | 3 |
| **Evaluation / objective / fitness function** | The value being optimised; $h$ in different names (fitness in GA). | 3/4 |
| **Best-First Search** 🧪 | OPEN kept **sorted by $h$**: `OPEN ← sort_h(newPairs ++ tail OPEN)`. Complete (finite graph), **not optimal**. | 3 |
| **`sort_h`** | Sort from **best to worst** $h$-value (lowest first for distance, highest for score). | 3 |
| **Greedy** | Always take the locally best-looking choice. | 3 |
| **Hill Climbing** 🧪 | Keep only the current node; move to the best neighbour while it is **better**; return `bestEver`. $O(1)$ space; incomplete. | 3 |
| **`bestEver`** | Best node seen so far; returned by hill climbing, beam search, tabu search, SA. | 3 |
| **Local maximum / minimum** 🧪 | A node better than all its neighbours but not the global best. | 3 |
| **Plateau** | Region where neighbours have the **same** value (no gradient). | 3 |
| **Ridge** | In the lecture's SAT landscape, an edge between two equal-valued nodes (hill climbing cannot move along it). | 3 |
| **Global optimum** | The best node of the whole space. | 3 |
| **Neighbourhood function** 🧪 | The `MoveGen` of a solution-space problem. Denser neighbourhood ⇒ fewer local optima, but more work per step. | 3 |
| **$N_i$ (bit flips)** | Neighbourhood "flip exactly $i$ bits": $\lvert N_i\rvert=\binom{n}{i}$; all non-empty subsets $=2^n-1$. | 3 |
| **VND (Variable Neighbourhood Descent)** 🧪 | Run hill climbing with a list of neighbourhoods ordered **sparse → dense**, feeding each result to the next. | 3 |
| **Beam search (course version)** 🧪 | Keep the **$w$ best** nodes per layer: `OPEN ← take w (sort_h neighbours)`; stops when the best of the new layer is not better than `bestEver`. Duplicates preserved. | 3 |
| **Beam width $w$** | Number of nodes kept per layer. | 3 |
| **`take n LIST`** 🧪 | At most $n$ items from the front of a list: `take 3 [a,t] = [a,t]`. | 3 |
| **`Move-Gen(OPEN)`** | `MoveGen` applied to every node in a list, results appended in order; **duplicates are kept**. | 3 |
| **Exploration vs exploitation** 🧪 | Exploitation = follow the heuristic (hill climbing); exploration = deliberately move away (tabu, SA, GA mutation). | 4 |
| **Best-Neighbour Search** | Always move to the best neighbour **even if worse**; remember `bestEver`; may cycle. | 4 |
| **Tabu search** 🧪 | Best-neighbour search with a **memory**: recently changed positions are forbidden. | 4 |
| **Tabu tenure `tt` / memory array $M$** 🧪 | Number of moves for which a changed position stays forbidden; $\text{tabu}(i)=\text{yes}$ iff $M(i)>0$. | 4 |
| **Aspiration criterion** 🧪 | A tabu move is allowed anyway if it gives a value **better than the best ever seen**. | 4 |
| **Frequency array $F$ / penalty** 🧪 | $F(i)$ counts how often position $i$ was changed; `value(i) − Penalty(F(i))` discourages over-used moves (**diversification**). | 4 |
| **Diversification** | Pushing the search into new regions (frequency penalty, restarts, mutation). | 4 |

---

## 4. Solution-space problems: SAT and TSP (Weeks 3–4)

| Term | Definition | Wk |
|---|---|---|
| **Solution-space search** 🧪 | Every node is a **candidate solution**; `GoalTest` scores any node; `MoveGen` = neighbourhood function. | 3 |
| **Candidate solution** | A complete (maybe poor) answer, e.g. a bit-string or a tour. | 3 |
| **SAT (satisfiability)** | Find truth values making a Boolean formula true. NP-complete; space $2^n$. | 3 |
| **CNF (conjunctive normal form)** | AND of **clauses**, each clause an OR of **literals**. | 3 |
| **Clause / literal** | Clause: OR of literals; literal: a variable or its negation. | 3 |
| **TSP (Travelling Salesman Problem)** | Shortest tour visiting each city once and returning. NP-hard. | 3 |
| **Tour** | A permutation of cities: every city has exactly **one incoming and one outgoing** edge. Distinct symmetric tours: $(N-1)!/2$. | 3 |
| **Nearest-Neighbour heuristic** | Start anywhere; always go to the nearest city that doesn't close the loop early or form a fork. | 3 |
| **Greedy heuristic (TSP)** | Sort **edges** by cost; add the cheapest edge that creates no premature loop or fork. | 3 |
| **Savings heuristic** 🧪 | Pick a **base city**, make $N-1$ two-edge sub-tours, compute $s(a,b)=c(n,a)+c(n,b)-c(a,b)$, sort **descending**, merge tours when $(n,a),(n,b)$ lie in different tours (remove those, insert $(a,b)$). | 3 |
| **Base city** | The anchor city $n$ of the savings heuristic. | 3 |
| **Premature loop / fork (branching)** | A sub-tour closing too early / a city with 3+ tour edges — both forbidden. | 3 |
| **$k$-edge exchange** | TSP neighbourhood: remove $k$ edges and reconnect; $\binom{n}{k}$ choices. | 3 |
| **Path representation (tour)** | Tour written as an ordered list of cities. | 4 |

---

## 5. Stochastic and population methods (Week 4)

| Term | Definition | Wk |
|---|---|---|
| **Random walk** | Move to a **random** neighbour each step; keep `bestNode`. | 4 |
| **Iterated hill climbing / random restart** | Run hill climbing from many random starts; keep the best result. | 4 |
| **Simulated Annealing (SA)** 🧪 | Pick a **random** neighbour; move with probability $\dfrac{1}{1+e^{-\Delta E/T}}$. | 4 |
| **Temperature $T$** | High: near random walk (exploration); low: step function (exploitation). $\Delta E=0\Rightarrow P=0.5$. | 4 |
| **$\Delta E$** | $\text{eval(neighbour)}-\text{eval(current)}$ for maximisation. | 4 |
| **Cooling function / epoch** | Rule lowering $T$ after each epoch (a block of moves at one $T$). | 4 |
| **Genetic Algorithm (GA)** 🧪 | Population-based search: fitness → **selection** → **crossover** → **mutation** → replace weakest. | 4 |
| **Population / generation** | The set of $N$ candidates / one iteration of the GA loop. | 4 |
| **Fitness** | Quality value of a member (higher is better). | 4 |
| **Selection (roulette wheel)** 🧪 | Sample members with probability $p_i=f_i/\sum_j f_j$; expected copies $f_i/\bar f$. | 4 |
| **Crossover** | Mix the genes of two parents to make offspring (e.g. single-point: swap tails). | 4 |
| **Mutation** | With **low probability** randomly change a gene; restores lost diversity. | 4 |
| **Offspring** | New candidates produced by crossover/mutation. | 4 |
| **Cycle crossover (CX)** | TSP crossover preserving each city's **position** (alternating cycles from parents). | 4 |
| **Partially Mapped crossover (PMX)** | Copy a segment from parent 1; fill the rest using the segment's mapping; always valid. | 4 |
| **Order crossover (OX)** | Copy a sub-tour; fill the rest in the **order** of the other parent. | 4 |
| **Adjacency representation** | For each city store its successor; alternating-edges crossover can yield sub-cycles. | 4 |
| **Ordinal representation** | Each gene is an index into a shrinking list of remaining cities, so ordinary crossover stays valid. | 4 |
| **Emergence** | Complex global behaviour from simple local rules. | 4 |
| **Game of Life** | Conway's cellular automaton; produces *gliders* and "guns". 🔎 rules: live cell survives with 2–3 live neighbours, dead cell with exactly 3 is born. | 4 |
| **Fractal** | Self-similar pattern from a simple repeated process. | 4 |
| **Ant Colony Optimization (ACO)** 🧪 | Artificial ants build tours stochastically, deposit **pheromone** on their edges, pheromone **evaporates**; shorter tours reinforce. | 4 |
| **Pheromone $\tau$ / stigmergy** | Chemical trail used as indirect communication; stronger trails attract more ants. | 4 |
| **Visibility $\eta$** | Closeness of the next city, $\eta_{ij}=1/d_{ij}$. | 4 |
| **Ant System choice rule** 🔎 | $p_{ij}\propto\tau_{ij}^{\alpha}\eta_{ij}^{\beta}$; update $\tau\leftarrow(1-\rho)\tau+\sum_k Q/L_k$. | 4 |

---

## 6. Optimal search: Branch & Bound, Dijkstra, A\* (Week 5)

| Term | Definition | Wk |
|---|---|---|
| **Optimal solution** | The solution with least **cost** (not fewest moves). | 5 |
| **British Museum Procedure** | Explore the whole space and return the best; optimal but mindless. | 5 |
| **Refinement (strategy)** 🧪 | Tag candidates with an estimate of the cost of the **complete** solution; **refine the best one** until the best is fully refined. | 5 |
| **Fully refined solution** | A candidate that describes exactly one complete solution. | 5 |
| **Lower bound (estimate)** 🧪 | An estimate that **never exceeds** the true cost. Must hold for optimality; **higher** lower bounds ⇒ more pruning. | 5 |
| **Pruning** | Discarding candidates whose bound shows they cannot win. | 5 |
| **Branch & Bound (TSP)** | Root = set of all tours; split into tours **with** / **without** an edge; bound = $\tfrac12\sum_i(\text{two smallest entries of row } i)$. | 5 |
| **Branch & Bound (state space, `BnB`)** 🧪 | OPEN holds `(path, g)`; expand the **cheapest path**; no direction; paths stored reversed (`reverse path` at the end). | 5 |
| **`sort_g`** | Sort OPEN by $g$ (cheapest first). | 5 |
| **`BnB-2`** | Variation preventing cyclic expansions ($S,\dots,A,\dots,S,\dots,A$). | 5 |
| **Generalized BnB** | Start with all possible solutions; repeatedly refine the least-estimated-cost one until the cheapest is fully refined. | 5 |
| **Edge cost $k(m,n)$** | Cost of moving from $m$ to $n$. | 5 |
| **$g(n)$** 🧪 | Cost of the best path **found so far** from $S$ to $n$. | 5 |
| **$h(n)$** | Estimated cost from $n$ to the goal. | 3/5 |
| **$f(n)=g(n)+h(n)$** 🧪 | Estimated cost of the complete solution **through $n$**. | 5 |
| **$g^*,\,h^*,\,f^*$** 🧪 | **Optimal** costs: $g^*(n)$ from $S$ to $n$; $h^*(n)$ from $n$ to goal; $f^*(n)=g^*(n)+h^*(n)$; $f^*=f^*(S)$ = optimal solution cost. $g^*(n)\le g(n)$ always. | 5 |
| **Dijkstra's algorithm** 🧪 | One copy per node with best cost and parent pointer; colour the **cheapest white node black**, then **relax** its neighbours. Black nodes are final. | 5 |
| **White / black node** | Not yet / already finalised (≈ OPEN-or-unseen / CLOSED). | 5 |
| **Relaxation** | Update `cost(m)` and parent if a cheaper path through $n$ is found. | 5 |
| **A\* algorithm** 🧪 | Dijkstra + heuristic: expand the lowest-$f$ node. Optimal if $h$ is admissible. | 5 |
| **Algorithm A (vs A\*)** | The same algorithm; the "$\star$" signals **admissibility** is guaranteed. | 5 |
| **Three cases of A\*** 🧪 | New node → add to OPEN; node on OPEN with cheaper path → update; node on **CLOSED** with cheaper path → update and **Propagate-Improvement**. | 5 |
| **`Propagate-Improvement`** 🧪 | Recursively re-parent and lower $g,f$ of descendants after a closed node got a cheaper path. | 5 |
| **Admissible algorithm** 🧪 | Guaranteed to return an **optimal** solution whenever one exists. | 5 |
| **Admissible heuristic** 🧪 | $h(n)\le h^*(n)$ for all $n$ (**underestimates**). | 5 |
| **Underestimate / overestimate** | $h<h^*$ (safe) / $h>h^*$ (may return a non-optimal path; the $P/Q$ example). | 5 |
| **$\epsilon$-condition** 🧪 | Every edge cost $\ge\epsilon>0$ for a fixed constant (needed to avoid infinite paths of finite cost, e.g. $1+\tfrac12+\tfrac14+\dots=2$). | 5 |
| **Admissibility conditions (A\*)** 🧪 | (1) finite branching factor, (2) edge cost $\ge\epsilon>0$, (3) $h\le h^*$. | 5 |
| **More informed heuristic** 🧪 | $h_1\le h_2\le h^*$: $h_2$ is more informed ⇒ $A_2^*$ expands a subset of the nodes expanded by $A_1^*$. | 5 |
| **Perfect heuristic** | $h=h^*$ (not available in practice); $h\equiv0$ turns A\* into B&B. | 5 |

---

## 7. Variations of A\* and space saving (Week 6)

| Term | Definition | Wk |
|---|---|---|
| **Weighted A\* (WA\*)** 🧪 | $f(n)=g(n)+w\cdot h(n)$. $w=0$: B&B; $w=1$: A\*; $w\to\infty$: Best-First. Fewer nodes, **not admissible** for $w>1$. | 6 |
| **Monotone (consistent) heuristic** 🧪 | $h(m)-h(n)\le k(m,n)$ for every edge $m\to n$: $h$ underestimates the cost of **each edge**. Implies $f$ non-decreasing, $g=g^*$ at expansion, **no reopening**. | 6 |
| **Monotone ≠ admissible** ⚠️ | Monotone is the stronger condition (🔎 monotone + $h(\text{goal})=0$ ⇒ admissible). | 6 |
| **Sequence alignment** | Aligning two DNA/RNA strings to measure similarity; solved by A\* on a grid. | 6 |
| **Mismatch penalty / indel** | Cost of aligning different characters / cost of inserting a **gap** (insertion–deletion). | 6 |
| **Needleman–Wunsch** | 1970 dynamic-programming alignment algorithm (blind, like B&B). | 6 |
| **Alignment grid** | $(N+1)(M+1)$ nodes; moves: diagonal (match/mismatch), horizontal/vertical (indel). OPEN grows **linearly**, CLOSED **quadratically**. | 6 |
| **Leaking back** | A search without CLOSED regenerating nodes it already expanded. | 6 |
| **Frontier search** 🧪 | Keep only OPEN; each OPEN node carries **barred (tabu) neighbours** that must not be regenerated; CLOSED is deleted. | 6 |
| **Barred list** | Closed neighbours a node may not generate again. | 6 |
| **Relay layer / relay node** | Layer of nodes about half-way ($g\approx h$) kept so the path can be rebuilt. | 6 |
| **DCFS (Divide-and-Conquer Frontier Search)** | Recursively solve start→relay and relay→goal; time $\approx T(d)\cdot d$, far less space. | 6 |
| **SMGS** 🧪 | Smart (sheet: *Sparse*) Memory Graph Search: A\* with CLOSED split into **BOUNDARY** and **KERNEL**; relay layers created **only when memory runs out**. | 6 |
| **Interior set $I$** | Nodes whose lowest-cost path is already found. | 6 |
| **Kernel** 🧪 | Closed nodes whose **neighbours are all closed**: $\{k\in I\mid\forall p\in\text{Pred}(k):p\in I\}$ — deletable. | 6 |
| **Boundary** 🧪 | $I\setminus\text{KERNEL}$: closed nodes with **at least one OPEN child**; kept to prevent leaking. | 6 |
| **$\text{Pred}(k)$** | Set of predecessors of $k$ in the underlying graph. | 6 |
| **Upper bound $U$** 🧪 | Cost of any known solution (e.g. from beam search); **prune nodes with $f>U$**. | 6 |
| **BFHS (Breadth-First Heuristic Search)** | BFS expanding only nodes with $f\le U$; admissible. | 6 |
| **Beam stack search** 🧪 | Beam search with backtracking; a **beam stack** stores per level the window $[f_{\min},f_{\max})$; admissible within $U$. | 6 |
| **D&C beam search / D&C beam stack search** | Beam search keeping only 3 layers ($O(1)$, inadmissible) / with regeneration from the start (admissible). | 6 |
| **IDA\* (Iterative Deepening A\*)** 🧪 | Series of DFS searches with an **$f$-bound**; first bound $h(S)$; next bound = **smallest $f$ that exceeded the old bound**. Linear space, repeated work. ⚠️ DFID raises the bound by 1. | 6 |
| **$\delta$-increment (IDA\*)** | Raise the bound by a constant instead: fewer rounds, **optimality lost**. | 6 |
| **RBFS (Recursive Best-First Search)** 🧪 | Linear-space best-first: follow the best child while its $f\le$ the **second-best (alternative)** value; else **roll back** and back up the best child's $f$. | 6 |
| **Rollback / backed-up value** | Deleting a subtree and storing the minimum child $f$ in the parent as a better estimate. | 6 |
| **Thrashing** | RBFS repeatedly switching between similar branches, re-expanding nodes. | 6 |

---

## 8. Game playing (Week 7)

| Term | Definition | Wk |
|---|---|---|
| **Game theory** | Study of strategic decisions among interacting rational agents (von Neumann, Morgenstern, Nash). | 7 |
| **Rational agent** | Perfect reasoner acting only in its **self-interest** to maximise its own payoff. | 7 |
| **Payoff** | Numeric outcome for a player (can be negative). | 7 |
| **Strategy (game theory)** | A complete plan of what a player does. | 7 |
| **Nash equilibrium** 🧪 | Outcome from which **no player gains by changing alone**. In game trees it is the **minimax value**. | 7 |
| **Prisoner's dilemma** 🧪 | Cooperate/defect game with $T>R>P>S$ (Temptation, Reward, Punishment, Sucker); equilibrium is **(defect, defect)**, worse for both than mutual cooperation. | 7 |
| **Pareto optimal** 🔎 | No outcome makes one player better off without making another worse off. | 7 |
| **Zero-sum / positive-sum / negative-sum** 🧪 | Payoffs total 0 (chess) / most gain (cooperation) / most lose (price war). | 7 |
| **Incomplete (imperfect) information** | Players can't see everything (bridge, poker). | 7 |
| **Stochastic game** | Chance events (dice, backgammon). | 7 |
| **Board game (course sense)** 🧪 | Two-player, zero-sum, complete information, alternating moves, deterministic. | 7 |
| **Game tree** 🧪 | Layered tree of positions; MAX moves at even levels, MIN at odd levels; leaf labels W/D/L ($+1,0,-1$) from MAX's view. | 7 |
| **MAX / MIN** | The player we program (square nodes) / the opponent (circle nodes). | 7 |
| **Ply** 🧪 | One move by **one** player (a layer of the game tree). | 7 |
| **$k$-ply look-ahead** | Search the tree to depth $k$, evaluate the horizon, make the best move, repeat after the opponent moves. | 7 |
| **Horizon** | The leaf layer of the $k$-ply tree where the evaluation function is applied. | 7 |
| **Minimax value / rule** 🧪 | Back up **max** at MAX nodes and **min** at MIN nodes. | 7 |
| **Strategy for MAX (game tree)** 🧪 | Subtree with **one** child at each MAX node and **all** children at each MIN node; value = **minimum** of its leaves. | 7 |
| **Winning strategy** | A strategy all of whose leaves are wins. | 7 |
| **Evaluation function** 🧪 | Static function estimating a position's value in $[-1,+1]$ (positive good for MAX); material + positional. | 7 |
| **Material / positional strength** | Piece count & weights / mobility, centre control, king safety, pawn structure. | 7 |
| **Shannon's evaluation** | Weighted piece-difference (K200, Q9, R5, B3, N3, P1) with penalties for doubled/blocked/isolated pawns and a mobility term. | 7 |
| **Zugzwang** | Position where **having to move** is a disadvantage. | 7 |
| **Fork / pin / discovered attack** | Chess tactics a good evaluation or look-ahead must see. | 7 |
| **Horizon effect** 🧪 | A threat is pushed beyond the search depth by delaying moves; remedy: **secondary search** for stability. | 7 |
| **Minimax algorithm** | Depth-first sweep of the whole $k$-ply tree; no pruning. | 7 |
| **Alpha-beta** 🧪 | Depth-first, left-to-right with pruning ($\alpha\ge\beta$ 🔎); amount of pruning depends on **move ordering**; same value as minimax. | 7 |
| **SSS\*** 🧪 | Best-first game-tree search (Stockman, 1979): refine the **best cluster of strategies** using upper bounds; OPEN of `(node, status, h)` triples; terminates when the **root is solved** at the head. | 7 |
| **Cluster (of strategies)** 🧪 | A partial strategy standing for all strategies that extend it; its leaf value is an **upper bound**. | 7 |
| **Initial clusters** | Built by taking **all** children at MAX and **one** child at MIN — the opposite of a strategy. | 7 |
| **Live / solved node** 🧪 | *Live*: bound $h$ not yet confirmed; *solved*: value final. | 7 |
| **Forward / backward phase** | Forward: expand to horizon building clusters; backward: apply minimax backup / refine. | 7 |
| **Alpha cut-off (SSS\*)** | When a MIN node is solved, siblings of its MAX parent are **removed** from OPEN. | 7 |
| **Opening book** | Stored opening moves (chess always starts the same). | 7 |

---

## 9. Automated planning (Week 8)

| Term | Definition | Wk |
|---|---|---|
| **Automated (domain-independent) planning** | Planners that work across domains given a **description** (PDDL) instead of a hand-written `MoveGen`. | 8 |
| **Action-centric view** | Actions are named objects with applicability/relevance conditions, so plans are **sequences of actions**, not states. | 8 |
| **State-space planning / plan-space planning** 🧪 | Search over states (plan is a by-product) / search directly over partial plans (no states). | 8 |
| **STRIPS** 🧪 | Stanford Research Institute Problem Solver — the simplest domain: finite, static, completely observable, one agent, hard goals on the final state, instantaneous deterministic actions. | 8 |
| **State transition system $\Sigma=(S,A,\gamma)$** | States, actions and the transition function $\gamma(s,a)$. | 8 |
| **PDDL** | Planning Domain Definition Language: objects, predicates, initial state, goal, operators. Versions add conditional effects, numeric fluents/durative actions (2.1), derived predicates and timed literals (2.2), trajectory & soft constraints (3.0), object fluents (3.1). | 8 |
| **Predicate / "goal" (planning sense)** 🧪 | An atomic fact such as `on(A,B)`. The course uses *goal* and *predicate* **interchangeably**. | 8 |
| **Goal description** | A **partial** description of a state (set of predicates); stands for many states. | 8 |
| **Operator vs action** 🧪 | Operator: generic with variables (`pickup(?x)`); **action**: ground instance (`pickup(A)`). | 8 |
| **Precondition** | Predicates that must hold in the state for an action to be applicable. | 8 |
| **Positive / negative effects (add / delete list)** 🧪 | Predicates made true / made false by the action: $\text{eff}^+$, $\text{eff}^-$. | 8 |
| **Blocks world** | One arm, blocks on a table; predicates `on`, `ontable`, `clear`, `holding`, `armempty`; operators `pickup`, `putdown`, `stack`, `unstack`. | 8 |
| **Applicable action** 🧪 | $\text{pre}(a)\subseteq s$ (forward). | 8 |
| **Progression** 🧪 | $s'=(s\setminus\text{eff}^-)\cup\text{eff}^+$; always yields a legal state (**sound**). | 8 |
| **Relevant action** 🧪 | $\text{eff}^+\cap G\neq\emptyset$ and $\text{eff}^-\cap G=\emptyset$ (backward). | 8 |
| **Regression** 🧪 | $G'=(G\setminus\text{eff}^+)\cup\text{pre}$; **not closed** over the state space. | 8 |
| **Plan / valid plan (solution)** | Sequence of actions; valid iff $G\subseteq\gamma(s_0,\pi)$. | 8 |
| **FSSP / BSSP** 🧪 | Forward / backward state-space planning. FSSP: sound, high branching. BSSP: low branching, unsound. | 8 |
| **Spurious sub-goal** | A regressed goal set that describes no legal state (e.g. `holding(A)` and `holding(B)`); needs a **validity check** by progression. | 8 |
| **Linear planning** | Solve the conjuncts of a goal **one at a time**, concatenating sub-plans. | 8 |
| **Goal Stack Planning (GSP)** 🧪 | Backward goal-directed search that builds the plan **forward** using a stack of goals, actions and preconditions. | 8 |
| **`push_set(G)`** | Push the **compound goal** first, then the individual goals (last pushed = solved first). | 8 |
| **Compound goal** | The conjunction of all goals; re-checked after the parts are solved. | 8 |
| **Non-serialisable sub-goals** 🧪 | Goals for which no solving order gives an optimal plan (solving one undoes another). | 8 |
| **Sussman's anomaly** 🧪 | Blocks problem (C on A, B on table; goal A on B, B on C): optimal 6-step plan needs interleaving; linear planners fail to find it. | 8 |
| **Partial plan $\langle A,O,L,B\rangle$** 🧪 | Actions, ordering links, causal links, binding constraints. | 8 |
| **Partial-order planning (POP) = plan-space planning (PSP)** | Search over partial plans, fixing flaws. | 8 |
| **$A_0$ and $A_\infty$** 🧪 | Dummy first action (no preconditions, effects = start state) and last action (preconditions = goal, no effects). | 8 |
| **Ordering link $A_i\prec A_j$** | $A_i$ must occur before $A_j$. | 8 |
| **Causal link $A_i\xrightarrow{P}A_j$** 🧪 | $A_i$ (**producer**) achieves $P$, consumed by $A_j$ (**consumer**); implies $A_i\prec A_j$. | 8 |
| **Binding constraints** | Restrictions on variables ($x\neq y$, $x=A$, …). | 8 |
| **Flaw** 🧪 | Something preventing a partial plan from being a solution: **open goal** or **threat**. | 8 |
| **Open goal** | A precondition with **no causal link** supporting it. | 8 |
| **Threat** 🧪 | An action that can *possibly* delete $P$ between producer and consumer: unifiable negative effect, can come after $A_i$ **and** before $A_j$. | 8 |
| **Separation / promotion / demotion** 🧪 | Resolve a threat by **binding** so effects don't unify / ordering the threat **before the producer** / ordering it **after the consumer**. | 8 |
| **Unification** | Making two predicates identical by binding variables. | 8 |
| **Solution plan (POP)** | A partial plan with **no flaws**. | 8 |
| **Trajectory / soft constraints** | Constraints on the path / goals that cost a penalty if violated. | 8 |
| **Durative action / fluent** | Action taking time / quantity that changes (e.g. fuel). | 8 |
| **PSPACE-complete** | Even simplest planning needs polynomial space but exponential time. | 8 |

---

## 10. Confusable pairs — quick contrast table

| Pair | Distinction |
|---|---|
| **OPEN vs CLOSED** | OPEN = generated, not inspected; CLOSED = inspected. |
| **`:` vs `++`** | Cons an element at the head vs append two lists. |
| **DFS vs BFS** | New nodes at the **front** (stack) vs at the **back** (queue). |
| **DFID-N vs DFID-C** | `RemoveSeen(…, OPEN, CLOSED)` (no reopening, may miss shortest) vs `RemoveSeen(…, OPEN, [])` (reopens, shortest guaranteed). |
| **State space vs search space** | Graph of states vs tree unrolled from the start. |
| **Planning vs configuration problem** | Path/actions vs final state. |
| **Admissible vs monotone** | $h\le h^*$ vs $h(m)-h(n)\le k(m,n)$ (monotone is stronger). |
| **Admissible vs more informed** | Never overestimates vs larger (closer to $h^*$) while staying admissible. |
| **Lower vs upper bound** | Never above true cost (A\*, B&B) vs a known solution's cost ($U$ for pruning). |
| **A\* vs Dijkstra** | A\* adds $h$ and can reopen CLOSED nodes (Propagate-Improvement); Dijkstra never reopens. |
| **B&B vs Best-First vs A\*** | Rank by $g$ / by $h$ / by $g+h$. |
| **IDA\* vs DFID** | Bound is an **$f$ value** (next-smallest exceeding) vs **depth +1**. |
| **IDA\* vs RBFS** | Repeated DFS rounds, no direction vs best-first with rollback and backed-up values. |
| **Kernel vs boundary (SMGS)** | All neighbours closed (deletable) vs has an OPEN child (kept). |
| **Frontier search vs SMGS** | Always splits at half-way relay vs creates relay layers only when memory is exhausted. |
| **Beam search (hill-climbing version) vs beam search with $f$** | Stop when best of layer isn't better than `bestEver` (Weeks 3–4) vs rank by $f=g+h$ for path-finding (Week 6). |
| **Strategy vs cluster (games)** | One child at MAX / all at MIN vs (SSS\* initial) all at MAX / one at MIN. |
| **Live vs solved (SSS\*)** | Bound not final vs value final. |
| **Alpha-beta vs SSS\*** | Blind depth-first, order-dependent vs best-first with bounds. |
| **Applicable vs relevant** | Preconditions ⊆ state (forward) vs adds intersect goal and deletes don't (backward). |
| **Progression vs regression** | Sound, always a legal state vs unsound, may be inconsistent. |
| **Ordering link vs causal link** | Plain "before" vs producer–proposition–consumer (implies ordering). |
| **Open goal vs threat** | Missing support vs existing support that may be broken. |
| **Promotion vs demotion** | Threat before producer vs threat after consumer. |
| **Operator vs action** | With variables vs ground instance. |
| **Exploration vs exploitation** | Leave the gradient (SA at high $T$, mutation, tabu penalty) vs follow it (hill climbing, SA at low $T$). |

---

## 11. Notation cheat-sheet

| Symbol | Meaning |
|---|---|
| `x : L` | cons; `L1 ++ L2` append; `head`, `tail` |
| `(N, _) ← nodePair` | destructuring with don't-care |
| $b,\ d$ | branching factor, goal depth |
| $g,\ h,\ f$ | cost so far, heuristic estimate, $g+h$ |
| $g^*,\ h^*,\ f^*$ | optimal counterparts |
| $k(m,n)$ | edge cost |
| $\epsilon$ | minimum edge cost |
| $w$ | weight (WA\*) or beam width (beam search) |
| $U$ | upper bound on the optimal cost |
| $T,\ \Delta E$ | SA temperature; change in evaluation |
| $\tau,\ \eta,\ \rho,\ \alpha,\ \beta$ | ACO pheromone, visibility, evaporation, exponents |
| $\gamma(s,a)$ | planning transition function |
| $\text{pre},\ \text{eff}^+,\ \text{eff}^-$ | preconditions, add list, delete list |
| $A_0,\ A_\infty$ | dummy start/end actions of a partial plan |
| $\prec$ | ordering link ("before") |
| `?x` | planning variable |

---

## 12. Alphabetical index

(Term → section.) **A**: A\* 6 · $A_0/A_\infty$ 9 · Action-centric view 9 · Admissible (algorithm / heuristic) 6 · Alignment grid 7 · Alpha-beta 8 · Applicable 9 · Aspiration criterion 3 · **B**: Backed-up value 7 · Barred list 7 · Base city 4 · Beam search 3 · Beam stack 7 · Best-First 3 · Best-Neighbour 3 · BFHS 7 · BFS 2 · Binding constraints 9 · Blind search 1 · Blocks world 9 · Boundary 7 · Branch & Bound 6 · Branching factor 1 · British Museum 6 · **C**: Candidate solution 4 · Causal link 9 · CLOSED 1 · Cluster 8 · CNF 4 · Compound goal 9 · Completeness 1 · Cons 1 · Crossover (CX, PMX, OX) 5 · **D**: DCFS 7 · Demotion 9 · DFID, DFID-N, DFID-C 2 · DFS 2 · Dijkstra 6 · Diversification 3 · **E**: Emergence 5 · $\epsilon$-condition 6 · Evaluation function 8 · Exploration/exploitation 3 · **F**: Fitness 5 · Flaw 9 · Frequency array 3 · Frontier search 7 · FSSP 9 · **G**: Game tree 8 · Game of Life 5 · GA 5 · `GoalTest` 1 · Goal Stack Planning 9 · $g,h,f$ 6 · **H**: Hamming 3 · Heuristic 3 · Hill climbing 3 · Horizon (effect) 8 · **I**: IDA\* 7 · Indel 7 · Interior set 7 · Iterated hill climbing 5 · **K**: Kernel 7 · **L**: Live/solved 8 · Local maximum 3 · Lower bound 6 · **M**: Manhattan 3 · MAX/MIN 8 · `MoveGen` 1 · Monotone 7 · Minimax 8 · **N**: Nash equilibrium 8 · Neighbourhood function 3 · Node order 1 · Node pair 1 · Non-serialisable sub-goals 9 · **O**: Open goal 9 · OPEN 1 · Ordering link 9 · **P**: Partial plan 9 · PDDL 9 · Plateau 3 · Ply 8 · POP 9 · Prisoner's dilemma 8 · Progression 9 · Promotion 9 · Propagate-Improvement 6 · **R**: RBFS 7 · Regression 9 · Relevant 9 · `RemoveSeen` 1 · Ridge 3 · Roulette wheel 5 · **S**: SAT 4 · Savings heuristic 4 · Separation 9 · Sense of direction 1 · Simulated annealing 5 · SMGS 7 · SSS\* 8 · STRIPS 9 · Strategy (game tree) 8 · Sussman's anomaly 9 · **T**: Tabu search/tenure 3 · Threat 9 · Tie-breaking 1 · TSP 4 · **U**: Underestimate/overestimate 6 · Upper bound 7 · **V**: VND 3 · **W**: WA\* 7 · **Z**: Zero-sum 8 · Zugzwang 8.

---

*Compiled from the lecture transcripts and algorithm sheets read earlier in this conversation. Where a term is marked 🔎, check your slides for the exact wording the quiz may use.*
