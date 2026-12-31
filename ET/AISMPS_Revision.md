# IITM Course: Combined Revision Notes

> Converted from the downloaded course assessment JSON files.

## Contents

1. [Week 1 Practice Assignment 1](#week-1-practice-assignment-1) (10 questions)
2. [Practice Assignment 1 - (Lists and Tuples)](#practice-assignment-1---lists-and-tuples) (5 questions)
3. [Practice Assignment 12 - (DFS Example)](#practice-assignment-12---dfs-example) (7 questions)
4. [Practice Assignment 13 - (BFS Example)](#practice-assignment-13---bfs-example) (7 questions)
5. [Week 3 Practice Assignment 3](#week-3-practice-assignment-3) (8 questions)
6. [Week 3 - Graded Assignment 3](#week-3---graded-assignment-3) (7 questions)
7. [Practice Assignment 1 (Algorithms)](#practice-assignment-1-algorithms) (5 questions)
8. [Practice Assignment 3 (Heuristic Function Example 1)](#practice-assignment-3-heuristic-function-example-1) (8 questions)
9. [Week 5 - Graded Assignment 5](#week-5---graded-assignment-5) (7 questions)
10. [Week 5 - Practice Assignment](#week-5---practice-assignment) (8 questions)
11. [Week 6 Practice Assignment 6](#week-6-practice-assignment-6) (6 questions)
12. [Week 4 - Graded Assignment 4](#week-4---graded-assignment-4) (20 questions)
13. [Week 7 Practice Assignment 7](#week-7-practice-assignment-7) (6 questions)
14. [Practice Assignment 1B (A*)](#practice-assignment-1b-a) (11 questions)
15. [Practice Assignment 2B (SMGS)](#practice-assignment-2b-smgs) (9 questions)
16. [Week 6 - Graded Assignment 6](#week-6---graded-assignment-6) (18 questions)
17. [Week 9 Practice Assignment 9](#week-9-practice-assignment-9) (7 questions)
18. [Week 9 - Graded Assignment 9](#week-9---graded-assignment-9) (8 questions)
19. [Week 10 Practice Assignment 10](#week-10-practice-assignment-10) (6 questions)
20. [Practice Assignment 3 (Plan Space Planning)](#practice-assignment-3-plan-space-planning) (15 questions)
21. [Week 8 - Graded Assignment 8](#week-8---graded-assignment-8) (20 questions)
22. [Week 12 Practice Assignment 12](#week-12-practice-assignment-12) (6 questions)
23. [Week 12 - Graded Assignment 12](#week-12---graded-assignment-12) (4 questions)

---

# Week 1 Practice Assignment 1

Recorded score: **90** | Submitted: **Yes**

## Question 1 (mcq)

Which of the following components of a biological neuron is

primarily responsible for processing information received from other

neurons in the brain?

- **0.** Dendrites
- **1.** Soma  (**CORRECT**; **YOUR SELECTION**)
- **2.** Axon
- **3.** Synapses

## Question 2 (mcq)

Suppose that the MP neuron model is used to predict whether a particular user will buy a smartphone $`(y=1)`$ or not $`(y=0)`$. Suppose further that the user looks for a set of specifications listed below

```math
\begin{array}{ |c|c| }
\hline
Specification & Yes(1), No(0)\\
\hline
  Front \ Camera & 1 \\
 Screen > \ 6 \ inch & 1\\
 Price < 40K & 0 \\
 5G \ Support & 0 \\
 Branded & 1 \\
 Weight < 170 g & 0\\
 not \ made \ in \ India & 0 \\
\hline
\end{array}
```

The user buys the phone at least if any two of his/her specifications are present, and rejects the phone (despite the other specifications) if it is not made in India.

What is the suitable threshold (θ) value so that the user buys

the phone?

- **0.** 1
- **1.** 0
- **2.** 2  (**CORRECT**; **YOUR SELECTION**)
- **3.** 3
- **4.** 4

## Question 3 (mcq)

In question 2, Which of the specifications listed in the table is an inhibitory input to the MP neuron?

- **0.** Price
- **1.** 5G support
- **2.** not made in India  (**CORRECT**; **YOUR SELECTION**)
- **3.** None of those

## Question 4 (mcq)

Consider the statement: “All Boolean functions cannot be implemented using only excitatory inputs (i.e., without inhibitory inputs).”

Which of the following is correct?

- **0.** True — it holds for some Boolean functions regardless of linear separability.  (**YOUR SELECTION**)
- **1.** True — it holds for non-linearly separable Boolean functions.  (**CORRECT**)
- **2.** False — every Boolean function can be implemented without inhibitory inputs.

## Question 5 (mcq)

Suppose that we represent inputs $`x ∈ \{0, 1\}^ 6`$ of a Boolean

function as vertices of a hypercube in 6 dimensional space. Then the

hyperplane defined by $`x_1 + x_2 + x_3 + x_4 + x_5 + x_6 = 0`$ only touches which

of the following input?

- **0.** (0,0,0,0,1,0)
- **1.** (0,0,0,0,0,1)
- **2.** (0,1,1,0,0,1)
- **3.** (0,0,0,0,0,0)  (**CORRECT**; **YOUR SELECTION**)

## Question 6 (mcq)

We know that a Boolean function maps $`\{0, 1\}^ n → \{0, 1\}`$. How

many linearly separable functions are there when $`n = 1`$?

- **0.** 0
- **1.** 1
- **2.** 2
- **3.** 4  (**CORRECT**; **YOUR SELECTION**)

## Question 7 (mcq)

We know from the lecture that the decision boundary learned by the perceptron is a line in $`\mathbb{R}^2`$. We also observed that it divides the entire space of $`\mathbb{R}^2`$ into two regions, suppose that the input vector $`\mathbf{x} \in \mathbb{R}^5`$, then the perceptron decision boundary will divide the whole $`\mathbb{R}^5`$ space into how many regions?

- **0.** 2  (**CORRECT**; **YOUR SELECTION**)
- **1.** 3
- **2.** 5
- **3.** 4
- **4.** It depends on whether the data points are linearly separable or
  
  not

## Question 8 (mcq)

Consider the following table, where $`x_1`$ and $`x_2`$ are features (packed into a single vector 
```math
\mathbf{x}=\begin{bmatrix}x_1 \\ x_2 \end{bmatrix}
```
) and $`y`$ is a label,

```math
\begin{array}{ |c|c|c| }
\hline
x_1 & x_2 & y\\
\hline
 0 & 0 & 0\\
 0 & 1 & 1 \\
 1 & 0 & 1 \\
 1 & 1& 1\\
\hline
\end{array}
```

Suppose that the perceptron model is used to classify the data points. Suppose further that the weights $`\mathbf{w}`$ are initialized to 
```math
\mathbf{w}=\begin{bmatrix}1 \\ 1 \end{bmatrix}
```
.The following rule is used for classification,

$`y=`$

```math
\begin{cases}
      1, & \text{if}\ \mathbf{w^Tx}>0 \\
      0, & \mathbf{w^Tx} \leq 0
    \end{cases}
```

The perceptron learning algorithm is used to update the weight vector $`w`$. Then, how many times the weight vector $`\mathbf{w}`$ will get updated during the entire training process?

- **0.** 0  (**CORRECT**; **YOUR SELECTION**)
- **1.** 1
- **2.** 2
- **3.** 3
- **4.** Not possible to decide

## Question 9 (mcq)

Consider the following table, where $`x_1`$ and $`x_2`$ are features and $`y`$ is a label

```math
\begin{array}{ |c|c|c| }
\hline
x_1 & x_2 & y\\
\hline
 0 & 0 & 1\\
 0 & 1 & 1 \\
 1 & 0 & 1 \\
 1 & 1&  0 \\
\hline
\end{array}
```

Assume that the elements in $`\mathbf{w}`$ are initialized to zero and perceptron learning algorithm is used to update the weights $`\mathbf{w}`$. If the learning algorithm runs for long enough iterations, then

- **0.** The algorithm converges (i.e., no further weight updates) after
  
  some iterations  (**CORRECT**; **YOUR SELECTION**)
- **1.** The algorithm never converge
- **2.** The classification error becomes zero eventually  (**CORRECT**; **YOUR SELECTION**)
- **3.** The classification error remains greater than zero

## Question 10 (mcq)

The statement that “In perceptron model, the weight vector **w**

is always orthogonal to the linear decision boundary” is

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

---

# Practice Assignment 1 - (Lists and Tuples)

Recorded score: **97** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

This assignment will help you to understand the constructs used in the algorithms presented in this course.

Which of the following is a tuple?

- **0.** [12,8,5]
- **1.** (12,8,5)  (**CORRECT**; **YOUR SELECTION**)
- **2.** ((12,8,5),[12,8,5],null)  (**CORRECT**; **YOUR SELECTION**)

## Question 2 (mcq)

Which of the following is a list?

- **0.** [ ]  (**CORRECT**; **YOUR SELECTION**)
- **1.** 12:8:5:[ ]  (**CORRECT**; **YOUR SELECTION**)
- **2.** [12,8,5]  (**CORRECT**; **YOUR SELECTION**)
- **3.** (5,8):(8,1):[ ]  (**CORRECT**; **YOUR SELECTION**)
- **4.** [(5,8),(8,1)]  (**CORRECT**; **YOUR SELECTION**)
- **5.** [5,8]:[8,1]:[ ]  (**CORRECT**; **YOUR SELECTION**)
- **6.** [[5,8],[8,1]]  (**CORRECT**)

## Question 3 (mcq)

The “:” operator is used to __________ .

- **0.** add a single element to the left end (front) of a list  (**CORRECT**; **YOUR SELECTION**)
- **1.** add a single element to the right end (rear) of a list
- **2.** concatenate two lists

## Question 4 (mcq)

The “++” operator is used to __________ .

- **0.** add a single element to the left end (front) of a list
- **1.** add a single element to the right end (rear) of a list
- **2.** concatenate two lists  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (mcq)

Which of the following evaluates to **[2,7,1,8]?**

- **0.** 2:7:1:8:[ ]  (**CORRECT**; **YOUR SELECTION**)
- **1.** 2:[7,1,8]  (**CORRECT**; **YOUR SELECTION**)
- **2.** 2 ++ [7,1,8]
- **3.** [2] ++ [7,1,8]  (**CORRECT**; **YOUR SELECTION**)

---

# Practice Assignment 12 - (DFS Example)

Recorded score: **71** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

Use the DFS/BFS/DFID-N/DFID-C algorithms listed in Week 2 notes. More importantly, pay attention to the order in which nodes are opened and closed by the algorithms. The answers depend on the order in which nodes are processed and how lists are created and read by the algorithms.

A state space is shown below, where the start state is S and the goal state is G, the two way edges (reversible moves) are shown as undirected edges and one way edges (irreversible moves) are shown as directed edges. The MoveGen function returns neighbours in alphabetical order.

![image](images/9334b6cc31410123.png)

Run the DFS algorithm given in Week 2 notes, it adds to OPEN only new neighbours, i.e., neighbours that are not present in OPEN or CLOSED lists. Run the algorithm to completion then answer the questions in this section.

A few MoveGen functions are listed here.

X 	MoveGen1(X) 	MoveGen2(X) 	MoveGen3(X)

-- 	----------- 	----------- 	-----------

S 	[A,C] 		[A,C] 		[A,C]

A 	[B,C,D,S] 	[B,C,D,S] 	[B,C,S]

B 	[A,D,E] 	[A,D,E] 	[A,D,E]

C 	[A,D,S] 	[A,D,S] 	[A,D,S]

D 	[A,B,C,G] 	[A,B,C,E,G] 	[B,C,E,G]

E 	[B,G] 		[B,D,G] 	[B,D,G]

G 	[D,E] 		[D,E] 		[D,E]

Select the MoveGen that matches the given state space.

- **0.** MoveGen1
- **1.** MoveGen2  (**CORRECT**; **YOUR SELECTION**)
- **2.** MoveGen3
- **3.** None of the above

## Question 2 (short_answer)

When DFS searches the state space, what is the 4th node inspected?

Enter a node label.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X

**Expected answer / accepted response:**

- E

**Your submitted answer:** E

## Question 3 (short_answer)

When DFS searches the state space, after the 4th node is inspected, what are the

contents of OPEN list? List the nodes present in the OPEN list in head to tail order. For

simplicity, ignore the parent node in each pair and list only the node.

Enter the node labels as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X,Y,Z

**Expected answer / accepted response:**

- G,D,C

**Your submitted answer:** G,D,C

## Question 4 (short_answer)

When DFS searches the state space, after the 4th node is inspected, what are the contents of CLOSED list? List the nodes present in the CLOSED list in head to tail order. For simplicity, ignore the parent node in each pair and list only the node.

Enter the node labels as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X,Y,Z

**Expected answer / accepted response:**

- E,B,A,S

**Your submitted answer:** E,B.A,S

## Question 5 (short_answer)

What is the path found by DFS?

Enter the path as a comma separated list of node labels. Enter NIL if there is no path.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: S,X,Y,G

**Expected answer / accepted response:**

- S,A,B,E,G

**Your submitted answer:** S,A,B,E,G

## Question 6 (short_answer)

At the point when DFS finds the goal node, i.e., GoalTest returns true, what are the contents of OPEN list? List the nodes in head to tail order. For simplicity, ignore the parent in each pair and list only the node.

Enter the node labels as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X,Y,Z

**Expected answer / accepted response:**

- G,D,C

**Your submitted answer:** D,C

## Question 7 (mcq)

Four search trees (at the time when GoalTest returned true) are shown below. The

CLOSED nodes are blue filled and the OPEN nodes are white filled.

![image](images/c6855243bd4c04ed.png)

Identify the DFS search tree.

- **0.** Tree 1
- **1.** Tree 2
- **2.** Tree 3  (**CORRECT**; **YOUR SELECTION**)
- **3.** Tree 4

---

# Practice Assignment 13 - (BFS Example)

Recorded score: **100** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

Use the DFS/BFS/DFID-N/DFID-C algorithms listed in Week 2 notes. More importantly, pay attention to the order in which nodes are opened and closed by the algorithms. The answers depend on the order in which nodes are processed and how lists are created and read by the algorithms.

A state space is shown below, where the start state is S and the goal state is G, the two way edges (reversible moves) are shown as undirected edges and one way edges (irreversible moves) are shown as directed edges. The MoveGen function returns neighbours in alphabetical order.

![image](images/9334b6cc31410123.png)

Run the BFS algorithm given in Week 2 notes, it adds to OPEN only new neighbours, i.e., neighbours that are not present in OPEN or CLOSED lists. Run the algorithm to completion then answer the questions in this section.

A few MoveGen functions are listed here.

X 	MoveGen1(X) 	MoveGen2(X) 	MoveGen3(X)

-- 	----------- 	----------- 	-----------

S 	[A,C] 		[A,C] 		[A,C]

A 	[B,C,D,S] 	[B,C,D,S] 	[B,C,S]

B 	[A,D,E] 	[A,D,E] 	[A,D,E]

C 	[A,D,S] 	[A,D,S] 	[A,D,S]

D 	[A,B,C,G] 	[A,B,C,E,G] 	[B,C,E,G]

E 	[B,G] 		[B,D,G] 	[B,D,G]

G 	[D,E] 		[D,E] 		[D,E]

Select the MoveGen that matches the given state space.

- **0.** MoveGen1
- **1.** MoveGen2  (**CORRECT**; **YOUR SELECTION**)
- **2.** MoveGen3
- **3.** None of the above

## Question 2 (short_answer)

When BFS searches the state space, what is the 4th node inspected?

Enter a node label.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X

**Expected answer / accepted response:**

- B

**Your submitted answer:** B

## Question 3 (short_answer)

When BFS searches the state space, after the 4th node is inspected, what are the

contents of OPEN list? List the nodes present in the OPEN list in head to tail order. For

simplicity, ignore the parent node in each pair and list only the node.

Enter the node labels as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X,Y,Z

**Expected answer / accepted response:**

- D,E

**Your submitted answer:** D,E

## Question 4 (short_answer)

When BFS searches the state space, after the 4th node is inspected, what are the contents of CLOSED list? List the nodes present in the CLOSED list in head to tail order. For simplicity, ignore the parent node in each pair and list only the node.

Enter the node labels as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X,Y,Z

**Expected answer / accepted response:**

- B,C,A,S

**Your submitted answer:** B,C,A,S

## Question 5 (short_answer)

What is the path found by BFS?

Enter the path as a comma separated list of node labels. Enter NIL if there is no path.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: S,X,Y,G

**Expected answer / accepted response:**

- S,A,D,G

**Your submitted answer:** S,A,D,G

## Question 6 (short_answer)

At the point when BFS finds the goal node, i.e., GoalTest returns true, what are the contents of OPEN list? List the nodes in head to tail order. For simplicity, ignore the parent in each pair and list only the node.

Enter the node labels as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: X,Y,Z

**Expected answer / accepted response:**

- G

**Your submitted answer:** G

## Question 7 (mcq)

Four search trees (at the time when GoalTest returned true) are shown below. The

CLOSED nodes are blue filled and the OPEN nodes are white filled.

![image](images/c6855243bd4c04ed.png)

Identify the BFS search tree.

- **0.** Tree 1
- **1.** Tree 2  (**CORRECT**; **YOUR SELECTION**)
- **2.** Tree 3
- **3.** Tree 4

---

# Week 3 Practice Assignment 3

Recorded score: **75** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

The diagram below shows a neural network. The network contains two hidden layers and one output layer. The input to the network is a column vector $`\mathbf{x} \in \mathbb{R}^6`$. The first hidden layer contains 12 neurons, the second hidden layer contains 10 neurons and the output layer contains 4 neurons. Each neuron in the $`l^{th}`$ layer is connected to all the neurons in the $`(l+1)^{th}`$ layer. Each neuron has a bias connected to it (not explicitly shown in the figure).

![image](images/7a688e21d3a4ac17.png)

In the diagram, $`\mathbf{W_i}`$ is a matrix and $`\mathbf{x,a_l,h_l, \text{and} \ O}`$ are all column vectors. The notation $`\mathbf{W_i[j,:]}`$ denotes the $`j^{th}`$ row of the matrix $`\mathbf{W_i}`$, $`\mathbf{W_i[:,j]}`$ denotes the $`j^{th}`$ column of the matrix $`\mathbf{W_i}`$ and $`\mathbf{W_{k_{ij}}}`$ denotes an element at $`i^{th}`$ row and $`j^{th}`$ column of the matrix $`\mathbf{W_k}`$.

Choose the correct dimensions of $`\mathbf{W_1}`$ and $`\mathbf{a_1}`$

- **0.** $`\mathbf{a_1}`$ $`\in`$ $`\mathbb{R}^{12 \times 1}`$  (**CORRECT**; **YOUR SELECTION**)
- **1.** $`\mathbf{a_1}`$ $`\in`$ $`\mathbb{R}^{1 \times 12}`$
- **2.** $`\mathbf{a_1}`$ $`\in`$ $`\mathbb{R}^{1 \times 1}`$
- **3.** $`\mathbf{W_1}`$ $`\in`$ $`\mathbb{R}^{12 \times 6}`$  (**CORRECT**; **YOUR SELECTION**)
- **4.** $`\mathbf{W_1}`$ $`\in`$ $`\mathbb{R}^{ 6 \times 12}`$
- **5.** $`\mathbf{W_1}`$ $`\in`$ $`\mathbb{R}^{ 1 \times 12}`$

## Question 2 (mcq)

The output from $`\mathbf{a1_{10}}`$ (that is., 10th neuron in the first hidden layer) is given by (Assume that bias is zero),

- **0.** $`\mathbf{W_1[:,10] \cdot x}`$
- **1.** $`\mathbf{W_1 \cdot x}`$
- **2.** $`\mathbf{W_1[10,:] \cdot x}`$  (**CORRECT**)
- **3.** $`\mathbf{W_1[10,:]^T \cdot x}`$  (**YOUR SELECTION**)

## Question 3 (mcq)

The number of paths through which the output from the $`6^{th}`$ neuron of the first hidden layer influences the final loss of the network is,

- **0.** 2
- **1.** 14
- **2.** 4
- **3.** 40  (**CORRECT**; **YOUR SELECTION**)
- **4.** 10
- **5.** Not possible to say without defining the loss function

## Question 4 (mcq)

Which of the following loss functions can be used for the classification problem?

- **0.** Means Squared error
- **1.** Cross entropy
- **2.** Both Mean Squared Error and Cross Entropy loss can be used  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (short_answer)

How many learnable parameters (including bias) are there in the network?

**Expected answer / accepted response:**

- 258

**Your submitted answer:** 258

## Question 6 (mcq)

Consider the statement ``If the softmax function is used  at the output layer, then each element in $`\mathbf{O}`$ is bounded in the interval zero to one''. The statement is

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 7 (mcq)

Suppose that all the parameters of the network are randomly initialized. Suppose further that a linear neuron is used at the output layer. Consider the statement that if all the elements of the input $`\mathbf{x}`$  are zero, then the final output will also be zero. The statement is

- **0.** Always True
- **1.** True only if all the parameters are zero  (**CORRECT**)
- **2.** Always False  (**YOUR SELECTION**)

## Question 8 (mcq)

After understanding the backpropagation algorithm, a student argues that while doing forward propagation it is mandatory to store the outputs of $`\mathbf{a_1,h_1,a_2,h_2,a_3, \cdots }`$ for the given input $`\mathbf{x}`$. The student's argument is

- **0.** Right as those outputs are used during backpropagation
- **1.** Wrong. It is helpful but not mandatory  (**CORRECT**; **YOUR SELECTION**)

---

# Week 3 - Graded Assignment 3

Recorded score: **100** | Submitted: **Yes**

## Question 1 (short_answer)

**Shared question context**

The diagram below shows a neural network used for a classification problem. The network contains two hidden layers and one output layer. The input to the network is a column vector $`\mathbf{x} \in \mathbb{R}^3`$. The first hidden layer contains 3 neurons, the second hidden layer contains 3 neurons

and the output layer contains 3 neurons. Each neuron in the $`l^{th}`$ layer is connected to all the neurons in the $`(l+1)^{th}`$ layer. Each neuron has a bias connected to it (not explicitly shown in the figure).

![image](images/270860992eb93aa0.png)

The weights and biases are initialized as given below,

```math
\mathbf{W_1}= \begin{bmatrix}
0.5488135 & 0.71518937& 0.60276338 \\
 0.54488318 & 0.4236548 & 0.64589411 \\
 0.43758721 & 0.891773 &  0.96366276 \end{bmatrix}
```

```math
\mathbf{W_2}= \begin{bmatrix}
0.56804456 & 0.92559664 & 0.07103606 \\0.0871293 &  0.0202184  & 0.83261985 \\
 0.77815675 & 0.87001215 & 0.97861834 \end{bmatrix}
```

```math
\mathbf{W_3}= \begin{bmatrix}
0.11827443 & 0.63992102 & 0.14335329 \\
 0.94466892 & 0.52184832 & 0.41466194\\
 0.26455561 & 0.77423369 & 0.45615033 \end{bmatrix}
```

```math
\mathbf{b_1}= \begin{bmatrix}
0.38344152 \\
 0.79172504 \\
 0.52889492 \\ \end{bmatrix}
```

```math
\mathbf{b_2}= \begin{bmatrix}
0.79915856 \\
0.46147936 \\
0.78052918 \\ \end{bmatrix}
```

```math
\mathbf{b_3}= \begin{bmatrix}
0.56843395\\
 0.0187898 \\
 0.6176355 \\ \end{bmatrix}
```

The weights that connects outputs from neurons in the previous $`(i-1)`$  layer to a neuron in the present $`i^{th}`$ layer correspond to a row in the weight matrix.The input to the network

```math
\mathbf{x} = \begin{bmatrix}1 \\ 0 \\1
\end{bmatrix}
```

and the corresponding label 
```math
y=\begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}
```
.

All the neurons in the hidden layers use Sigmoid activation function and the neurons in the output layer uses Softmax function. Assume that the network uses the cross entropy loss (use natural log).

You are advised to use the ** Numpy ** package to compute matrix vector multiplications. You can download the initial weights HERE.You can load the weights using

* files = np.load('parameters.npz') *

and use, say,   * file.get('W1') * to get $`\mathbf{W_1}`$ weight matrix.

** Important:** Do Not truncate or round off any elements of the parameters. Use them as is

How many (learnable) parameters are there in the network?

**Expected answer / accepted response:**

- 35.9,36.1

**Your submitted answer:** 36

## Question 2 (mcq)

What is the sum of the elments of output $`\mathbf{a_1}`$? (Choose the nearest option to your answer)

- **0.** 3.7
- **1.** 5.44  (**CORRECT**; **YOUR SELECTION**)
- **2.** 4.16
- **3.** 17.59

## Question 3 (mcq)

What is the sum of the elements of output $`\mathbf{h_1}`$? (Choose the  nearest option to your answer)

- **0.** 2.57  (**CORRECT**; **YOUR SELECTION**)
- **1.** 3.46
- **2.** 0.67
- **3.** 0.42

## Question 4 (short_answer)

The sum of the elements of $`\mathbf{[a_2,h_2,a_3]}`$, respectively, are $`[6.4,2.63,4.87]`$. What is the loss value?

**Expected answer / accepted response:**

- 0.83,0.87
- 1.1,1.3

**Your submitted answer:** 0.856

## Question 5 (mcq)

Choose the vector that corresponds to $`\nabla_{a_3}\mathscr{L}(\theta)`$.

- **0.**
  
  ```math
  \begin{bmatrix} 0 \\
  0 \\
  -2.35
  \end{bmatrix}
  ```
- **1.**
  
  ```math
  \begin{bmatrix} 0 \\
  0 \\
  2.35
  \end{bmatrix}
  ```
- **2.**
  
  ```math
  \begin{bmatrix} 0.23 \\
  0.33 \\
  -2.35
  \end{bmatrix}
  ```
- **3.**
  
  ```math
  \begin{bmatrix} 0.23 \\
  0.33 \\
  0.42
  \end{bmatrix}
  ```
- **4.**
  
  ```math
  \begin{bmatrix} 0.23 \\
  0.33 \\
  -0.57
  \end{bmatrix}
  ```
  
  (**CORRECT**; **YOUR SELECTION**)
- **5.**
  
  ```math
  \begin{bmatrix} -0.23 \\
  -0.33 \\
  0.57
  \end{bmatrix}
  ```

## Question 6 (mcq)

We know that after computing gradients, we update the values of $`\mathbf{b_2}`$ by subtracting its gradient, as shown below,

$`\mathbf{b_2}-\eta \nabla_{b_2}\mathscr{L}(\theta)`$.

Which of the following  is the gradient vector of $`\mathbf{b_2}`$?

- **0.**
  
  ```math
  \begin{bmatrix} 0.018 \\
  -0.019 \\
  -0.003
  \end{bmatrix}
  ```
  
  (**CORRECT**; **YOUR SELECTION**)
- **1.**
  
  ```math
  \begin{bmatrix} 0.0 \\
  0.0 \\
  0.0
  \end{bmatrix}
  ```
- **2.**
  
  ```math
  \begin{bmatrix} 0.003 \\
  0.01 \\
  -0.18
  \end{bmatrix}
  ```
- **3.**
  
  ```math
  \begin{bmatrix} 0.23 \\
  0.33 \\
  0.42
  \end{bmatrix}
  ```

## Question 7 (short_answer)

Update all the parameters with the calculated gradients. Forward propagate the input through the network. What is the new loss value ? (Take $`\eta=1`$)

**Expected answer / accepted response:**

- 0.07,0.08
- 0.1,0.2

**Your submitted answer:** 0.0725

---

# Practice Assignment 1 (Algorithms)

Recorded score: **83** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

Several algorithms were run on the same state space with the same start and goal nodes. For each of the questions 1 to 4, identify the screenshots that could be depicting the search algorithm indicated in the question.

![image](images/14fd9c8f63f1e593.png)

Depth First Search.

- **0.** Screenshot 1
- **1.** Screenshot 2  (**CORRECT**; **YOUR SELECTION**)
- **2.** Screenshot 3  (**CORRECT**)
- **3.** Screenshot 4

## Question 2 (mcq)

Breadth First Search.

- **0.** Screenshot 1  (**CORRECT**; **YOUR SELECTION**)
- **1.** Screenshot 2
- **2.** Screenshot 3
- **3.** Screenshot 4

## Question 3 (mcq)

Best First Search.

- **0.** Screenshot 1
- **1.** Screenshot 2
- **2.** Screenshot 3  (**CORRECT**; **YOUR SELECTION**)
- **3.** Screenshot 4

## Question 4 (mcq)

Hill Climbing.

- **0.** Screenshot 1
- **1.** Screenshot 2
- **2.** Screenshot 3
- **3.** Screenshot 4  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (mcq)

Which of the following are heuristic based search algorithms?

- **0.** Breadth First Search
- **1.** Depth First Search
- **2.** Depth First Iterative Deepening
- **3.** Best First Search  (**CORRECT**; **YOUR SELECTION**)
- **4.** Hill Climbing  (**CORRECT**; **YOUR SELECTION**)
- **5.** Tabu Search  (**CORRECT**)

---

# Practice Assignment 3 (Heuristic Function Example 1)

Recorded score: **56** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

The goal state and some intermediate states in the 8-puzzle state space are shown below.

Compute the various heuristic values (see Q1) for these states.

![image](images/bba1ba92639491a8.png)

Of the listed heuristic functions, select the one that has better discrimination power.

- **0.** h1 = number of misplaced tiles.
- **1.** h2 = sum of the Manhattan distances of the misplaced tiles.  (**CORRECT**; **YOUR SELECTION**)
- **2.** h3 = number of correctly placed tiles.
- **3.** h4 = h3 - h1.

## Question 2 (mcq)

Which of the heuristic functions define a maximization problem?

- **0.** h1
- **1.** h2
- **2.** h3  (**CORRECT**; **YOUR SELECTION**)
- **3.** h4  (**CORRECT**; **YOUR SELECTION**)

## Question 3 (short_answer)

Compute the h1 values for the states listed above.

Enter the heuristic values (for G, A, B, C, D, E) as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: 1,2,3

**Expected answer / accepted response:**

- 0,6,6,6,7,6

**Your submitted answer:** 6,6,6,7,6

## Question 4 (short_answer)

Compute the h2 values for the states listed above.

Enter the heuristic values (for G, A, B, C, D, E) as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: 1,2,3

**Expected answer / accepted response:**

- 0,16,15,15,18,15

**Your submitted answer:** 16,15,15,18,15

## Question 5 (short_answer)

Compute the h4 values for the states listed above.

Enter the heuristic values (for G, A, B, C, D, E) as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: 1,2,3

**Expected answer / accepted response:**

- 8,-4,-4,-4,-6,-4

**Your submitted answer:** -4,-4-,-4,-6,-4

## Question 6 (mcq)

According to h2, which of the following is true?

- **0.** B is better than A  (**CORRECT**; **YOUR SELECTION**)
- **1.** B is better than C
- **2.** B is better then G
- **3.** A is better than D  (**CORRECT**)

## Question 7 (short_answer)

Compute the neighbours of state A, use h2 to select the best neighbour(s)? Enter the heuristic value of the best neighbour.

Enter a number.

NO SPACES, TABS, DOTS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer Format: 127

**Expected answer / accepted response:**

- 15

**Your submitted answer:** 15

## Question 8 (mcq)

Is the best neighbour of A better than A?

- **0.** Yes  (**CORRECT**; **YOUR SELECTION**)
- **1.** No

---

# Week 5 - Graded Assignment 5

Recorded score: **90** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

Common data for Q1 and Q2

The figures below show contours of a loss surface generated by the following model under two different settings,

$`\hat{y} = w_1x_1+w_2x_2`$

$`\mathscr{L}(w_1,w_2)=\frac{1}{2m} \sum \limits_{i=1}^m (\hat{y}-y)^2`$

where, $`m`$ is a number of training samples, $`x_1`$ and $`x_2`$ are  sparse feature  and $`y`$ is the corresponding ground truth.

Assume that both features $`x_1`$ and $`x_2`$ are normalized to be in the same range.

![image](images/c909f3e6d0555b03.png)

Which of the following statement(s) is (are) true?

- **0.** In figure $`\textbf{a}`$, the feature $`x_1`$ is sparse and the feature $`x_2`$ is dense
- **1.** In figure $`\textbf{a}`$, the feature $`x_1`$ is dense and the feature $`x_2`$ is sparse  (**CORRECT**; **YOUR SELECTION**)
- **2.** In figure $`\textbf{b}`$, the feature $`x_1`$ is dense and the feature $`x_2`$ is sparse
- **3.** In figure $`\textbf{b}`$, the feature $`x_1`$ is sparse and the feature $`x_2`$ is dense  (**CORRECT**; **YOUR SELECTION**)

## Question 2 (mcq)

Suppose that we use the Gradient Descent algorithm with suitable learning rate (so that it won't move past the minimum). If the  weights are initialized to $`w_1=-6,w_2=0`$, then the algorithm follows the trajectory as shown in the figure below.

![image](images/dd122e8eea56e7de.png)

The claim is

- **0.** True
- **1.** False  (**CORRECT**; **YOUR SELECTION**)
- **2.** It is not possible to decide whether the claim is true or false without running the algorithm

## Question 3 (mcq)

The figure below shows a gradient profile. Suppose we use the AdaGrad algorithm to compute $`v_t`$. Then which of the following figures show the effective learning rate of the algorithm

![image](images/9ea9a8ee5a0226ec.png)

- **0.** ![image](images/ed5ba4c0881b26b9.png)
- **1.** ![image](images/dd87fdbca8d24ec1.png)  (**CORRECT**; **YOUR SELECTION**)
- **2.** ![image](images/036622948b4a290a.png)
- **3.** ![image](images/9f73e5236d780765.png)

## Question 4 (short_answer)

**Shared question context**

**Common Data Q4-Q6**

Consider a gradient profile $`\nabla w_t=[1,0.9,0.6,0.01,0.1,0.2,0.5,0.55,0.56]`$.

Assume $`v_{-1}=0`$,$`\epsilon=0`$, $`\beta = 0.9`$ and the initial learning rate, $`\eta_{-1}=0.1`$

Suppose that we use the AdaGrad algorithm. What is the value of $`η_6`$?

(enter the answer to 2 decimal points

**Expected answer / accepted response:**

- 0.05,0.07

**Your submitted answer:** 0.0636

## Question 5 (mcq)

Suppose that we compute $`η_{100}`$.Then the statement that the value of $`η_{100}`$ will

be greater than $`η_6`$ is

- **0.** True
- **1.** False  (**CORRECT**; **YOUR SELECTION**)
- **2.** Not possible to decide

## Question 6 (short_answer)

Suppose that we use RMSProp algorithm. What is the value of $`n_6`$?

**Expected answer / accepted response:**

- 0.23,0.27

**Your submitted answer:** 0.154

## Question 7 (mcq)

The diagram below shows a loss curve $`L(w)`$. Suppose we decided to use Adam and Momentum based Gradient descent (MGD) algorithms to minimize the loss function. Suppose further that weights of both the algorithms are initialized at, $`w_0=-2`$ with the initial learning rate set to 0.1.

![image](images/c134d046bf0a7bc6.png)

Suppose you run the algorithm for 10 iterations with the default values of $`\beta`$, that is, $`\beta_1=0.9, \ \beta_2=0.999, \beta1_{-1}=\beta2_{-1}=0`$.

Which of the following statement(s) is (are) true?

(Of course, write a small piece of code)

- **0.** MGD moves past the minimum because of added momentum  (**CORRECT**; **YOUR SELECTION**)
- **1.** Adam moves past the minimum because of added momentum
- **2.** Adam doesn't move past the minimum because of adaptive learning rate  (**CORRECT**; **YOUR SELECTION**)
- **3.** MGD is closer to the minimum than Adam, after 10 iterations  (**CORRECT**; **YOUR SELECTION**)
- **4.** Adam is closer to the minimum than MGD, after 10 iterations

---

# Week 5 - Practice Assignment

Recorded score: **0** | Submitted: **No**

## Question 1 (short_answer)

**Shared question context**

Consider AdaGrad applied to a single scalar weight $`w`$ with $`v_0=0,\ n=1,\ \epsilon=0`$. The gradients observed at successive iterations are $`\nabla w_1=3,\ \nabla w_2=4,\ \nabla w_3=12`$.

Compute the effective learning rate $`\eta/\sqrt{v_3}`$ at iteration 3. Enter the answer correct to two decimal places.

**Expected answer / accepted response:**

- 0.05 , 0.09

**Your submitted answer:** [not present in saved_answers]

## Question 2 (mcq)

Suppose all gradients from iteration 4 onwards are exactly zero. Which one of the following correctly describes AdaGrad's behaviour from iteration 4 onwards?

- **0.** The accumulated squared gradient $`v_t`$ continues to increase, causing the effective learning rate to decrease toward 0.
- **1.** The accumulated squared gradient remains constant at $`v_3=169`$; thus $`w`$ remains at $`w_3`$.  (**CORRECT**)
- **2.** $`v_t`$ decays over time, allowing the effective learning rate to increase.

**Your submitted answer:** [not present in saved_answers]

## Question 3 (mcq)

RMSProp replaces AdaGrad’s cumulative sum with an exponentially decaying average

![image](images/029b7923f2eb336e.png)

How does this change of $`v_t`$  affect the learning rate compared to AdaGrad?

- **0.** It makes $`v_t`$ grow faster, so the learning rate decays more quickly than AdaGrad.
- **1.** The effective learning rate need not decay to zero and can recover in low-gradient regions — avoiding AdaGrad’s premature stalling.  (**CORRECT**)
- **2.** It freezes $`v_t`$ at its initial value, so the learning rate stays constant
- **3.** It removes the dependence on the gradient entirely.

**Your submitted answer:** [not present in saved_answers]

## Question 4 (mcq)

Consider the RMSprop optimization algorithm with the following update equations:

```math
v_t=\beta v_{t-1}+(1-\beta)(\nabla w_t)^2
```

```math
v_t=\beta v_{t-1}+(1-\beta)(\nabla w_t)^2,
\qquad
w_{t+1}=w_t-\frac{\eta}{\sqrt{v_t   \epsilon } }\nabla w_t.
```

where $`0<\beta<1`$. The value of $`v_{-1}=0`$, $`\eta=1`$, and $`\epsilon`$ is a small positive constant.

Suppose the algorithm run for several iterations using three different values of the decay parameter:

```math
\beta\in\{0.2,0.6,0.95\}
```

Which of the following statements are correct?

- **0.** The effective learning rate decays more slowly for $`\beta=0.95`$ than for $`\beta=0.2`$.  (**CORRECT**)
- **1.** The effective learning rate decays more slowly for $`\beta=0.2`$ than for $`\beta=0.95`$.
- **2.** The effective learning rate decays more slowly for $`\beta=0.95`$ than for $`\beta=0.6`$.  (**CORRECT**)
- **3.** The effective learning rate decays more slowly for $`\beta=0.6`$ than for $`\beta=0.95`$.

**Your submitted answer:** [not present in saved_answers]

## Question 5 (mcq)

Why is bias correction needed in the Adam optimizer?

- **0.** To prevent the learning rate from becoming too large in the early iterations.
- **1.** To correct the underestimated moving averages of the first and second moments at the beginning of training.  (**CORRECT**)
- **2.** To ensure the learning rate remains constant throughout training.
- **3.** To guarantee the effective learning rate is monotonically decreasing.

**Your submitted answer:** [not present in saved_answers]

## Question 6 (mcq)

Which statements about **AdaMax** and **NAdam** are **TRUE**? Select all that apply.

- **0.** AdaMax replaces Adam’s $`L^2`$ second moment with an $`L^\infty`$ (max-norm) quantity $`v_t=\max(\beta_2v_{t-1},|\nabla w_t|)`$.  (**CORRECT**)
- **1.** In AdaMax, bias correction is applied to $`m_t`$ but not to $`v_t`$.  (**CORRECT**)
- **2.** NAdam incorporates a Nesterov-style look-ahead into Adam’s first-moment term.  (**CORRECT**)
- **3.** Under a sequence of zero gradients, AdaMax’s max-norm denominator increases the effective learning rate faster than exponential averaging does.

**Your submitted answer:** [not present in saved_answers]

## Question 7 (short_answer)

A cosine-annealing (warm-restart) schedule $`\eta_t=\eta_{\min}+\frac{\eta_{\max}-\eta_{\min}}{2}\left(1+\cos\left(\frac{\pi\,t\%(T+1)}{T}\right)\right)`$ uses $`\eta_{\min}=0,\ \eta_{\max}=1,\ T=10`$. Compute $`\eta_5`$. Enter the answer correct to one decimal place.

**Expected answer / accepted response:**

- 0.5

**Your submitted answer:** [not present in saved_answers]

## Question 8 (mcq)

Cosine annealing with warm restart uses

```math
\eta_t=\eta_{\min}+\frac{\eta_{\max}-\eta_{\min}}{2}\left(1+\cos\left(\frac{\pi\,(t\bmod(T+1))}{T}\right)\right)
```

A student proposes replacing cosine annealing with an exponential decay $`\eta_t=\eta_0e^{-kt}`$ (with hyperparameters $`\eta_0,k>0`$). What is the *primary advantage* of cosine annealing over such a monotone decay in the presence of saddle points in the loss surface?

- **0.** Cosine annealing is smoother and therefore always yields a lower final training loss.
- **1.** Cosine annealing eventually reaches a smaller $`\eta_{\min}`$ than exponential decay.
- **2.** Cosine annealing periodically  restart the learning rate at $`\eta_{\max}`$, allowing the optimizer to escape saddle points.  (**CORRECT**)
- **3.** Cosine annealing has fewer hyperparameters than exponential decay

**Your submitted answer:** [not present in saved_answers]

---

# Week 6 Practice Assignment 6

Recorded score: **0** | Submitted: **No**

## Question 1 (mcq)

The figure below shows a set of points from a training set.

![image](images/022f7a3dd0c32f28.png)

The statement that using a simple model $`\hat{f}(x)=w_0+w_1x`$ is sufficient to make the testing error zero is.

- **0.** True, if the true function that generated the data points is f(x)=0.5  (**CORRECT**)
- **1.** False, if the true function that generated the data points is $`f(x)= \sin(kx)`$, where $`k`$ is a constant.  (**CORRECT**)

**Your submitted answer:** [not present in saved_answers]

## Question 2 (mcq)

Consider two models $`\hat{f_1}(x) = w_0+w_1x`$ and $`\hat{f_2}(x) = w_0+w_1 x^2 + w_5 x^5`$. Which of these model has higher complexity?

- **0.** $`\hat{f_1}(x)`$
- **1.** $`\hat{f_2}(x)`$  (**CORRECT**)
- **2.** It is not possible to decide without knowing the true distribution of data points in the dataset.

**Your submitted answer:** [not present in saved_answers]

## Question 3 (mcq)

Consider the surface of a function $`\mathscr{L}(w,b) =-e^{-(w^2+b^2)}+1`$ as shown below.

![image](images/98cc58831508aa1a.png)

Suppose that $`w^*`$ and $`b^*`$ are the values for which the function attains its minimum. Then choose the correct statements

- **0.** $`\mathscr{L}(w^*,b^*) \neq 0`$
- **1.** $`\mathscr{L}(w^*,b^*) =0`$  (**CORRECT**)
- **2.** $`\nabla \mathscr{L}(w^*,b^*) =0`$  (**CORRECT**)
- **3.** $`\nabla \mathscr{L}(w^*,b^*) \neq 0`$

**Your submitted answer:** [not present in saved_answers]

## Question 4 (mcq)

The statement that $`L_2`$ regularization penalizes all the parameters in the network equally, is

- **0.** True, if all the eigen values of the Hessian Matrix are equal  (**CORRECT**)
- **1.** False, if all the eigen values of the Hessian Matrix are equal

**Your submitted answer:** [not present in saved_answers]

## Question 5 (mcq)

Consider the problem of recognizing an alphabet (in upper case or lower case) of English language in an image. There are 26 alphabets in the language. Therefore, a team decided to use CNN network to solve this problem. Suppose that  data augmentation technique is being used for regularization. Then which of the following transformation(s) on all the training images is (are) appropriate to the problem

- **0.** Cropping  (**CORRECT**)
- **1.** Rotating the images by $`\pm 10^{\circ}`$  (**CORRECT**)
- **2.** Rotating the images by $`180^{\circ}`$
- **3.** Translating image by 1 pixel in all direction  (**CORRECT**)

**Your submitted answer:** [not present in saved_answers]

## Question 6 (mcq)

Suppose that we apply Dropout regularization to a feed forward neural network. Suppose further that mini-batch gradient descent algorithm is used for updating the parameters of the network. Choose the correct statement(s) from the following statements

- **0.** The dropout probability $`p`$ can be different for each hidden layer  (**CORRECT**)
- **1.** Batch gradient descent cannot be used to update the parameters of the network
- **2.** The weights of the neurons which were dropped during the forward propagation at $`t^{th}`$ iteration will not get updated during $`t+1^{th}`$ iteration
- **3.** Dropout with $`p=0.5`$ acts as a ensemble regularizer  (**CORRECT**)

**Your submitted answer:** [not present in saved_answers]

---

# Week 4 - Graded Assignment 4

Recorded score: **95** | Submitted: **Yes**

## Question 1 (mcq)

The idea of using population based methods to solve optimization problems

- **0.** is only to exploit parallel search like in Iterative Hill Climbing
- **1.** is to hope that one of the parallel Simulated Annealing searches will find the solution
- **2.** is to go beyond parallelism and exploit interaction between members of the population  (**CORRECT**; **YOUR SELECTION**)
- **3.** is to exploit the diversity in a population of candidates and try mixing up the candidate
  
  solutions  (**CORRECT**; **YOUR SELECTION**)

## Question 2 (mcq)

Which of the following are true? Mark all correct answers

- **0.** Genetic Algorithms work with a population of problem solving agents
- **1.** Genetic Algorithms work with a population of candidate solutions  (**CORRECT**; **YOUR SELECTION**)
- **2.** Ant Colony Optimization works with a population of problem solving agents  (**CORRECT**; **YOUR SELECTION**)
- **3.** Ant Colony Optimization works with a population of candidate solutions

## Question 3 (mcq)

Genetic Algorithms work best when

- **0.** there is a small population of diverse candidates
- **1.** there is a small population of similar candidates
- **2.** there is a large population of diverse candidates  (**CORRECT**; **YOUR SELECTION**)
- **3.** there is a large population of similar candidates

## Question 4 (mcq)

Darwin’s theory of natural selection can be seen as

- **0.** a process of selecting the best leaders based on their education
- **1.** a process of selecting the best leaders based on their ability to tell lies
- **2.** a process to design life forms that evolve and improve over generations  (**CORRECT**; **YOUR SELECTION**)
- **3.** a process where members of a population compete for survival  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (mcq)

Which one of the following completes the quote from Paul Valery in the context of Genetic

Algorithms? “It takes two to invent anything. The one makes up combinations,

_________________”

- **0.** the other creates the permutations
- **1.** the other chooses  (**CORRECT**; **YOUR SELECTION**)
- **2.** the other sorts the components
- **3.** the other randomizes them

## Question 6 (mcq)

What is the role an individual ant plays in the Ant Colony Algorithm?

- **0.** It conveys the messages from the queen to the soldiers
- **1.** It constructs a candidate solution using divide and conquer approach
- **2.** It constructs a candidate solution using a greedy local stochastic search approach  (**CORRECT**; **YOUR SELECTION**)
- **3.** It guards the entrance of the ant colony

## Question 7 (short_answer)

Consider chromosomes made of 5-bit binary strings and a fitness function

f(a,b,c,d,e) that is a square of (a+2b+3c+2d+e), where “abcde” is a 5-bit

chromosome. An initial population is shown in the table. Fill the table.

![image](images/295fc5fb11848805.png)

Assuming that the actual candidates selected are proportional to the expected number, what are the values of A, B, C, and D? They represent how many copies of the candidate are selected.

Enter the values of A,B,C,D as a comma separated list.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: 6,1,8

**Expected answer / accepted response:**

- 0,2,1,1

**Your submitted answer:** 0,2,1,1

## Question 8 (mcq)

In the previous question, the instances selected for crossover are _________ .

- **0.** 10001,01100,10010,10011
- **1.** 10001,10001,10010,10011
- **2.** 01100,01100,10010,10011  (**CORRECT**; **YOUR SELECTION**)
- **3.** 10001,01100,10011,10011

## Question 9 (mcq)

**Shared question context**

A tour is shown in the figure below, the edges are bidirectional. Use A,B,C,...,M,N,O  as reference sequence (index sequence) to prepare tour representations.

![image](images/1e20a55c5166936d.png)

Select the valid path representations of the tour.

- **0.** A,M,L,E,D,I,J,O,N,H,G,B,C,K,F
- **1.** D,I,J,O,N,H,G,B,C,K,F,L,A,M,E  (**CORRECT**; **YOUR SELECTION**)
- **2.** A,L,F,K,C,B,G,H,N,O,J,I,D,E,M  (**CORRECT**; **YOUR SELECTION**)
- **3.** A,F,K,C,B,G,H,N,O,J,I,D,E,L,M

## Question 10 (mcq)

Select the valid adjacency representations of the tour.

- **0.** M,C,K,I,D,A,B,G,J,O,F,E,L,H,N
- **1.** M,C,K,I,D,L,B,G,J,O,F,A,E,H,N  (**CORRECT**; **YOUR SELECTION**)
- **2.** F,G,B,E,L,K,H,N,D,I,C,M,A,O,J
- **3.** L,G,B,E,M,K,H,N,D,I,C,F,A,O,J  (**CORRECT**; **YOUR SELECTION**)

## Question 11 (mcq)

Compute the ordinal representations of all the valid path representations of the tour listed in Q9. Select the correct options.

- **0.** 1,11,5,9,2,1,3,3,6,6,4,3,1,1,1  (**CORRECT**; **YOUR SELECTION**)
- **1.** 8,2,5,11,8,7,6,2,4,1,1,3,3,1,1
- **2.** 4,8,8,12,11,7,6,2,2,4,3,1,3,2,1
- **3.** 4,8,8,12,11,7,6,2,2,4,3,3,1,2,1  (**CORRECT**; **YOUR SELECTION**)

## Question 12 (short_answer)

Path representations of two tours are given below. Generate offspring using Partially Mapped Crossover (PMX), use the locations from 6 to 10 as the mapping segment. Enter one of the child tours in the text box.

P1: D,I,J,O,N,H,G,B,C,K,F,L,A,M,E

P2: H,B,F,N,K,J,I,C,G,A,D,M,O,E,L

Enter one of the child tours in the text box.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- J,I,F,N,A,H,G,B,C,K,D,M,O,E,L
- D,B,H,O,N,J,I,C,G,A,F,L,K,M,E

**Your submitted answer:** J,I,F,N,A,H,G,B,C,K,D,M,O,E,L

## Question 13 (short_answer)

Path representations of two tours are given below. Generate offspring using Order Crossover, use locations from 6 to 10 as the mapping segment. Enter one of the child tours in the text box. In the child tour, place the mapping segment at the left end.

For example:

M,M,M,M,M,-,-,-,-,-,-,-,-,-,-

P1: D,I,J,O,N,H,G,B,C,K,F,L,A,M,E

P2: H,B,F,N,K,J,I,C,G,A,D,M,O,E,L

Enter one of the child tours in the text box.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- H,G,B,C,K,F,N,J,I,A,D,M,O,E,L
- J,I,C,G,A,D,O,N,H,B,K,F,L,M,E

**Your submitted answer:** H,G,B,C,K,D,M,O,E,L,F,N,J,I,A

## Question 14 (short_answer)

Path representations of two tours are given below. Generate offspring using Cycle Crossover. Enter one of the child tours in the text box.

P1: D,I,J,O,N,H,G,B,C,K,F,L,A,M,E

P2: H,B,F,N,K,J,I,C,G,A,D,M,O,E,L

Enter one of the child tours in the text box.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- D,B,J,O,N,H,I,C,G,K,F,M,A,E,L
- H,I,F,N,K,J,G,B,C,A,D,L,O,M,E

**Your submitted answer:** D,B,J,O,N,H,I,C,G,K,F,M,A,E,L

## Question 15 (short_answer)

Path representations of two tours are given below. Compute the ordinal representations of the parent tours and use single point crossover (between 7th and 8th position) to generate offspring. Enter one of the child tours in the text box, use ordinal representation.

P1: D,I,J,O,N,H,G,B,C,K,F,L,A,M,E

P2: H,B,F,N,K,J,I,C,G,A,D,M,O,E,L

Enter one of the child tours in the text box. Use ordinal representation.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: 17,47,7

**Expected answer / accepted response:**

- 4,8,8,12,11,7,6,2,4,1,1,3,3,1,1
- 8,2,5,11,8,7,6,2,2,4,3,3,1,2,1

**Your submitted answer:** 4,8,8,12,11,7,6,2,4,1,1,3,3,1,1

## Question 16 (short_answer)

**Shared question context**

The distance matrix and the edge list (sorted by distance) for a 6 city TSP is given below.

![image](images/fb2ae0b16fbc840d.png)

Compute a tour using Savings Heuristic, use B as the base city. The Savings algorithm is provided in the updated Week 3 notes.

Compute the savings for each pair of cities. Sort the savings list in the descending order of savings value. Enter the top 3 savings values in descending order.

Enter a comma separated list of integers.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: 17,47,7

**Expected answer / accepted response:**

- 116,89,86

**Your submitted answer:** 116, 89, 86

## Question 17 (mcq)

Select the first three city pairs that result in the merging of sub-tours.

- **0.** AC
- **1.** AD
- **2.** AE  (**CORRECT**; **YOUR SELECTION**)
- **3.** AF
- **4.** CD  (**CORRECT**; **YOUR SELECTION**)
- **5.** CE
- **6.** CF
- **7.** DE  (**CORRECT**; **YOUR SELECTION**)
- **8.** DF
- **9.** EF

## Question 18 (mcq)

Select the first three city pairs that do not result in the merging of sub-tours.

- **0.** AC
- **1.** AD  (**CORRECT**; **YOUR SELECTION**)
- **2.** AE
- **3.** AF
- **4.** CD
- **5.** CE
- **6.** CF
- **7.** DE
- **8.** DF  (**CORRECT**; **YOUR SELECTION**)
- **9.** EF  (**CORRECT**; **YOUR SELECTION**)

## Question 19 (short_answer)

Construct the savings tour using B as the base city. Enter the path representation of the savings tour, start from city B.

Enter a comma separated list of city labels.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: A,B,C

Answer:

**Expected answer / accepted response:**

- B,A,E,D,C,F
- B,F,C,D,E,A

**Your submitted answer:** B,A,E,D,C,F

## Question 20 (short_answer)

What is the cost of the savings tour?

Enter an integer.

NO SPACES, TABS, BRACKETS, PARENTHESIS OR EXTRANEOUS CHARACTERS.

Answer format: 17

**Expected answer / accepted response:**

- 189

**Your submitted answer:** 189

---

# Week 7 Practice Assignment 7

Recorded score: **78** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

Go to this site :Tensorflow Playground

Scroll down to the section “What Do All the Colours Mean “ to understand the colour

scheme used. For all the questions, we use the data points displayed in the figure below

![image](images/c8d76301af8e826e.png)

Keep the default settings. The neural network has 4 neurons in the first hidden layer, 2 neurons in the second hidden layer and one neuron in the output layer. Now, change the activation function to **Sigmoid.** Train the network by clicking the RUN button. Now it should run for some $`K`$ epochs. Stop the training if the training loss is less than $`0.01`$. Choose the correct statement(s) from the following statements

- **0.** The algorithm took more than 500 epochs to drive the loss value to less than 0.01  (**CORRECT**; **YOUR SELECTION**)
- **1.** Given a sufficient number of epochs (say, 4000), the algorithm converges with the loss value less than 0.008  (**CORRECT**; **YOUR SELECTION**)
- **2.** The network is unable to separate the data points with a non-linear boundary as $`\frac{1}{4}`$ of the input samples are in 3rd quadrant

## Question 2 (short_answer)

Change the activation function to **tanh**. Start training the algorithm by clicking the RUN button. Enter the epoch for which the training error is between 0.008 to 0.1.

**Expected answer / accepted response:**

- 50,200

**Your submitted answer:** 120

## Question 3 (mcq)

The statement that using **tanh** activation function in the network makes the network to converge faster than using **sigmoid** activation function is

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 4 (mcq)

Which of the following property of **tanh** activation helps the network to converge faster?

- **0.** It is a monotonically increasing function
- **1.** It is saturated when the magnitude of input is large
- **2.** It allows the output of neurons in each layer to be zero centred  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (mcq)

Which of the following activation functions produce zero-centered

or close to zero-centered outputs?

- **0.** Sigmoid
- **1.** Tanh  (**CORRECT**; **YOUR SELECTION**)
- **2.** ReLU
- **3.** SELU  (**CORRECT**; **YOUR SELECTION**)
- **4.** GELU  (**CORRECT**)

## Question 6 (mcq)

The statement that the activation functions need to be strictly monotonic is

- **0.** True  (**YOUR SELECTION**)
- **1.** False  (**CORRECT**)

---

# Practice Assignment 1B (A*)

Recorded score: **64** | Submitted: **Yes**

## Question 1 (short_answer)

**Shared question context**

A map on a grid (where each tile is 5x5) is shown below. The locations are at grid points and are connected by two way edges (roads), where each edge has a cost that is the same in both directions.

The start node is S and the goal node is G, the MoveGen function returns neighbours in alphabetical order. The RemoveSeen procedure removes neighbours already present in OPEN/CLOSED lists.

![image](images/8ddf2def09d63f5c.png)

Where needed, use Manhattan distance as the heuristic function.

Run A* to find a path from S to G.

Let S be the first node to be refined. Determine the next 5 nodes from 2nd to 6th node refined by A*. List the node labels as a comma separated list and enter the nodes in the order they are refined.

Enter a comma separated list of nodes.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- E,H,K,L,O

**Your submitted answer:** E,H,K,L,O

## Question 2 (short_answer)

For the 5 nodes listed in the previous question, list the costs (f-values) of those nodes in the same order used in the previous question.

Enter a comma separated list of numbers.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: 4,1,4

**Expected answer / accepted response:**

- 110,115,120,125,135

**Your submitted answer:** 110,115,120,125,135

## Question 3 (short_answer)

A node starts out with a default f-value of +INFINITY (or +LARGE), then A* assigns the first f-value, later it may revise the f-value and may propagate the improvement. List the nodes whose cost was revised. List them in the revision order, the first node that was revised goes first and so on.

Enter a comma separated list of nodes.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- C,J,F

**Your submitted answer:** C,J

## Question 4 (short_answer)

For the nodes listed in the previous question, list their first (non-default) f-values. Maintain the same order as in the previous question.

Enter a comma separated list of numbers.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: 4,1,4

**Expected answer / accepted response:**

- 180,155,160

**Your submitted answer:** 180,155

## Question 5 (short_answer)

What is the path found by A*?

Enter the path as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- S,E,H,D,F,G

**Your submitted answer:** S,E,H,D,F,G

## Question 6 (short_answer)

Cost of the path found by A* is _________ .

Enter a number.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: 42

**Expected answer / accepted response:**

- 150

**Your submitted answer:** 150

## Question 7 (mcq)

Did A* find an optimal path?

- **0.** a.	Yes  (**CORRECT**; **YOUR SELECTION**)
- **1.** b.	No
- **2.** c.	Cannot be determined

## Question 8 (short_answer)

What is the path found by Breadth First Search?

Enter the path as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- S,C,A,F,G

**Your submitted answer:** S,C,A,F,G

## Question 9 (short_answer)

What is the path found by Depth First Search?

Enter the path as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- S,C,A,D,H,K,O,N,G

**Your submitted answer:** S,C,A,D,H,K,O,N,G

## Question 10 (short_answer)

What is the path found by Best First Search?

Enter the path as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- S,M,J,H,K,O,N,G

**Your submitted answer:** S,M,J,H,K,L,O,N,G

## Question 11 (short_answer)

List the cost of the paths found by Breadth First Search, Depth First Search and Best First Search and A*, respectively.

Enter a comma separated list of integers.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: 17,47,7

**Expected answer / accepted response:**

- 195,280,255,150

**Your submitted answer:** 195,280,280

---

# Practice Assignment 2B (SMGS)

Recorded score: **100** | Submitted: **Yes**

## Question 1 (short_answer)

**Shared question context**

**

**

A map on a grid (where each tile is 5x5) is shown below. The locations are at grid points and are connected by two way edges (roads), where each edge has a cost that is the same in both directions.

The start node is S and the goal node is G, the MoveGen function returns neighbours in alphabetical order.

![image](images/8ddf2def09d63f5c.png)

Where needed, use Manhattan distance as the heuristic function.

For the following questions assume that Sparse-Memory Graph Search (SMGS) has enough memory to hold 4 nodes in Kernel and a special slot to hold S when it moves into Kernel. Effectively, Kernel storage can hold up to 4 nodes other than S.

Tie-breaker: when several nodes have the same best cost, use alphabetical order to break ties.

Note: ALL answers in this group must be in ALPHABETIC order.

Note: The first node inspected is S, accordingly, assign inspection numbers for other nodes.

List the nodes in OPEN after SMGS has inspected the 3rd node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- B,C,D,I,J,K,M
- K,D,J,B,C,M,I

**Your submitted answer:** B,C,D,I,J,K,M

## Question 2 (short_answer)

List the nodes in the BOUNDARY after SMGS has inspected the 3rd node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- E,H,S
- H,E,S

**Your submitted answer:** E,H,S

## Question 3 (short_answer)

List the nodes in the KERNEL after SMGS has inspected the 3rd node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- NIL

**Your submitted answer:** NIL

## Question 4 (short_answer)

List the nodes in OPEN after SMGS has inspected the 6th node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- B,C,D,F,I,J,M,N
- D,J,B,C,N,F,M,I

**Your submitted answer:** B,C,D,F,I,J,M,N

## Question 5 (short_answer)

List the nodes in the BOUNDARY after SMGS has inspected the 6th node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- E,H,L,O,S
- O,L,H,E,S

**Your submitted answer:** E,H,L,O,S

## Question 6 (short_answer)

List the nodes in the KERNEL after SMGS has inspected the 6th node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- K

**Your submitted answer:** K

## Question 7 (short_answer)

List the nodes in OPEN after SMGS has found the goal node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- A,B,C,I,J,M,N
- J,B,C,N,M,I,A

**Your submitted answer:** A,B,C,I,J,M,N

## Question 8 (short_answer)

List the nodes in the BOUNDARY after SMGS has found the goal node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- D,E,F,G,H,O,S
- G,F,D,O,H,E,S

**Your submitted answer:** D,E,F,G,H,O,S

## Question 9 (short_answer)

List the nodes in the KERNEL after SMGS has found the goal node.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- K,L
- L,K

**Your submitted answer:** K,L

---

# Week 6 - Graded Assignment 6

Recorded score: **100** | Submitted: **Yes**

## Question 1 (short_answer)

Compute the cost of the following three alignments with indel=2 and mismatch=3. Enter the costs as a comma separated list.

****

****

****

****

****

****

| TACTGACGTAGTGTCG |  | TAC_TGACGTA_GTGTCG |  | TAC_TGA_CGTA_GTG_TCG |
| --- | --- | --- | --- | --- |

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

**Answer format: 4,1,4**

**Expected answer / accepted response:**

- 6,7,8

**Your submitted answer:** 6,7,8

## Question 2 (short_answer)

Count the total number of alignments for two strings of length 8 each. Enter the count in the text box.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: 42

**Expected answer / accepted response:**

- 265729

**Your submitted answer:** 265729

## Question 3 (short_answer)

**Shared question context**

The figure (repeated from Week 5) shows a map with several locations on a grid where each tile is 10x10 in size. The locations are at grid points, and the locations are connected by two way edges (roads). Each edge has a cost that is the same in both directions.

![image](images/2edceff5e0673a3c.png)

The start node is S and the goal node is G, the MoveGen function returns neighbours in alphabetical order.

Where needed, use Manhattan distance as the heuristic function.

Tie-breaker: when several nodes have the same best cost, use alphabetical order to break ties.

Simulate Beam Search (w=2), WA* (w=2) and Sparse-Memory Graph Search on the given

map and answer the following questions.

Refer to the Beam Search algorithm in Week 6 notes.

Simulate Beam Search (use h-values) with beam width w=2. In each layer, the best two nodes are retained and that layer is expanded if it is better than the previous layer.

If nodes carry the same cost then use ALPHABETICAL ORDER to break ties. Observe that duplicate nodes are not removed from a new layer.

What is the path found by Beam Search?

Enter the path as a comma separated list.

Enter NIL if no path is found.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: A,B,C

**Expected answer / accepted response:**

- S,E,F,K,M,G
- S,E,F,C,D,G

**Your submitted answer:** S,E,F,K,M,G

## Question 4 (short_answer)

What is the cost of the path found by Beam Search?

Enter an integer.

Enter NIL if no path is found.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: 42

**Expected answer / accepted response:**

- 470
- 322

**Your submitted answer:** 470

## Question 5 (mcq)

Select the beam produced by the Beam Search algorithm.

- **0.** (S) -> (F,I)  -> (J,E)  -> (K,C)  -> (M,D)  -> (G,G)
- **1.** (S) -> (J,E)  -> (F,I)  -> (K,C)  -> (M,D)  -> (G,G)  (**CORRECT**; **YOUR SELECTION**)
- **2.** (S) -> (J,E) -> (F,I) -> (M,D) -> (K,C) -> (G,G)
- **3.** (S) -> (J,E) -> (B,O) -> (A,N) -> (C,M) -> (D,G)

## Question 6 (short_answer)

Simulate WA* (w=2) algorithm on the given map. Let S be the first node to be inspected, list the 4 nodes from 2nd to 5th node inspected by the algorithm.

Enter node labels as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- J,I,E,F

**Your submitted answer:** J,I,E,F

## Question 7 (short_answer)

What are the f-values of the nodes listed in the previous question?

Enter a comma separated list of numbers.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: 4,1,4

**Expected answer / accepted response:**

- 280,260,340,310

**Your submitted answer:** 280,260,340,310

## Question 8 (short_answer)

What is the path found by WA* (w=2) algorithm?

Enter the path as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: A,B,C

**Expected answer / accepted response:**

- S,E,F,C,D,G

**Your submitted answer:** S,E,F,C,D,G

## Question 9 (short_answer)

What is the cost of the path found by WA* (w=2) algorithm? (Compare the cost to that produced by other algorithms from earlier weeks.)

Enter a number.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: 42

**Expected answer / accepted response:**

- 322

**Your submitted answer:** 322

## Question 10 (short_answer)

**Shared question context**

For the following questions assume that Sparse-Memory Graph Search (SMGS) has enough memory to hold 4 nodes in Kernel and a special slot to hold S when it moves into Kernel. Effectively, Kernel storage can hold up to 4 nodes other than S.

ALL answers in this group must be in ALPHABETIC order.

List the nodes in OPEN after SMGS has inspected the 3rd node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- B,E,O

**Your submitted answer:** B,E,O

## Question 11 (short_answer)

List the nodes in the BOUNDARY after SMGS has inspected the 3rd node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- I,J,S

**Your submitted answer:** I,J,S

## Question 12 (short_answer)

List the nodes in the KERNEL after SMGS has inspected the 3rd node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- Nil

**Your submitted answer:** NIL

## Question 13 (short_answer)

List the nodes in OPEN after SMGS has inspected the 5th node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- A,B,C,K,O

**Your submitted answer:** A,B,C,K,O

## Question 14 (short_answer)

List the nodes in the BOUNDARY after SMGS has inspected the 5th node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- E,F,J,S

**Your submitted answer:** E,F,J,S

## Question 15 (short_answer)

List the nodes in the KERNEL after SMGS has inspected the 5th node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- I

**Your submitted answer:** I

## Question 16 (short_answer)

List the nodes in OPEN after SMGS has inspected the 7th node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- C,K,O

**Your submitted answer:** C,K,O

## Question 17 (short_answer)

List the nodes in the BOUNDARY after SMGS has inspected the 7th node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- A,F,J,S

**Your submitted answer:** A,F,J,S

## Question 18 (short_answer)

List the nodes in the KERNEL after SMGS has inspected the 7th node, where S is the first node inspected.

Enter a comma separated list of nodes in ALPHABETICAL order.

Enter NIL if there are no nodes.

NO SPACES, TABS, DOTS, BRACKETS OR UNWANTED CHARACTERS.

Answer format: X,Y,Z

**Expected answer / accepted response:**

- B,E,I

**Your submitted answer:** B,E,I

---

# Week 9 Practice Assignment 9

Recorded score: **86** | Submitted: **Yes**

## Question 1 (mcq)

Consider the following corpus: ``human machine interface for computer applications.

user opinion of computer system response time. user interface management system.

system engineering for improved response time''. What is the size of the vocabulary of

the above corpus ?

- **0.** 13
- **1.** 14
- **2.** 15  (**CORRECT**; **YOUR SELECTION**)
- **3.** 16

## Question 2 (mcq)

Let $`count(w,c)`$ be the number of times the words $`w`$ and $`c`$ appear together in the corpus

(i.e., occur within a window of few words around each other). Further, let $`count(w)`$ and

$`count(c)`$ be the total number of times the word $`w`$ and $`c`$ appear in the corpus respectively

and let $`N`$ be the total number of words in the corpus. The PMI between $`w`$ and $`c`$ is

then given by:

- **0.** log $`\frac{count(w,c)*count(w)}{N*count(c)}`$
- **1.** log $`\frac{count(w,c)*count(c)}{N*count(w)}`$
- **2.** log $`\frac{count(w,c)*N)}{count(w)*count(c)}`$  (**CORRECT**; **YOUR SELECTION**)

## Question 3 (mcq)

In order to compute SVD for a matrix, the matrix has to be a square matrix. The statement is

- **0.** True
- **1.** False  (**CORRECT**; **YOUR SELECTION**)

## Question 4 (mcq)

Let $`X`$ be the co-occurrence matrix such that the $`(i, j)`$-th entry of $`X`$ captures the PMI

between the $`i`$-th and $`j`$-th word in the corpus. Every row of $`X`$corresponds to the

representation of the $`i-`$th word in the corpus. Suppose each row of$`X`$ is normalized (i.e.,

the $`L_2`$ norm of each row is 1) then the $`(i,j)`$-th entry of $`XX^T`$ captures the:

- **0.** PMI between word $`i`$ and word $`j`$
- **1.** Euclidean distance between word $`i`$ and word $`j`$
- **2.** probability that word $`i`$ co-occurs with word $`j`$
- **3.** cosine similarity between word $`i`$ and word $`j`$  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (mcq)

Let the co-occurrence matrix $`X \in \mathbb{R}^{m \times n}`$ (i.e., there are $`m`$ words and $`n`$ context words).

Once we do a $`k`$-rank approximation of $`X`$ using SVD, we take $`W_{word} = U \Sigma`$ as the matrix

containing the representations of the words. What are the dimensions of $`W_{word}`$ ?

- **0.** m $`\times`$ n
- **1.** n $`\times`$ k
- **2.** m $`\times`$ k  (**CORRECT**; **YOUR SELECTION**)
- **3.** k $`\times`$ m

## Question 6 (mcq)

At the input layer of continuous bag of words model, we multiply a one-hot vector

$`x \in \mathbb{R}^{|V|}`$ with the parameter matrix $`W \in \mathbb{R}^{k \times |v|}`$. What does each column of $`W`$

correspond to ?

- **0.** the representation of the $`i`$-th word in the vocabulary  (**CORRECT**; **YOUR SELECTION**)
- **1.** the $`i`$-th eigen vector of the co-occurrence matrix

## Question 7 (mcq)

Consider the word $`w`$ and a word $`c`$ which appears before it. For example, $`w`$ could be

the word barks and $`c`$ could be the word dog. Let $`v_w`$ and $`u_c`$ be the representations of $`w`$

and $`c`$ respectively. Further, assume that you are training the bag-of-words model using

$`n = 1`$ (i.e., you are training the model to predict the next word given the current word).

Let $`\hat{y}`$ be the output of the model (i.e., $`\hat{y}`$ is the probability distribution over all words in

the vocabulary). In particular, $`\hat{y}_w`$ is the probability assigned by the model to the word

$`w`$. If you are using gradient descent to train the model and $`\eta`$ is the learning rate then

the update rule for $`v_w`$ is given by:

- **0.** v_w=v_w+ $`\eta`$ u_c(1-$`\hat{y_w}`$)  (**CORRECT**)
- **1.** v_w=v_w+ $`\eta`$ $`\hat{y}_w`$ (1-u_c)
- **2.** v_w=v_w- $`\eta`$ $`\hat{y}_w`$ (1-u_c)
- **3.** v_w=v_w- $`\eta`$ u_c(1-$`\hat{y_w}`$)  (**YOUR SELECTION**)

---

# Week 9 - Graded Assignment 9

Recorded score: **89** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

$`\textbf{Common Data for Q1 to Q7}`$

A corpus contains the following sentences,

knowing the name of something is different from knowing something

knowing something about everything is alright

Note: Some calculations require coding. You can use NumPy.

Some useful functions are

np.outer()

np.linalg.svd()

np.transpose()

np.matmul() or @

Suppose that we construct a vocabulary that contains unique words in the corpus. What is the size of the vocabulary,$`\textbf{V}`$?

- **0.** 7
- **1.** 6
- **2.** 11  (**CORRECT**; **YOUR SELECTION**)
- **3.** 5

## Question 2 (short_answer)

Suppose that we use one hot encoding to convert the words in the sentences to vectors. Then each word in the sentences is converted to a vector of size?

**Expected answer / accepted response:**

- 10.9,11.1

**Your submitted answer:** 11

## Question 3 (short_answer)

Construct a co-occurrence matrix using the vocabulary developed in question 1. However, drop the following words from the vocabulary (and hence from the sentences): of, the, alright, about, from. Arrange the words in the vocabulary in alphabetical order. Use a window of size 1, $`k=1`$. How many non-zero entries are there in the matrix?

**Expected answer / accepted response:**

- 16

**Your submitted answer:** 16

## Question 4 (mcq)

By using the cooccurence matrix created in Q3, compute the cosine similarity between the words in the vocabulary. While computing cosine similarity, ensure that each word vector is normalized to have a unit magnitude.  The word $`\textbf{knowing }`$is closest to which of the following words?

- **0.** name
- **1.** something
- **2.** different
- **3.** everything
- **4.** is  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (short_answer)

Compute the Pointwise Mutual Information (PMI) for the pair (knowing,something). Take $`N=9`$ and $`\log`$ to the base 2. (Enter the answer upto 3 decimal places)

**Expected answer / accepted response:**

- 1

**Your submitted answer:** 1

## Question 6 (short_answer)

Calculate the PPMI for Q5 and enter the value upto 3 decimal points

**Expected answer / accepted response:**

- 1

**Your submitted answer:** 1.000

## Question 7 (mcq)

Compute the SVD of the (normalized) co-occurrence matrix and take the rank-1 approximation (round the values in the matrix to 3 decimal points). Which of the following words are closer to the word knowing? We say the word is closer to the word **knowing** if its similarity score is greater than 0.5.

- **0.** different  (**YOUR SELECTION**)
- **1.** everything  (**CORRECT**; **YOUR SELECTION**)
- **2.** name  (**CORRECT**; **YOUR SELECTION**)
- **3.** something  (**YOUR SELECTION**)

## Question 8 (short_answer)

Suppose that we use the  continuous bag of words (CBOW) model to find vector representations of words. Suppose further that we use a context window of size 3 (that is, given the 3 context words, predict the target word $`P(w_t|(w_i,w_j,w_k))`$. The size of  word vectors (vector representation of words) is chosen to be 100 and and the vocabulary contains 10000 words. The input to the network is the one-hot encoding (also called 1-of-V encoding) of word(s). How many parameters (weights), excluding bias, are there in $`W_{word}`$? Enter the answer in thousands. For example, if your answer is 50000, then just enter 50.

**Expected answer / accepted response:**

- 1000

**Your submitted answer:** 1000

---

# Week 10 Practice Assignment 10

Recorded score: **17** | Submitted: **Yes**

## Question 1 (mcq)

RNNs are suitable for Which of the following problems?

- **0.** Given an image, generate a description about it  (**CORRECT**)
- **1.** Given the historical weather data, forecast the weather for the next  $`N`$ days.  (**CORRECT**)
- **2.** Given a speech waveform, convert it into the text.  (**CORRECT**)
- **3.** Given an image, find all objects in the image.

## Question 2 (mcq)

Consider the RNN with the following equations:

$`s_t = \sigma(Ux_t+Ws_{t-1}+b)`$

$`y_t = \mathcal{O}(Vs_t+c)`$

where, $`U,W,V,b,c`$ are parameters of the RNN cell shared across time steps, $`s_t`$ is the state vector at time step $`t`$. Suppose we define the loss $`\mathcal{L}_t(\theta)=- log(y_t)`$,

find $`\frac{\partial \mathcal{L}_t(\theta)}{\partial s_t}`$ at time step 4 ($`t=4`$).

- **0.** $`\frac{\partial \mathcal{L}_t(\theta)}{\partial s_t}`$ = $`\frac{1}{\mathcal{O}(Vs_t+c)}`$
- **1.** $`\frac{\partial \mathcal{L}_t(\theta)}{\partial s_t}`$ = $`\frac{-1}{\mathcal{O}(Vs_t+c)}`$
- **2.** $`\frac{\partial \mathcal{L}_t(\theta)}{\partial s_t}`$ = $`\frac{V\mathcal{O}(Vs_t+c)}{\mathcal{O}(Vs_t+c)}`$
- **3.** $`\frac{\partial \mathcal{L}_t(\theta)}{\partial s_t}`$ = $`\frac{-V \mathcal{O}^{\prime} (Vs_t+c)}{\mathcal{O}(Vs_t+c)}`$  (**CORRECT**; **YOUR SELECTION**)

## Question 3 (mcq)

The statement that both the input and output of RNN should be a sequence is

- **0.** True  (**YOUR SELECTION**)
- **1.** False  (**CORRECT**)

## Question 4 (short_answer)

Suppose that we need to develop an RNN model for sentiment classification. The input to the model is a sentence composed of five words and the output is the sentiments (positive or negative). Assume that each word is represented as a vector of length $`100 \times 1`$ and the output labels are one-hot encoded. Further, the state vector $`s_t`$ is initialized with all zeros of size$`50 \times 1`$. How many parameters (including bias) are there in the network?

**Expected answer / accepted response:**

- 7651.5,7652.5

**Your submitted answer:** [not present in saved_answers]

## Question 5 (mcq)

Select the true statements about BPTT?

- **0.** The gradients of Loss with respect to  parameters are added across time steps  (**CORRECT**)
- **1.** The gradients of Loss with respect to parameters are subtracted across time steps
- **2.** The gradient may vanish or explode, in general,if timesteps are too large  (**CORRECT**)
- **3.** The gradient may vanish or explode if timesteps are too small

**Your submitted answer:** [not present in saved_answers]

## Question 6 (mcq)

The statement that LSTM and GRU solves both the problem of vanishing and exploding gradients in RNN is

- **0.** True  (**YOUR SELECTION**)
- **1.** False  (**CORRECT**)

---

# Practice Assignment 3 (Plan Space Planning)

Recorded score: **88** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

The domain description of a blocks-world with a single one-armed robot is provided below.

PREDICATES

on(X,Y)    - X is directly placed on Y.

onTable(X) - X is on the table.

holding(X) - The arm is holding X.

clear(X)   - X has nothing above it, it is clear.

armEmpty   - The arm is not holding any block, it is empty.

OPERATORS

Pickup(X) - Pick up X from the table.

Preconditions: { armEmpty, clear(X), onTable(X) }

Add-Effects  : { holding(X) }

Del-Effects  : { armEmpty, onTable(X) }

Putdown(X) - Place X on the table.

Preconditions: { holding(X) }

Add-Effects  : { armEmpty, onTable(X) }

Del-Effects  : { holding(X) }

Unstack(X,Y) - Pick up X which is directly on Y.

Preconditions: { armEmpty, clear(X), on(X,Y) }

Add-Effects  : { clear(Y), holding(X) }

Del-Effects  : { armempty, on(X,Y) }

Stack(X,Y) - Place X on Y.

Preconditions: { holding(X), clear(Y) }

Add-Effects  : { armEmpty, on(X,Y) }

Del-Effects  : { holding(X), clear(Y) }

**Tie-breaker: **When choosing flaws and resolvers, choose the flaws and resolvers that lead to a plan. Throw away the flaws and resolvers that lead to deadends and cycles.

A planning problem is given below, find a plan using the operators and predicates defined in the blocks-world domain.

![image](images/b553a0fd655eaad6.png)

Start: { onTable(A), onTable(E), onTable(C),

on(D,A), on(B,E),

clear(D), clear(B), clear(C),

armEmpty }

Goal: { on(A,C), on(B,D) }

Let PSP solve the given planning problem. It starts with the following empty plan .

![image](images/ce33dead8b4d854d.png)

Is the above empty plan the correct starting point for the PSP algorithm?

- **0.** Yes  (**CORRECT**; **YOUR SELECTION**)
- **1.** No, because it has flaws

## Question 2 (short_answer)

Identify all the flaws in the empty plan. Enter the number of open goals and the number

of threats in the text box.

Enter two numbers as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: 42,17

**Expected answer / accepted response:**

- 2,0

**Your submitted answer:** 2,0

## Question 3 (mcq)

In the empty plan, the resolvers for on(A,C) are __________ .

- **0.** ADD (A_0 ≺ A_inf)
- **1.** ADD (A_0, on(A,C), A_inf)
- **2.** ADD Stack(A,C) and the corresponding links  (**CORRECT**; **YOUR SELECTION**)
- **3.** ADD Stack(?x,C) and the corresponding links, where ?x is a variable
- **4.** There are no resolvers for on(A,C)

## Question 4 (mcq)

Which of the following ordering link is true in the empty plan?

- **0.** A_0 ≺ A_inf  (**CORRECT**; **YOUR SELECTION**)
- **1.** A_inf ≺ A_0
- **2.** None of the above, because an empty plan does not have ordering links.

## Question 5 (mcq)

Now, PSP adds new actions to the empty plan to produce Plan 2 shown below.

![image](images/1fa327298cecf279.png)

Which of the following goals are resolved by the newly added actions?

- **0.** clear(C)
- **1.** clear(D)
- **2.** on(A,C)  (**CORRECT**; **YOUR SELECTION**)
- **3.** on(B,D)  (**CORRECT**; **YOUR SELECTION**)

## Question 6 (mcq)

In Plan 2, list all possible resolvers for holding(A).

- **0.** ADD Pickup(A) and the corresponding links  (**CORRECT**; **YOUR SELECTION**)
- **1.** ADD Unstack(D,A) and the corresponding links
- **2.** ADD Unstack(A,?x) and the corresponding links, where ?x is a variable  (**CORRECT**; **YOUR SELECTION**)
- **3.** ADD (A_0, holding(A), Stack(A,C))

## Question 7 (mcq)

In Plan 2, list all possible resolvers for clear(C).

- **0.** ADD (A_0, clear(C), Stack(A,C))  (**CORRECT**; **YOUR SELECTION**)
- **1.** ADD Unstack(?x,C) and the corresponding links, where ?x is a variable  (**CORRECT**; **YOUR SELECTION**)
- **2.** ADD Putdown(C) and the corresponding links
- **3.** ADD Stack(C,?x) and the corresponding links, where ?x is a variable

## Question 8 (mcq)

Resolve the flaws in Plan 2 by adding only links (do not add new actions). After adding

the links, which of the following will remain unresolved in the modified plan?

- **0.** clear(C)
- **1.** clear(D)
- **2.** holding(A)  (**CORRECT**; **YOUR SELECTION**)
- **3.** holding(B)  (**CORRECT**; **YOUR SELECTION**)

## Question 9 (mcq)

Resolve the flaws in Plan 2 by adding only links. After adding the links, which of the

following will be true in the modified plan?

- **0.** A_0 ≺ A_inf  (**CORRECT**; **YOUR SELECTION**)
- **1.** A_0 ≺ Stack(A,C)  (**CORRECT**; **YOUR SELECTION**)
- **2.** A_0 ≺ Stack(B,D)  (**CORRECT**; **YOUR SELECTION**)
- **3.** Stack(A,C) ≺ Stack(B,D)
- **4.** Stack(A,C) ≺ A_inf  (**CORRECT**; **YOUR SELECTION**)
- **5.** Stack(B,D) ≺ A_inf  (**CORRECT**; **YOUR SELECTION**)

## Question 10 (mcq)

Resolve the flaws in Plan 2 by adding only links. After adding the links, which of the

following will be true in the modified plan?

- **0.** (A_0, holding(A), Stack(A,C))
- **1.** (A_0, holding(B), Stack(B,D))
- **2.** (A_0, clear(C), Stack(A,C))  (**CORRECT**; **YOUR SELECTION**)
- **3.** (A_0, clear(D), Stack(B,D))  (**CORRECT**; **YOUR SELECTION**)
- **4.** (Stack(A,C), on(A,C), A_inf)  (**CORRECT**; **YOUR SELECTION**)
- **5.** (Stack(B,D), on(B,D), A_inf)  (**CORRECT**; **YOUR SELECTION**)

## Question 11 (mcq)

Now, PSP resolves some of the flaws in Plan 2 to produce Plan 3 shown below.

![image](images/54200cca73ebf4f4.png)

In Plan 3, list all possible resolvers for armEmpty.

- **0.** ADD (A_0, armEmpty, Pickup(A))  (**CORRECT**; **YOUR SELECTION**)
- **1.** ADD (Stack(B,D), armEmpty, Pickup(A))  (**CORRECT**)
- **2.** ADD (Stack(A,C), armEmpty, Pickup(A))
- **3.** ADD Putdown(?x) and the corresponding links, where ?x is a variable  (**CORRECT**)
- **4.** ADD Stack(?y,?z) and the corresponding links, where ?y and ?z are variables  (**CORRECT**)

## Question 12 (mcq)

Resolve the flaws in Plan 3 by adding only links. After adding new links, which of the

following will remain unresolved in the modified plan?

- **0.** clear(A)  (**CORRECT**; **YOUR SELECTION**)
- **1.** clear(B)
- **2.** holding(A)
- **3.** holding(B)  (**CORRECT**; **YOUR SELECTION**)

## Question 13 (mcq)

Now, PSP resolves some of the flaws in Plan 3 to produce Plan 4 shown below.

![image](images/a9d47c0f81161d42.png)

Identify the threats in Plan 4

- **0.** Pickup(A) is a threat to (A_0 ≺ Unstack(B,E))
- **1.** Pickup(A) is a threat to (A_0, armEmpty, Unstack(B,E))  (**CORRECT**; **YOUR SELECTION**)
- **2.** Unstack(B,E) is a threat to (A_0 ≺ Pickup(A))
- **3.** Unstack(B,E) is a threat to (A_0, armEmpty, Pickup(A))  (**CORRECT**; **YOUR SELECTION**)

## Question 14 (mcq)

Which of the following will appear in the list of possible resolvers for the threats in Plan 4?

- **0.** ADD (Pickup(A) ≺ Stack(B,D))
- **1.** ADD (Pickup(A) ≺ Unstack(B,E))  (**CORRECT**; **YOUR SELECTION**)
- **2.** ADD (Stack(B,D) ≺ Pickup(A))
- **3.** ADD (Unstack(B,E) ≺ Pickup(A))  (**CORRECT**; **YOUR SELECTION**)
- **4.** ADD (Unstack(B,E) ≺ Stack(A,C))

## Question 15 (mcq)

If PSP refines Plan 4 and recursively refines all the resulting plans, will PSP discover a

flawless partial order plan?

- **0.** Yes  (**YOUR SELECTION**)
- **1.** No  (**CORRECT**)
- **2.** Cannot be determined

---

# Week 8 - Graded Assignment 8

Recorded score: **95** | Submitted: **Yes**

## Question 1 (mcq)

Consider the state S = { on(C,A), onTable(A), onTable(B), clear(B), clear(C), armEmpty },

then γ(S, Unstack(A,C)) is __________ .

- **0.** { ¬on(C,A), holding(A), clear(C), ¬armEmpty }
- **1.** { ¬on(C,A), holding(C), clear(A), ¬armEmpty }
- **2.** { on(C,A), onTable(A), onTable(B), clear(B), clear(C), armEmpty }
- **3.** undefined (or error) state  (**CORRECT**; **YOUR SELECTION**)

## Question 2 (mcq)

Let goal G = { on(B,A), on(C,B) }, then γ<sup>-1</sup>(G, Stack(B,A)) is __________ .

- **0.** { holding(A), clear(B), on(C,B) }
- **1.** { holding(B), clear(A), on(C,B) }  (**CORRECT**; **YOUR SELECTION**)
- **2.** { on(B,A), on(C,B) }
- **3.** undefined (or error) state

## Question 3 (mcq)

The conditions for an action ‘**a**’ to be relevant to a goal ‘**g**’ are __________ .

- **0.** **(g ∩ Add-Effect(a)) = φ
  
  **
- **1.** **(g ∩ Add-Effect(a)) ≠ φ
  
  **  (**CORRECT**; **YOUR SELECTION**)
- **2.** **(g ∩ Del-Effect(a)) = φ
  
  **  (**CORRECT**; **YOUR SELECTION**)
- **3.** **(g ∩ Del-Effect(a)) ≠ φ**

## Question 4 (mcq)

Which of the following is/are true about Goal Stack Planning?

- **0.** It searches the space like BSSP, and constructs the plan like BSSP
- **1.** It searches the space like FSSP, and constructs the plan like FSSP
- **2.** It searches the space like BSSP, and constructs the plan like FSSP  (**CORRECT**)
- **3.** It searches the space like FSSP, and constructs the plan like BSSP  (**YOUR SELECTION**)

## Question 5 (mcq)

The Sussman Anomaly illustrates that __________ .

- **0.** even simple blocks problems may have non-serializable sub-goals  (**CORRECT**; **YOUR SELECTION**)
- **1.** even simple blocks problems can have serializable sub-goals
- **2.** Goal Stack Planning always finds the shortest plan in the blocks world domain
- **3.** Backward State Space Planning always finds the shortest plan in the blocks world domain

## Question 6 (mcq)

A partial plan is represented by __________ .

- **0.** a set of actions  (**CORRECT**; **YOUR SELECTION**)
- **1.** a set of ordering links between actions  (**CORRECT**; **YOUR SELECTION**)
- **2.** the start state, the goal state, and some intermediate states
- **3.** a set of causal links between actions  (**CORRECT**; **YOUR SELECTION**)
- **4.** the current state and its applicable actions

## Question 7 (short_answer)

**Shared question context**

The domain description of a blocks-world with a single one-armed robot is provided below.

PREDICATES

on(X,Y)    - X is directly placed on Y.

onTable(X) - X is on the table.

holding(X) - The arm is holding X.

clear(X)   - X has nothing above it, it is clear.

armEmpty   - The arm is not holding any block, it is empty.

OPERATORS

Pickup(X) - Pick up X from the table.

Preconditions: { armEmpty, clear(X), onTable(X) }

Add-Effects  : { holding(X) }

Del-Effects  : { armEmpty, onTable(X) }

Putdown(X) - Place X on the table.

Preconditions: { holding(X) }

Add-Effects  : { armEmpty, onTable(X) }

Del-Effects  : { holding(X) }

Unstack(X,Y) - Pick up X which is directly on Y.

Preconditions: { armEmpty, clear(X), on(X,Y) }

Add-Effects  : { clear(Y), holding(X) }

Del-Effects  : { armempty, on(X,Y) }

Stack(X,Y) - Place X on Y.

Preconditions: { holding(X), clear(Y) }

Add-Effects  : { armEmpty, on(X,Y) }

Del-Effects  : { holding(X), clear(Y) }

Tie-breaker: When actions are chosen non-deterministically, choose actions that lead to a plan. Throw away the actions that lead to dead-ends and cycles.

Tie-breaker: Treat the goal description, preconditions and effects as lists that are accessed from left to right. When the elements in a list are pushed one by one to a stack, the last element in the list will be at the top of the stack. It has the effect of reversing the list.

A planning problem is given below, find a plan using the operators and predicates defined in

the blocks-world domain.

![image](images/c6abacab0c5024c6.png)

**Start: { onTable(A), onTable(E),

on(D,A), on(B,C), on(C,E),

clear(D), clear(B),

armEmpty }

Goal: { on(D,C), on(B,A) }**

What is the length of the optimal plan? Enter the number of actions in the optimal plan.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: 42

**Expected answer / accepted response:**

- 6

**Your submitted answer:** 6

## Question 8 (mcq)

Which of the following are **applicable** actions for the given planning problem?

- **0.** Pickup(B)
- **1.** Pickup(D)
- **2.** Unstack(D,A)  (**CORRECT**; **YOUR SELECTION**)
- **3.** Unstack(B,C)  (**CORRECT**; **YOUR SELECTION**)

## Question 9 (mcq)

Let Forward State Space Planning find the shortest plan. Which of the following can be

the last action of the shortest plan?

- **0.** Putdown(B)
- **1.** Putdown(D)
- **2.** Stack(D,C)  (**CORRECT**; **YOUR SELECTION**)
- **3.** Stack(B,A)  (**CORRECT**; **YOUR SELECTION**)
- **4.** Unstack(D,A)
- **5.** Unstack(B,C)

## Question 10 (mcq)

Which of the following are **relevant** actions for the given planning problem?

- **0.** Putdown(B)
- **1.** Putdown(D)
- **2.** Stack(D,C)  (**CORRECT**; **YOUR SELECTION**)
- **3.** Stack(B,A)  (**CORRECT**; **YOUR SELECTION**)
- **4.** Unstack(D,A)
- **5.** Unstack(B,C)

## Question 11 (mcq)

Let Backward State Space Planning find a plan. Which of the following can be the first

action added to the plan by the planner?

- **0.** Pickup(B)
- **1.** Pickup(D)
- **2.** Stack(D,C)  (**CORRECT**; **YOUR SELECTION**)
- **3.** Stack(B,A)  (**CORRECT**; **YOUR SELECTION**)
- **4.** Unstack(D,A)
- **5.** Unstack(B,C)

## Question 12 (mcq)

Let Backward State Space Planning find a shortest plan. Which of the following can be

the last action added to the plan by the planner?

- **0.** Pickup(D)
- **1.** Pickup(B)
- **2.** Stack(D,C)
- **3.** Stack(B,A)
- **4.** Unstack(D,A)  (**CORRECT**; **YOUR SELECTION**)
- **5.** Unstack(B,C)  (**CORRECT**; **YOUR SELECTION**)

## Question 13 (mcq)

Which of the following can be pushed as the first three elements in that order onto the

stack by the Goal Stack Planning algorithm? In the representation below the stack has a

bottom on the right marked by the entry BOTTOM.

- **0.** Pickup(B); Stack(B,D); BOTTOM
- **1.** Pickup(B); Stack(B,D); { Pickup(B), Stack(B,D) }; BOTTOM
- **2.** on(B,A); on(D,C); { on(D,C), on(B,A) }; BOTTOM  (**CORRECT**; **YOUR SELECTION**)
- **3.** on(D,C); on(B,A); { on(D,C), on(B,A) }; BOTTOM

## Question 14 (mcq)

Which of the following can be the first action popped out of the stack in Goal Stack

Planning?

- **0.** Stack(B,A)
- **1.** Unstack(D,A)  (**CORRECT**; **YOUR SELECTION**)
- **2.** Putdown(D)
- **3.** Unstack(B,C)

## Question 15 (short_answer)

Let PSP solve the given planning problem. The initial plan is shown below. Identify the

open goals in the partial plan and resolve those flaws. Resolve the open goals using

causal links, do not add new actions to the graph. Enter the number of open goals,

threats and causal links in the textbox.

![image](images/4f9195b62fd973a5.png)

Enter the number of open goals, threats and casual links as a comma separated list.

NO SPACES, TABS, DOTS, BRACKETS OR EXTRANEOUS CHARACTERS.

Answer format: 3,1,4

**Expected answer / accepted response:**

- 2,0,0

**Your submitted answer:** 2,0,0

## Question 16 (mcq)

Now, PSP has added three new actions to the initial plan. Identify the flaws and resolve them by adding causal links and ordering links. Then, identify the remaining open goals and threats in the partial plan.

![image](images/6f82613d391d07f7.png)

Which of the following are possible resolvers for armEmpty (ae) in this plan?

- **0.** (A0, armEmpty, Pickup(D))  (**CORRECT**; **YOUR SELECTION**)
- **1.** (Pickup(D), armEmpty, Stack(B,A))
- **2.** (Stack(B,A), armEmpty, Pickup(D))  (**CORRECT**; **YOUR SELECTION**)

## Question 17 (mcq)

After adding the missing links, the open goals in the partial plan are __________

- **0.** armEmpty
- **1.** clear(A)  (**CORRECT**; **YOUR SELECTION**)
- **2.** clear(B)
- **3.** clear(C)  (**CORRECT**; **YOUR SELECTION**)
- **4.** clear(D)
- **5.** holding(B)  (**CORRECT**; **YOUR SELECTION**)
- **6.** holding(D)
- **7.** on(D,C)
- **8.** on(B,A)
- **9.** onTable(D)  (**CORRECT**; **YOUR SELECTION**)

## Question 18 (mcq)

The goals that are resolved by causal links are __________ .

- **0.** armEmpty  (**CORRECT**; **YOUR SELECTION**)
- **1.** clear(A)
- **2.** clear(B)
- **3.** clear(C)
- **4.** clear(D)  (**CORRECT**; **YOUR SELECTION**)
- **5.** holding(B)
- **6.** holding(D)  (**CORRECT**; **YOUR SELECTION**)
- **7.** on(D,C)  (**CORRECT**; **YOUR SELECTION**)
- **8.** on(B,A)  (**CORRECT**; **YOUR SELECTION**)
- **9.** onTable(D)

## Question 19 (mcq)

Consider the case where preconditions do not admit negative predicates. What are the

necessary conditions for an action **a1** to become a threat to a causal link (**a2,P,a3**)?

- **0.** a1 produces ¬Q such that P can be unified with Q.  (**CORRECT**; **YOUR SELECTION**)
- **1.** a1 produces Q such that P can be unified with ¬Q.
- **2.** It is possible for a1 to be scheduled after a2.  (**CORRECT**; **YOUR SELECTION**)
- **3.** It is possible for a1 to be scheduled before a2.
- **4.** It is possible for a1 to be scheduled after a3.
- **5.** It is possible for a1 to be scheduled before a3.  (**CORRECT**; **YOUR SELECTION**)

## Question 20 (mcq)

Fill in the blanks. In Plan Space Planning the producer-consumer relationship is

represented by __________

- **0.** an ordering constraint
- **1.** a causal link  (**CORRECT**; **YOUR SELECTION**)
- **2.** a binding constraint
- **3.** a threat

---

# Week 12 Practice Assignment 12

Recorded score: **78** | Submitted: **Yes**

## Question 1 (mcq)

In the Transformer architecture, which of the following statements are true about the self-attention mechanism and its role within the encoder?

Select all that apply:

- **0.** The self-attention mechanism allows each position in the input sequence to attend to all positions, thus capturing dependencies regardless of their distance in the sequence.  (**CORRECT**; **YOUR SELECTION**)
- **1.** In multi-head self-attention, each head learns different aspects of the input data by using distinct sets of learned weight matrices for queries, keys, and values.  (**CORRECT**; **YOUR SELECTION**)
- **2.** The self-attention mechanism can only capture local dependencies due to its fixed receptive field, making it less suitable for tasks requiring long-range context understanding.

## Question 2 (mcq)

In the Transformer decoder, which of the following statements about the decoder's masked multi-head self-attention and encoder-decoder attention mechanisms are true?

Select all that apply:

- **0.** The masked multi-head self-attention mechanism in the decoder ensures that the prediction for a particular position can depend only on known outputs for preceding positions in the sequence.  (**CORRECT**; **YOUR SELECTION**)
- **1.** The encoder-decoder attention mechanism allows the decoder to focus on relevant parts of the input sequence by computing attention scores between the decoder's query vectors and the encoder's output key vectors.  (**CORRECT**; **YOUR SELECTION**)
- **2.** During training, the masked multi-head self-attention mechanism in the decoder is used to prevent the decoder from seeing future tokens by applying a mask that sets attention scores to zero for all future positions.  (**CORRECT**)
- **3.** The output of the encoder-decoder attention mechanism is passed directly to the final softmax layer without any further processing.

## Question 3 (short_answer)

Calculate the number of parameters in a single Transformer encoder layer given the following:

Input dimension: 64

Number of heads in multi-head attention: 4

Dimension of each head: 16

Dimension of feed-forward network: 120

Assume the weight matrices for the linear transformations in multi-head attention and the feed-forward network are the primary contributors to the parameter count.

**Expected answer / accepted response:**

- 27648

**Your submitted answer:** 31744

## Question 4 (short_answer)

**Shared question context**

**Common data for questions 4 to 6:**

Given an input sequence of length 4 with the following token embeddings:

```math
x= \begin{bmatrix}0.1 & 0.3 &0.5 & 0.2\\0.4 & 0.1 & 0.6 & 0.8 \\0.7 & 0.2 & 0.9 & 0.1 \\ 0.5 & 0.4 & 0.2 & 0.6\end{bmatrix}
```

and the following weight matrices for queries $`(W_Q)`$, keys $`(W_K)`$, and values $`(W_V)`$:

```math
W_Q = 
\begin{bmatrix}
0.2 & 0.3 \\
0.4 & 0.1 \\
0.1 & 0.5 \\
0.6 & 0.2 \\
\end{bmatrix}
```

```math
W_K = 
\begin{bmatrix}
0.3 & 0.1 \\
0.2 & 0.4 \\
0.5 & 0.3 \\
0.1 & 0.6 \\
\end{bmatrix}
```

```math
W_V = 
\begin{bmatrix}
0.4 & 0.2 \\
0.3 & 0.7 \\
0.5 & 0.1 \\
0.2 & 0.4 \\
\end{bmatrix}
```

** Note:** Write a python code to solve these questions

Calculate the Query $`(Q)`$ matrix using the input embeddings $`\chi`$ and the weight matrix $`W_{Q}`$. Enter the sum of elements of $`Q`$.

**Expected answer / accepted response:**

- 3.98, 4.12

**Your submitted answer:** 4.03

## Question 5 (short_answer)

Compute the attention weights for the first query vector. Enter the maximum entry in the attention weights.

**Expected answer / accepted response:**

- 0.2, 0.3

**Your submitted answer:** 0.2624

## Question 6 (short_answer)

Calculate the context vector for the first query vector. Enter the maximum entry of the context vector.

**Expected answer / accepted response:**

- 0.5, 0.7

**Your submitted answer:** 0.6101

---

# Week 12 - Graded Assignment 12

Recorded score: **100** | Submitted: **Yes**

## Question 1 (short_answer)

Consider a small sequence of three words: ``The cat sat''.

Assume we have the following word embeddings for the words:

`The': 
```math
\begin{bmatrix}
1 \\
0
\end{bmatrix}
```

`cat':

```math
\begin{bmatrix}
0\\ 1
\end{bmatrix}
```

`sat':

```math
\begin{bmatrix}
1\\ 1
\end{bmatrix}
```

Also, assume we have the following transformation matrices:

- Query matrix ($`W_{q}`$ ):

$`W_{q}`$  =
```math
\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}
```

- Key matrix ($`W_{k}`$ ):

$`W_{k}`$  = 
```math
\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}
```

- Value matrix ($`W_{v}`$ ):

$`W_{v}`$  = 
```math
\begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}
```

1.Create the Query ($`Q`$), Key ($`K`$), and Value ($`V`$) Matrices (containing vectors $`q, k, v`$ for each input word)

**Note:** If $`X`$ is a matrix containing input vectors as columns, the $`W_QX`$ will give a matrix $`Q`$ containing $`q`$ vector as column for each input word. Similarly for $`K`$ and $`V`$.

What is the sum of values in the value vector of the third word?

**Expected answer / accepted response:**

- 3

**Your submitted answer:** 3

## Question 2 (short_answer)

**Compute the Attention Scores.**

Calculate the attention scores (unnormalized) using the dot product of queries and keys (In vector form, we will compute $`Q^TK`$)

How many values will this matrix contain?

**Expected answer / accepted response:**

- 9

**Your submitted answer:** 9

## Question 3 (short_answer)

**Apply the Softmax Function to get the attention weights.**

**Note 1:** The softmax will be applied row-wise on the matrix $`Q^TK`$ and the results will be kept row-wise in a matrix, say $`A`$ called attention weights matrix.

**Note 2:** Here, we could have divided by $`\dfrac{1}{\sqrt{d_k}} = \dfrac{1}{\sqrt{2}}`$ before applying Softmax, but for simplicity, we will skip that.

What is the value of the attention weight coming from the second word for the first word, i.e., $`\alpha_{12}`$?

**Expected answer / accepted response:**

- 0.3 , 0.45

**Your submitted answer:** 0.42

## Question 4 (short_answer)

**Compute the Output, i.e, $`z`$ vectors (one vector for each input word by computing $`VA`$ where $`V`$ is the values matrix and $`A`$ is the attention weights matrix.**

What is the sum of values in the output vector for first works, i.e. $`z_1`$?

**Note:** $`AV^T`$ will give the results in the form of row vectors. As out input matrix X was a matrix containing input vectors as columns, we want to stick with the same for the outputs as well.

**Expected answer / accepted response:**

- 2,3

**Your submitted answer:** 2
