# 07 - Combinatorics

> Summary of lecture 07 of Discrete Mathematics 1. Not official material.

## What combinatorics asks
Combinatorics is about finite arrangements: how many there are, which one is best, and whether one with given properties exists at all. Almost every counting argument is built from two basic rules.

> **Rule (sum).** If $A$ and $B$ are disjoint finite sets, choosing one element from $A$ *or* $B$ can be done in $|A|+|B|$ ways.

> **Rule (product).** Choosing one element from $A$ *and* one from $B$ can be done in $|A|\cdot|B|$ ways (the pairs fill an $|A|\times|B|$ table).

> **Example.** 3 sweet and 2 savoury snacks: one snack of either kind in $3+2=5$ ways, one of each kind in $3\cdot2=6$ ways.

## The six basic arrangement types
Two questions decide the formula: **does order matter?** and **may an element repeat?**

| Type | Order | Repeat | Count |
|---|---|---|---|
| permutation | yes | each exactly once | $n!$ |
| permutation with repetition | yes | kind $i$ exactly $k_i$ times | $\dfrac{n!}{k_1!\cdots k_m!}$ |
| variation | yes | no | $\dfrac{n!}{(n-k)!}$ |
| variation with repetition | yes | yes | $n^k$ |
| combination | no | no | $\binom nk$ |
| combination with repetition | no | yes | $\binom{n+k-1}{k}$ |

## Permutations
> **Definition (permutation).** An ordering of all $n$ elements of a set, i.e. a bijection $A\to A$. Their number is $n!=n(n-1)\cdots1$, with $0!=1$.

Why: $n$ choices for the first place, $n-1$ for the second, and so on (product rule).

> **Example.** 4 books on a shelf: $4!=24$ orders.

> **Formula (permutations with repetition).** Arranging $n=k_1+\dots+k_m$ objects where the $i$-th kind appears $k_i$ times and copies are indistinguishable: $`\dfrac{n!}{k_1!\,k_2!\cdots k_m!}`$.

Why: label every copy, giving $n!$ orders; then each real arrangement was counted $k_1!\cdots k_m!$ times, once for each way of shuffling identical copies among their positions.

> **Example.** Rearrangements of the letters of BANANA (3 A, 2 N, 1 B): $`\dfrac{6!}{3!\,2!\,1!}=60`$.

## Variations
> **Formula (variation without repetition).** Sequences of length $k$ from $n$ distinct elements, no element used twice: $n(n-1)\cdots(n-k+1)=\dfrac{n!}{(n-k)!}$ for $k\le n$, and $0$ for $k>n$.

> **Example.** Choosing a chair, deputy and secretary from 10 people: $10\cdot9\cdot8=720$.

> **Formula (variation with repetition).** Sequences of length $k$ from $n$ elements, repeats allowed: $n^k$.

> **Example.** 4-digit PIN codes: $10^4$. Subsets of an $n$-element set correspond to 0-1 strings of length $n$ (1 = "element is in"), so there are $2^n$ of them.

## Combinations
> **Definition (binomial coefficient).** $`\binom nk=\dfrac{n!}{k!\,(n-k)!}`$ for $0\le k\le n$; it counts the $k$-element subsets of an $n$-element set.

Why: count ordered selections, $n!/(n-k)!$, then divide by $k!$ because every subset was counted once for each of its orderings.

> **Example.** A 5-out-of-90 lottery ticket can be filled in $`\binom{90}{5}=43\,949\,268`$ ways; 0-1 strings of length 12 with exactly seven 1s: $\binom{12}{7}$.

> **Formula (combination with repetition).** Choosing $k$ items from $n$ types, order irrelevant, types may repeat: $\binom{n+k-1}{k}$.

Why (stars and bars): write a selection as $k$ ones (the items) and $n-1$ zeros (separators between types). Every such string of length $n+k-1$ is one selection, and it is fixed by where the $k$ ones go.

> **Example.** 3 scoops from 4 ice-cream flavours: $\binom{6}{3}=20$. Distributing 11 identical sweets to 5 children: $\binom{15}{11}$.

> **Mistake.** Using $\binom nk$ when items may repeat, or $n^k$ when order does not matter. Always answer the two questions (order? repetition?) first.

