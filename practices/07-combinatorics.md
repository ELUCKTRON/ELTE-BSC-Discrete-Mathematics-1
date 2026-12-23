# 07 - Combinatorics

> Summary of exercise sheet 07 of Discrete Mathematics 1. Not official material.

## The decision table
Almost every exercise on this sheet is answered by two questions: **does order matter?** and **may an element be used more than once?** Here $n$ is the number of available kinds of objects and $k$ the number chosen.

| | no repetition | repetition |
|---|---|---|
| order matters (variation) | $\dfrac{n!}{(n-k)!}$ | $n^k$ |
| order irrelevant (combination) | $\dbinom{n}{k}$ | $\dbinom{n+k-1}{k}$ |
| all $n$ in a row (permutation) | $n!$ | $\dfrac{n!}{k_1!\cdots k_m!}$ |

> **Definition.** A permutation of a finite set $A$ is a bijection $A \to A$; a $k$-variation without repetition is an injection $`\{1,\dots,k\} \to A`$; with repetition, any function $`\{1,\dots,k\} \to A`$.

> **Definition.** A $k$-combination with repetition of $A$ is a function $f: A \to \mathbb{N}$ with $\sum_{a \in A} f(a) = k$: only *how many* of each kind is chosen matters.

> **Rule (product rule).** If a choice is made in steps with $c_1, c_2, \dots$ options at each step, independent of earlier choices' identity, the total is $c_1 \cdot c_2 \cdots$.

## Exercise types and how to solve them

### 1. Ordering distinct objects
Filling positions one by one gives $n(n-1)\cdots 1 = n!$.

> **Example.** 7 different books on a shelf: $7! = 5040$ orders.

### 2. Round-table arrangements
Seatings that differ only by a rotation count as the same. Either divide $n!$ by the $n$ rotations, or fix one person's seat and arrange the rest.

> **Formula (cyclic permutations).** $n$ objects around a circle: $(n-1)!$.

> **Example.** 5 people at a round table: $4! = 24$. If two given people must sit together, glue them into one unit: $3!$ circular arrangements of 4 units, times $2$ for their internal order, giving $12$.

### 3. Permutations with repetition (identical items)
Count as if all items were distinct, then divide by the internal orders of each group of identical items, since those swaps do not change the result.

> **Example.** Rearrangements of the letters of LEVEL (L twice, E twice, V once): $`\dfrac{5!}{2!\,2!\,1!} = 30`$.

The same reasoning handles digit strings with repeated digits and rows of coloured balls.

### 4. Variations without repetition
Choose an ordered list of $k$ different elements out of $n$: $n(n-1)\cdots(n-k+1)$.

> **Example.** Gold, silver and bronze among 10 runners: $10 \cdot 9 \cdot 8 = 720$. Giving 3 *different* prizes to 3 of 10 people (one each) is the same count.

### 5. Variations with repetition
Each of $k$ positions independently gets one of $n$ values: $n^k$.

> **Example.** 4-digit PIN codes: $10^4$. A 20-question test with 4 choices per question: $4^{20}$ answer sheets. 10 coin flips: $2^{10}$ sequences.

> **Pitfall.** Numbers cannot start with 0. Four-digit numbers with distinct digits: $9 \cdot 9 \cdot 8 \cdot 7 = 4536$ (first digit from $1$-$`9`$, then 0 is allowed again). In base $b$ the first digit has $b - 1$ options.

### 6. Combinations without repetition
Choosing a $k$-element subset, order irrelevant: $\binom{n}{k} = \dfrac{n!}{k!(n-k)!}$.

> **Example.** A 3-member team from 12 people: $\binom{12}{3} = 220$. If one particular person must be in it: choose the other 2 from 11, $\binom{11}{2} = 55$. If the team must avoid a given person: $\binom{11}{3}$.

Identical objects handed to different people, at most one each, also lead to a combination (only *who* receives counts). All subsets of an $n$-set: $2^n$, since each element is in or out.

### 7. Combinations with repetition (stars and bars)
Choosing $k$ items from $n$ kinds, any number of each: encode a choice as $k$ stars separated by $n - 1$ bars. Every such string corresponds to exactly one choice.

> **Formula.** $\dbinom{n + k - 1}{k} = \dbinom{n + k - 1}{n - 1}$.

> **Example.** 10 identical candies among 4 children (some may get none): $\binom{13}{3} = 286$. Buying 6 postcards from 9 designs (repeats allowed): $\binom{14}{6}$.

### 8. Grouping constraints
Objects that must stay together become one block; multiply by the internal arrangements of each block.

> **Example.** 3 couples in a row of 6 seats, each couple side by side: $3! \cdot 2^3 = 48$.

### 9. Factorial equations
Cancel the common factorial part, giving a polynomial equation, and keep only nonnegative integer solutions.

> **Example.** $\dfrac{(n+1)!}{(n-1)!} = 30 \iff n(n+1) = 30 \iff n = 5$ (the root $n = -6$ is rejected).

> **Mistake.** Using a variation when order does not matter (or the reverse) is the most common error. Ask: would swapping two chosen items give a different outcome?

## Methods
- Decision table: order matters? repetition allowed? Then pick the formula.
- Product rule: fill positions one at a time and multiply the options.
- Overcount and divide: identical items or rotations counted multiple times.
- Fix one element: circular arrangements give $(n-1)!$.
- Stars and bars: identical items into distinct groups.
- Block method: glue items that must be adjacent, then multiply by internal orders.
- Leading-digit care: restrict the first position, then continue.
- Cancel factorials: reduce equations with factorials to polynomials.
