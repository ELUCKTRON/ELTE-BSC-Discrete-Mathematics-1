# 09 - Binomial Theorem and Inclusion-Exclusion

> Summary of exercise sheet 09 of Discrete Mathematics 1. Not official material.

## Binomial theorem

> **Theorem (binomial).** For $n \in \mathbb{N}$: $(u + v)^n = \displaystyle\sum_{k=0}^{n} \binom{n}{k} u^k v^{n-k}$.

Why: in the product of $n$ factors $(u+v)$, a term $u^k v^{n-k}$ arises once for each way to pick the $k$ factors that contribute $u$.

### 1. A specific coefficient or the constant term
1. Write the general term $\binom{n}{k} u^k v^{n-k}$ with the actual $u$ and $v$, including their constants and signs.
2. Collect the power of the variable as a linear expression in $k$.
3. Set it equal to the wanted exponent (0 for the constant term) and solve for $k$; if $k$ is not an integer in $[0, n]$, the coefficient is 0.
4. Substitute $k$ into the numeric part.

> **Example.** Constant term of $\left(x + \frac{1}{x^2}\right)^6$: the general term is $\binom{6}{k} x^k x^{-2(6-k)} = \binom6k x^{3k - 12}$, so $k = 4$ and the term is $\binom64 = 15$.

> **Example.** Coefficient of $x^{11}$ in $(2x^3 - x)^5$: term $\binom5k 2^k x^{3k} (-1)^{5-k} x^{5-k}$, exponent $2k + 5 = 11$, $k = 3$, value $\binom53 \cdot 8 \cdot (-1)^2 = 80$.

> **Mistake.** Forgetting to raise the constant (like the $2$ or the $-1$ above) to the matching power, or dropping the sign of a negative term.

### 2. Inequalities from the expansion
If all terms are nonnegative (e.g. $x \ge 0$), keeping only some of them gives a lower bound.

> **Example.** For $x \ge 0$: $(1 + x)^n = 1 + nx + \binom n2 x^2 + \dots \ge 1 + nx$. The same idea with $u = 7$ and $v = x^3$ bounds $(7 + x^3)^{n}$ by its first two terms.

## Multinomial theorem

> **Theorem (multinomial).** The coefficient of $x_1^{k_1} \cdots x_m^{k_m}$ in $(x_1 + \dots + x_m)^n$ is $\dfrac{n!}{k_1! \cdots k_m!}$ if $k_1 + \dots + k_m = n$, and $0$ otherwise.

> **Example.** In $(x + y + z)^6$ the coefficient of $x^2 y^3 z$ is $`\frac{6!}{2!\,3!\,1!} = 60`$; the coefficient of $x^2 y^3 z^2$ is 0 because the exponents add up to 7.

Always check the exponent sum first.

## Inclusion-exclusion

> **Theorem (inclusion-exclusion).** $|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$. In general, add the sizes of single sets, subtract pairwise intersections, add triple ones, and so on.

### 3. Survey-type questions
Name the sets, plug the given numbers in, and subtract the union from the total to get "none of them".

> **Example.** Among the numbers $1..100$, divisible by 2, 3 or 5: $50 + 33 + 20 - 16 - 10 - 6 + 3 = 74$, so $26$ are divisible by none.

### 4. Arrangements with forbidden adjacencies
Let $A$ = "first pair adjacent", $B$ = "second pair adjacent". Count $|A|$ by gluing the pair (times 2 for its order), $|A \cap B|$ by gluing both. Answer: total $- |A| - |B| + |A \cap B|$.

> **Example.** 6 people in a row, two given pairs must not sit together: $6! - 2 \cdot (2 \cdot 5!) + 2 \cdot 2 \cdot 4! = 720 - 480 + 96 = 336$.

### 5. Distributing distinct objects into distinct boxes
If boxes may stay empty: each object picks a box, $m^n$. If every box must be used (surjections), subtract the distributions missing at least one box.

> **Formula (surjections).** Number of onto maps from an $n$-set to an $m$-set: $\displaystyle\sum_{j=0}^{m} (-1)^j \binom{m}{j} (m - j)^n$.

> **Example.** 4 distinct letters into 3 boxes, none empty: $3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 = 36$.

### 6. Strings avoiding a pattern
Let $A_i$ = "pattern starts at position $i$". Compute the union by inclusion-exclusion, noting which $A_i$ can occur together (overlapping occurrences may be impossible). Alternatively, set up a recursion on the length.

> **Example.** Digit strings of length 3 without the block "42": the block can start at position 1 or 2, each leaving one free digit ($10$ strings each), and both at once is impossible. So $1000 - 20 = 980$.

## Pigeonhole principle

> **Theorem (pigeonhole).** If more than $nk$ objects go into $n$ boxes, some box gets at least $k + 1$ objects.

Method: decide what the *boxes* are (days, possible values, regions), count them, and compare with the number of objects.

> **Example.** Among 13 people two share a birth month (12 boxes). If 25 people each know between 0 and 7 of the others (8 possible values), since $25 > 3 \cdot 8$, some 4 people have the same number of acquaintances.

For geometric versions, cut the region into equal pieces (e.g. a square into small squares): enough points force several into one piece, and a triangle inside a piece has at most half the piece's area.

## Methods
- General term: write $\binom nk u^k v^{n-k}$, solve for the exponent, substitute.
- Drop nonnegative terms: turn an expansion into an inequality.
- Multinomial coefficient: $n!/\prod k_i!$, after checking the exponent sum.
- Inclusion-exclusion with named sets: survey counts and "none of them".
- Glue then subtract: forbidden adjacencies in arrangements.
- Surjection formula: every box used.
- Pattern positions: inclusion-exclusion over where a forbidden block starts.
- Pigeonhole: identify boxes and objects, compare counts.