## Binomial theorem and binomial coefficients
> **Theorem (binomial).** $(x+y)^n=\displaystyle\sum_{k=0}^{n}\binom nk x^k y^{n-k}$.

Why: expanding $n$ brackets means choosing $x$ or $y$ from each; the term $x^ky^{n-k}$ appears once for every way of choosing the $k$ brackets that give $x$.

> **Example.** The coefficient of $x^2$ in $(x+2)^4$ is $\binom42\cdot2^2=24$.

> **Property (binomial coefficients).** Symmetry $\binom nk=\binom n{n-k}$; Pascal $\binom{n+1}{k+1}=\binom nk+\binom n{k+1}$; $\sum_k\binom nk=2^n$; $\sum_k(-1)^k\binom nk=0$ for $n\ge1$.

Proof ideas, all by counting:
- symmetry: choosing the $k$ elements in a subset is the same as choosing the $n-k$ left out;
- Pascal: fix one element; a $(k+1)$-subset either contains it ($\binom nk$ ways to finish) or not ($\binom n{k+1}$ ways);
- the sum: adding subsets of every size gives all $2^n$ subsets;
- alternating sum: put $x=-1$, $y=1$ in the binomial theorem.

Pascal's identity builds Pascal's triangle row by row: 1; 1 1; 1 2 1; 1 3 3 1; 1 4 6 4 1; ...

> **Theorem (multinomial).** $`(x_1+\dots+x_r)^n=\displaystyle\sum_{i_1+\dots+i_r=n}\frac{n!}{i_1!\cdots i_r!}\,x_1^{i_1}\cdots x_r^{i_r}`$.

The coefficient is a permutation-with-repetition count: which of the $n$ brackets supply $x_1$, which supply $x_2$, and so on.

> **Example.** The coefficient of $x^2yz$ in $(x+y+z)^4$ is $`\dfrac{4!}{2!\,1!\,1!}=12`$.

## Pigeonhole principle
> **Rule (pigeonhole).** Putting $n+1$ objects into $n$ boxes forces some box to hold at least two.

> **Example.** Among 13 people, two share a birth month. Any 5 numbers from $`\{1,\dots,8\}`$ contain two summing to 9: use the 4 boxes $`\{1,8\},\{2,7\},\{3,6\},\{4,5\}`$.

The art is choosing the boxes so that "two in one box" is exactly what you want to prove.

## Inclusion-exclusion
> **Theorem (inclusion-exclusion).** With $S_r$ the sum of the sizes of all intersections of $r$ of the sets $A_1,\dots,A_n$:
> $|A_1\cup\dots\cup A_n|=S_1-S_2+S_3-\dots+(-1)^{n+1}S_n$.

For three sets: $|A\cup B\cup C|=|A|+|B|+|C|-|A\cap B|-|A\cap C|-|B\cap C|+|A\cap B\cap C|$.

Why: an element lying in exactly $t\ge1$ of the sets is counted $\binom t1-\binom t2+\dots\pm\binom tt$ times, which equals $1$ by the alternating-sum identity.

> **Example.** How many of $1,\dots,60$ are divisible by none of $2,3,5$? Divisible by at least one: $30+20+12-10-6-4+2=44$, so the answer is $60-44=16$.

To count elements with *none* of the properties, subtract the union from the total. Multiples of $d$ up to $N$ number $\lfloor N/d\rfloor$.

> **Mistake.** Stopping after the pairwise terms: the signs must alternate through all intersection levels.

## In one minute
- Sum rule for "or" (disjoint cases), product rule for "and" (independent steps).
- Pick the formula by two questions: does order matter, may elements repeat?
- $n!$, $\frac{n!}{k_1!\cdots k_m!}$, $\frac{n!}{(n-k)!}$, $n^k$, $\binom nk$, $\binom{n+k-1}k$.
- Over-count then divide by how often each object was counted.
- $(x+y)^n=\sum\binom nk x^ky^{n-k}$; symmetry, Pascal, row sum $2^n$, alternating sum $0$.
- Pigeonhole: $n+1$ objects in $n$ boxes; design the boxes.
- Inclusion-exclusion: add singles, subtract pairs, add triples, ...; complement for "none".
