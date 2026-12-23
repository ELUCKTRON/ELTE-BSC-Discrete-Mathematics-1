# 08 - Enumeration Problems

> Summary of exercise sheet 08 of Discrete Mathematics 1. Not official material.

This sheet combines the basic counting formulas (permutations, variations, combinations) with a few extra tricks: restricting special positions, splitting into cases, counting the complement, and pre-filling boxes.

> **Rule (sum and product).** Disjoint cases are **added**; independent consecutive choices are **multiplied**.

> **Rule (complement).** $`\#\text{good} = \#\text{all} - \#\text{bad}`$. Use it whenever the condition says "at least one".

## Exercise types and how to solve them

### 1. Digit arrangements with divisibility
Handle the restricted positions first (last digit for divisibility, first digit cannot be 0), then arrange the rest freely.
- divisible by 2: last digit even;
- divisible by 4: the number formed by the last two digits is divisible by 4;
- divisible by 5: last digit 0 or 5.

> **Example.** Using $1,2,3,5,6$ once each: even numbers end in 2 or 6, so $2 \cdot 4! = 48$. Divisible by 4: the endings $12, 16, 32, 36, 52, 56$ work, so $6 \cdot 3! = 36$.

> **Pitfall.** When 0 is among the digits, split into cases. Digits $0,1,2,3,5$ once each, divisible by 5: ending in 0 gives $4! = 24$; ending in 5 leaves 3 non-zero choices for the front, so $3 \cdot 3! = 18$. Total $42$.

### 2. Choices with roles or with special members
Pick the special roles first, then the unordered rest.

> **Example.** From 20 people choose a leader and 3 ordinary members: $20 \binom{19}{3}$. A fixed person is the leader: $\binom{19}{3}$. A fixed person is an ordinary member: $19 \binom{18}{2}$. In the committee at all: the sum of the last two cases.

Prizes that are all *different* and go to different people form a variation: 3 different prizes among 8 people give $8 \cdot 7 \cdot 6$.

### 3. Selecting from two kinds of objects
"Exactly $j$ of the special kind": choose those and the rest separately, then multiply. "At least $j$": add the exact cases, or subtract the small cases from the total.

> **Example.** 100 items, 5 defective, choose 6. Exactly 2 defective: $\binom{5}{2}\binom{95}{4}$. At least 1 defective: $\binom{100}{6} - \binom{95}{6}$.

Card draws work the same way (suits play the role of kinds). "At least one card of every suit" with 5 cards from 4 suits of 8: one suit appears twice, so $4 \binom{8}{2} 8^3$.

### 4. Splitting people into labelled groups
Fill the groups one after another.

> **Formula.** Splitting $n$ distinct objects into labelled groups of sizes $k_1, \dots, k_m$: $\dbinom{n}{k_1}\dbinom{n-k_1}{k_2}\cdots = \dfrac{n!}{k_1!\cdots k_m!}$.

> **Example.** 9 people into 3 labelled rooms of 3: $\binom93\binom63 = 1680$. If the rooms were unlabelled, divide by $3!$.

Forming man-woman pairs: choose the people for each side, then match them by a permutation: $\binom{9}{4}\binom{10}{4} \cdot 4!$ for 4 pairs from 9 men and 10 women.

### 5. Identical balls into distinct boxes with lower bounds
Pre-fill each box with its minimum, then distribute the rest freely by stars and bars.

> **Example.** 20 identical balls into 5 boxes, at least 2 each: put 10 in first, then $\binom{10 + 5 - 1}{4} = \binom{14}{4} = 1001$.

### 6. Walks on the number line
With $N$ jumps of $\pm 1$ from $0$ to $t$: if $x$ jumps go right, $x - (N - x) = t$, so $x = (N + t)/2$. The answer is $\binom{N}{x}$ (choose which jumps go right); if $N + t$ is odd there is no way.

> **Example.** 10 jumps from 0 to 4: $x = 7$, so $\binom{10}{7} = 120$.

### 7. Geometry counts
Triangles with vertices among points on two lines ($m$ on one, $n$ on the other): three points on the same line are not a triangle, so take 2 from one line and 1 from the other: $\binom{m}{2}n + \binom{n}{2}m$.

> **Example.** 4 and 6 points: $6 \cdot 6 + 15 \cdot 4 = 96$.

### 8. Sum of all numbers of a given type
By symmetry each digit appears equally often in each position. Sum per position $=$ (times each digit appears there) $\times$ (sum of digits); multiply by $11\ldots1$.

> **Example.** All arrangements of $1,2,3,4$: each digit is in each place $3! = 6$ times, so each place sums to $6 \cdot 10 = 60$ and the total is $60 \cdot 1111 = 66660$.

With repetition allowed (length $L$ from $d$ digits), each digit appears $d^{L-1}$ times in each place.

### 9. Distinct balls into compartments of fixed size
Choose which compartments are used, then split the balls among them.
- order inside a compartment matters: arrange all balls in a row and cut it into blocks: $n!$ ways;
- order inside does not matter: $n!/(k!)^m$ for $m$ compartments of $k$.

### 10. Binomial coefficient identities and equations
Prove identities by a counting story: $\binom{n+1}{k} = \binom{n}{k-1} + \binom{n}{k}$ (does a fixed element belong to the chosen set or not?) and $k\binom{n}{k} = n\binom{n-1}{k-1}$ (choose a $k$-team and its captain, in two orders). For equations, write the coefficients as factorials and cancel.

> **Example.** $\binom{n}{2} = 15 \iff n(n-1) = 30 \iff n = 6$.

## Methods
- Restricted positions first: last digit for divisibility, no leading zero.
- Case split: add disjoint cases, e.g. last digit 0 vs. 5.
- Complement: subtract the bad cases for "at least one".
- Exact-type selection: product of binomial coefficients per kind.
- Labelled groups: multinomial coefficient; divide by group orders if unlabelled.
- Pre-fill then stars and bars: lower bounds per box.
- Count right-steps: number-line walks become a binomial coefficient.
- Symmetry of positions: sums over all arrangements.
- Counting story: combinatorial proofs of binomial identities.
