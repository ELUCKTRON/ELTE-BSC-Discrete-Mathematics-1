# 04 - Partial Orders and Functions

> Summary of exercise sheet 04 of Discrete Mathematics 1. Not official material.

## Partial orders

> **Definition.** A partial order $\preceq$ on $X$ is reflexive, anti-symmetric and transitive; $(X, \preceq)$ is then a poset. If additionally any two elements are comparable, it is a total order.

> **Definition.** In a poset, $x$ is **greatest** if everything is $\preceq x$, **maximal** if nothing different lies above $x$. Least and minimal are the mirror notions. $x$ is an **immediate predecessor** of $y$ if $x \prec y$ with nothing strictly in between.

> **Note.** Greatest implies maximal, not conversely. A greatest element is unique; there can be several maximal ones. In a total order the two notions coincide.

### 1. Proving that a relation is a partial order
Check the three properties straight from the definition. Typical tools:
- divisibility: $a \mid a$; $a \mid b \land b \mid a \Rightarrow a = b$ for positive integers; $a \mid b \mid c \Rightarrow a \mid c$;
- "$`n \preceq m \iff \exists k \in \mathbb{N}: n + k = m`$": use $k = 0$, then add the two witnesses for transitivity, and $k_1 + k_2 = 0$ forces both zero;
- componentwise order on pairs: each property holds coordinate by coordinate.

### 2. Deciding whether something is a partial order
Usually anti-symmetry is what fails: two different objects with the same "size" are related both ways.

> **Example.** $a R b \iff |a| \le |b|$ on $\mathbb{Z}$ is reflexive and transitive, but $1 R (-1)$ and $(-1) R 1$ with $1 \neq -1$, so it is not a partial order. Comparing polynomials by degree, or vectors by length, fails the same way.

### 3. Hasse diagram
1. List all related pairs.
2. Keep only immediate predecessor pairs (remove those implied by transitivity and the loops).
3. Draw smaller elements lower and join each immediate predecessor pair by a line.

> **Example.** Divisibility on $`\{2,4,5,10,20\}`$: lines $2\text{-}4$, $2\text{-}10$, $5\text{-}10$, $4\text{-}20$, $10\text{-}20$. Minimal elements: $2$ and $5$ (no least element). Greatest element: $20$.

### 4. Is it a total order?
Check that it is a partial order and then that every pair is comparable. A finite total order's Hasse diagram is a single vertical chain. Missing a diagonal pair already rules it out (not reflexive).

### 5. Examples of posets with special behaviour
- no maximal and no minimal element: $(\mathbb{Z}, \le)$;
- maximal but no greatest: two incomparable elements, e.g. $`\{a,b\}`$ with only the diagonal;
- every finite nonempty poset has a maximal element (walk upward; it must stop).

The inverse of a partial order is again a partial order (each property is symmetric in its definition).

## Functions

> **Definition.** A relation $f \subseteq X \times Y$ is a function if each $x$ has at most one partner: $(x,y),(x,y') \in f \Rightarrow y = y'$. Write $f: X \to Y$ when moreover $\mathop{\mathrm{dmn}}(f) = X$.

> **Definition.** $f$ is **injective** if $f(x_1) = f(x_2) \Rightarrow x_1 = x_2$, **surjective** if $\mathop{\mathrm{rng}}(f) = Y$, **bijective** if both.

> **Theorem.** $f^{-1}$ is a function if and only if $f$ is injective.

### 6. Is a finite relation a function? Which properties?
1. Function: no first coordinate appears twice.
2. Domain and range: read off the coordinates.
3. Injective: no second coordinate appears twice.
4. Surjective: every element of the target set appears as a second coordinate.

> **Example.** $`f = \{(1,x),(2,x),(3,z)\} \subseteq \{1,2,3,4\} \times \{x,y,z\}`$ is a function with domain $`\{1,2,3\}`$ and range $`\{x,z\}`$; not injective ($1,2 \mapsto x$), not surjective ($y$ is missed).

### 7. Relations given by an equation
Fix $x$ and ask how many $y$ satisfy the equation in the given sets.
- $y^2 = x$ on $\mathbb{R}$: $x = 4$ gives $y = \pm 2$, not a function.
- The same equation restricted to $y \ge 0$ becomes a function.
- Divisibility, "difference divisible by 7", "$`|x-y| \le 3`$" relate one $x$ to many $y$: not functions.
- If for some $x$ the equation holds for **all** $y$ (e.g. $y(1-x^2) = x - 1$ at $x = 1$), it is not a function; removing such points can fix it.

> **Pitfall.** Changing the underlying sets changes the answer: $x^2 = y^2$ is a function on $\mathbb{N}$ (it is the identity) but not on $\mathbb{Z}$.

### 8. Proving bijectivity and finding the inverse
1. Injective: assume $f(x_1) = f(x_2)$ and derive $x_1 = x_2$.
2. Surjective: for an arbitrary $y$ solve $f(x) = y$ and check $x$ lies in the domain.
3. The solved formula is the inverse.

> **Example.** $f(x) = 5x + 2$ on $\mathbb{R}$: $5x_1 + 2 = 5x_2 + 2 \Rightarrow x_1 = x_2$; for any $y$ take $x = (y-2)/5$. So $f^{-1}(y) = (y-2)/5$.

To show a function is **not** injective or surjective, give two inputs with equal outputs, and a target value never reached. E.g. $g(x) = x^2$: $g(1) = g(-1)$ and $-1$ is never hit.

## Methods
- Three-property check: reflexive, anti-symmetric, transitive from the definition.
- Same-size counterexample: two different objects related both ways break anti-symmetry.
- Hasse reduction: keep only immediate predecessor pairs, smaller below.
- Comparability check: a total order needs every pair comparable.
- Coordinate scan: repeated first coordinates (not a function), repeated second coordinates (not injective), missed targets (not surjective).
- Fix $x$, count $y$: decide whether an equation defines a function.
- Solve $f(x) = y$: proves surjectivity and gives the inverse.
