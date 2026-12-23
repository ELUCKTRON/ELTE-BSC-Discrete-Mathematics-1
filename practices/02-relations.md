# 02 - Relations

> Summary of exercise sheet 02 of Discrete Mathematics 1. Not official material.

## Basic notions

> **Definition.** A binary relation from $X$ to $Y$ is any subset $R \subseteq X \times Y$. We write $`x\,R\,y`$ for $(x,y) \in R$.

> **Definition.** $\mathop{\mathrm{dmn}}(R)$ = first coordinates that occur, $\mathop{\mathrm{rng}}(R)$ = second coordinates that occur, $`R^{-1} = \{(y,x) : (x,y) \in R\}`$.

> **Definition.** Image $R(A)$: everything some element of $A$ is related to. Inverse image $R^{-1}(A)$: everything that is related to some element of $A$. Restriction $`R|_A`$: keep only pairs whose first coordinate lies in $A$.

> **Definition.** $S$ is an extension of $R$ (and $R$ a restriction of $S$) when $R \subseteq S$.

> **Definition.** Composition: $`S \circ R = \{(x,z) : \exists y\ (x,y) \in R \land (y,z) \in S\}`$. Read right to left: **first $R$, then $S$**.

The ordered pair can itself be built from sets as $`(x,y) = \{\{x\},\{x,y\}\}`$; the point is that $(x,y) = (u,v)$ exactly when $x = u$ and $y = v$.

## Exercise types and how to solve them

### 1. Finite relations: diagram, domain, range, restriction, extension
Draw $X$ on the left, $Y$ on the right, and an arrow for each pair. Then:
- domain = left points with at least one outgoing arrow; range = right points with an incoming arrow;
- restriction to $S$ = arrows that start in $S$;
- to test whether $\rho'$ extends $\rho$, check that *every* pair of $\rho$ is in $\rho'$ (one missing pair is enough to say no). Note $B \times A$ is not an extension of a relation inside $A \times B$ (pairs are reversed).

> **Example.** $`\rho = \{(1,p),(1,q),(3,q)\}`$ on $`\{1,2,3\} \times \{p,q,r\}`$: $`\mathop{\mathrm{dmn}} = \{1,3\}`$, $`\mathop{\mathrm{rng}} = \{p,q\}`$, $`\rho(\{1,2\}) = \{p,q\}`$, $`\rho^{-1}(\{q\}) = \{1,3\}`$, $`\rho|_{\{3\}} = \{(3,q)\}`$.

### 2. Relations given by a formula
For $`\rho = \{(a,b) : \text{condition}\}`$:
1. Domain: for which $a$ does some $b$ in the allowed set satisfy the condition?
2. Range: same question for $b$.
3. Image of a set: substitute each $a$ and solve for $b$, keeping only allowed values.
4. Inverse image: substitute each $b$ and solve for $a$.

> **Example.** $`\rho = \{(a,b) \in \mathbb{Z}^2 : a = 3b\}`$. Domain = multiples of 3, range = $\mathbb{Z}$, $`\rho(\{1,\dots,9\}) = \{1,2,3\}`$ (only $a = 3,6,9$ work), $`\rho^{-1}(\{2\}) = \{6\}`$.

With real equations such as $y^2 = 2 - x - x^2$, the image of $`\{x_0\}`$ has 0, 1 or 2 elements depending on whether the right side is negative, zero or positive. Questions like "for which $A$ is $R(A)$ a single point" reduce to finding where the right side is zero or where the two roots $\pm y$ coincide.

### 3. Composition of finite relations
Method: for every pair $(x,y) \in R$, look up all pairs $(y,z) \in S$ starting at the same middle element, and record $(x,z)$.

> **Example.** $`R = \{(1,a),(2,b),(3,c)\}`$, $`S = \{(a,x),(a,y),(b,y)\}`$. Then $`S \circ R = \{(1,x),(1,y),(2,y)\}`$; $3$ disappears because $c$ has no arrow in $S$.

Drawing three columns ($X$, $Y$, $Z$) and following two-step paths is the fastest check.

> **Warning.** Composition is not commutative. With $`R = \{(1,2)\}`$ and $`S = \{(2,3)\}`$ we get $`S \circ R = \{(1,3)\}`$ but $R \circ S = \emptyset$.

### 4. Composition of relations given by formulas
1. Write $R$ as $y = f(x)$ (or the general condition) and $S$ as $z = g(y)$.
2. $(x,z) \in S \circ R$ iff some $y$ satisfies both conditions; eliminate $y$.
3. Watch the domain: a middle value must actually exist (square roots, divisions, integers).

> **Example.** $R: y = x + 1$, $S: z = 2y$ on $\mathbb{R}$. Then $`S \circ R = \{(x,z) : z = 2x + 2\}`$ and $`R \circ S = \{(x,z) : z = 2x + 1\}`$.

On $\mathbb{N}$, shifts like $y = x - 3$ only exist for $x \ge 3$, so compositions such as $R^{-1} \circ R$ and $R \circ R^{-1}$ can differ (one is the identity on all of $\mathbb{N}$, the other only on the part of $\mathbb{N}$ that is hit).

> **Rule.** $(S \circ R)^{-1} = R^{-1} \circ S^{-1}$ and composition is associative, so powers $R^n = R \circ \dots \circ R$ make sense.

### 5. Short proofs and counting
- $f = f^{-1} \iff f \subseteq f^{-1}$: one direction is trivial; for the other, apply inverse to both sides of $f \subseteq f^{-1}$ to get $f^{-1} \subseteq f$.
- Number of relations from an $m$-set to an $n$-set: each of the $mn$ pairs is in or out, so $2^{mn}$.

> **Formula.** $`|\{R : R \subseteq A \times B\}| = 2^{|A|\cdot|B|}`$.

## Methods
- Arrow diagram: read off domain, range, images and restrictions visually.
- Extension test: every pair of the smaller relation must appear in the larger one.
- Substitute and solve: images and inverse images of formula relations.
- Middle-element matching: compose finite relations by joining pairs through a shared middle element.
- Eliminate the middle variable: compose formula relations, then check that a middle value exists.
- Counterexample with one-pair relations: shows composition is not commutative.
- In-or-out counting: $2^{mn}$ relations between finite sets.
