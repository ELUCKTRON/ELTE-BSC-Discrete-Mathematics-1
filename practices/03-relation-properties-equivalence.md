# 03 - Relation Properties and Equivalence

> Summary of exercise sheet 03 of Discrete Mathematics 1. Not official material.

## Properties of a relation on one set
A relation $R \subseteq X \times X$ is called homogeneous. The properties the sheet checks:

| Property | Condition |
|---|---|
| reflexive | $x R x$ for all $x$ |
| irreflexive | $x R x$ for no $x$ |
| symmetric | $x R y \Rightarrow y R x$ |
| anti-symmetric | $x R y \land y R x \Rightarrow x = y$ |
| strictly anti-symmetric | $`x R y \Rightarrow \lnot\, y R x`$ |
| transitive | $x R y \land y R z \Rightarrow x R z$ |
| dichotomous | for all $x, y$: $x R y$ or $y R x$ |
| trichotomous | exactly one of $x R y$, $y R x$, $x = y$ |

> **Pitfall.** "Not symmetric" is not the same as "anti-symmetric". A relation can be both (e.g. the identity or $\emptyset$) or neither (e.g. $`\{(1,2),(2,1),(2,3)\}`$).

> **Pitfall.** Transitivity must also be checked when $x = z$: $1R2$ and $2R1$ force $1R1$.

## Exercise types and how to solve them

### 1. Checking properties of a finite relation
1. **Reflexive:** is every diagonal pair $(x,x)$ present?
2. **Symmetric:** for every pair, is its mirror image present?
3. **Anti-symmetric:** are there two different elements related both ways? If yes, it fails.
4. **Transitive:** for every chain $(x,y),(y,z)$ check $(x,z)$. A matrix or a directed drawing helps.

> **Example.** On $`\{1,2,3\}`$, $`\rho = \{(1,1),(2,2),(3,3),(1,2)\}`$ is reflexive, anti-symmetric and transitive but not symmetric. $`\rho' = \{(1,2),(2,1)\}`$ is symmetric but not transitive, because $(1,1)$ is missing.

### 2. Relations described in words or formulas
Translate the condition and test each property; to refute a property give one concrete triple or pair. Also find the domain and range (e.g. "$`ab`$ is odd" on $\mathbb{N}$ relates exactly the odd numbers, so domain = range = odd numbers, and it is symmetric and transitive but not reflexive on $\mathbb{N}$).

### 3. Building examples with prescribed properties
Start from small relations on $`\{1,2,3,4\}`$ and adjust:
- the diagonal $`\{(x,x)\}`$ is reflexive, symmetric, anti-symmetric and transitive at once;
- one off-diagonal pair $(1,2)$ is anti-symmetric but not symmetric;
- a pair in both directions, $(1,2),(2,1)$, is symmetric and not anti-symmetric;
- reflexive and trichotomous together is impossible ($x = x$ and $xRx$ would both hold).

### 4. Short general proofs
- Symmetric and anti-symmetric $\Rightarrow$ only diagonal pairs, hence transitive.
- Nonempty, irreflexive and symmetric $\Rightarrow$ not transitive: from $xRy$ get $yRx$, then transitivity would give $xRx$.
- Intersections keep each property (check the definitions pairwise); unions keep reflexive, irreflexive and symmetric, but can break anti-symmetry and transitivity.

## Equivalence relations and partitions

> **Definition.** An equivalence relation is reflexive, symmetric and transitive. The class of $x$ is $`[x] = \{y : y \sim x\}`$.

> **Definition.** A partition of $X$ is a set of nonempty, pairwise disjoint subsets of $X$ whose union is $X$.

> **Theorem.** Equivalence relations on $X$ and partitions of $X$ correspond one to one: the classes form a partition $`X/\!\sim`$, and "being in the same block" is an equivalence relation.

### 5. Finite relation to partition
1. Check the three properties.
2. Pick an element not yet covered, collect everything related to it: that is a class.
3. Repeat until every element is used.

> **Example.** On $`\{1,\dots,5\}`$, the relation containing the diagonal plus $(1,4),(4,1),(2,5),(5,2)$ gives the partition $`\{\{1,4\},\{2,5\},\{3\}\}`$.

### 6. Partition to relation
For each block $B$ include all pairs $B \times B$. A block with $k$ elements contributes $k^2$ pairs.

> **Example.** Blocks $`\{p,q\}`$, $`\{r\}`$ give $`\{(p,p),(p,q),(q,p),(q,q),(r,r)\}`$.

### 7. Infinite equivalence relations
Prove the three properties from the formula, then describe the classes by an invariant: two elements are related exactly when some quantity agrees.

> **Example.** $m \sim n \iff 3 \mid m - n$ on $\mathbb{Z}$. Classes: the three remainder classes $3\mathbb{Z}$, $3\mathbb{Z}+1$, $3\mathbb{Z}+2$.

Other invariants: parity ($m+n$ even, or $x^2+y^2$ even), $a + \mathbb{Q}$ for "difference rational", lines $x+y=c$ for "same coordinate sum", hyperbolas $xy = c$ (and the union of the axes for $c = 0$) for "same product".

### 8. Counting relations with a property on an $n$-set
Count independent choices for diagonal pairs and for each unordered pair $`\{x,y\}`$, $x \neq y$:

| Property | Count |
|---|---|
| reflexive, or irreflexive | $2^{n^2-n}$ |
| symmetric | $2^{n(n+1)/2}$ |
| anti-symmetric | $2^n \cdot 3^{n(n-1)/2}$ |
| strictly anti-symmetric | $3^{n(n-1)/2}$ |
| dichotomous | $3^{n(n-1)/2}$ |
| trichotomous | $2^{n(n-1)/2}$ |

Reason for anti-symmetric: each diagonal pair is free (2 ways); each unordered pair allows none, one direction, or the other (3 ways).

## Methods
- Property checklist: diagonal, mirror pairs, two-way pairs, chains.
- Single counterexample: one pair or triple refutes a property.
- Small building blocks: diagonal, one-way pair, two-way pair to construct examples.
- Grow classes: pick an uncovered element and collect its related elements.
- Blocks to pairs: union of $B \times B$ over the blocks.
- Invariant description: classes of infinite equivalences via remainder, parity, sum or product.
- Choice counting: diagonal pairs and unordered pairs as independent decisions.
