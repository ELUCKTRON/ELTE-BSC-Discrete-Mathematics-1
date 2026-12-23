# 02 - Relations

> Summary of lecture 02 of Discrete Mathematics 1. Not official material.

## Ordered pairs and Cartesian product
A set ignores order, but a relation needs to know which element comes first. Ordered pairs are therefore built from sets in a way that remembers order.

> **Definition (ordered pair).** $`(x,y)=\{\{x\},\{x,y\}\}`$. Its key property: $(x,y)=(v,w)$ exactly when $x=v$ and $y=w$.

> **Definition (Cartesian product).** $`X\times Y=\{(x,y): x\in X,\ y\in Y\}`$.

## Binary relations
> **Definition (relation).** A relation from $X$ to $Y$ is any subset $R\subseteq X\times Y$. If $X=Y$ it is a (homogeneous) relation on $X$. We write $`x\,R\,y`$ for $(x,y)\in R$.

Typical relations: $=$, $<$, $\le$, $\subseteq$, divisibility $a\mid b$ (there is an integer $c$ with $b=ac$), the identity $`I_X=\{(x,x):x\in X\}`$, and the graph $`\{(x,f(x))\}`$ of any function. A relation can be thought of as a "multi-valued function". Both $\emptyset$ and $X\times Y$ itself are relations too.

> **Definition (domain, range).** $\mathrm{dmn}(R)$ = all first coordinates that occur, $\mathrm{rng}(R)$ = all second coordinates that occur.

> **Example.** $`R=\{(x,1/x^2):x\in\mathbb{R}, x\ne0\}`$ has domain $`\mathbb{R}\setminus\{0\}`$ and range $(0,\infty)$; its inverse swaps the two.

## Building new relations
> **Definition (restriction, extension).** If $S\subseteq R$, then $S$ is a restriction of $R$ and $R$ an extension of $S$. The restriction to a set $A$ is $`R|_A=\{(x,y)\in R: x\in A\}`$.

> **Definition (inverse).** $`R^{-1}=\{(y,x):(x,y)\in R\}`$: reverse every pair.

> **Definition (image, preimage).** $`R(A)=\{y:\exists x\in A,\ (x,y)\in R\}`$. The preimage of $B$ is $R^{-1}(B)$.

> **Example.** For $`R=\{(x^2,x):x\in\mathbb{R}\}`$ (pairs "square, root"): $`R(9)=\{-3,3\}`$, and $`R^{-1}(\{2,5\})=\{4,25\}`$.

> **Definition (composition).** $`R\circ S=\{(x,z):\exists y: (x,y)\in S \text{ and } (y,z)\in R\}`$. Read right to left: first $S$, then $R$.

> **Example.** With $S$: $x\mapsto\log x$ and $R$: $y\mapsto\sin y$, the composition $R\circ S$ relates $x$ to $\sin(\log x)$.

> **Rule (composition).** $R\circ(S\circ T)=(R\circ S)\circ T$ and $(R\circ S)^{-1}=S^{-1}\circ R^{-1}$.

The inverse reverses the order, like taking off socks and shoes: the last step is undone first.

> **Mistake.** Applying the left relation first in $R\circ S$. The right-hand one acts first.

## Properties of relations on one set
Let $R$ be a relation on $X$.

| Property | Condition (for all $x,y,z\in X$) | Example |
|---|---|---|
| reflexive | $`x\,R\,x`$ | $=$, $\le$, $\mid$ |
| irreflexive | never $`x\,R\,x`$ | $<$ |
| symmetric | $`x\,R\,y\Rightarrow y\,R\,x`$ | $=$, $\lvert x-y\rvert<1$ |
| antisymmetric | $`x\,R\,y\wedge y\,R\,x\Rightarrow x=y`$ | $\le$, $\subseteq$ |
| strictly antisymmetric | $`x\,R\,y\Rightarrow`$ not $`y\,R\,x`$ | $<$ |
| transitive | $`x\,R\,y\wedge y\,R\,z\Rightarrow x\,R\,z`$ | $=$, $<$, $\mid$ |
| trichotomous | exactly one of $x=y$, $`x\,R\,y`$, $`y\,R\,x`$ | $<$ |
| dichotomous | at least one of $`x\,R\,y`$, $`y\,R\,x`$ | $\le$ |

Reflexivity, trichotomy and dichotomy depend on the underlying set: the identity on $\mathbb{R}$ is reflexive on $\mathbb{R}$, but not when viewed as a relation on $\mathbb{C}$.

> **Example.** On $`X=\{a,b,c\}`$ let $`R=\{(a,a),(a,b),(b,c),(c,a)\}`$. Not transitive ($`a\,R\,b`$, $`b\,R\,c`$, but not $`a\,R\,c`$); not symmetric; antisymmetric (no two different elements are related both ways); not strictly antisymmetric ($`a\,R\,a`$); neither reflexive ($b$ not related to $b$) nor irreflexive ($`a\,R\,a`$); not dichotomous ($b,b$ fails).

> **Tip.** To check an implication-type property, only test the pairs where the premise holds: when the premise is false the implication is automatically true.

> **Mistake.** "Not symmetric" does not mean "antisymmetric", and "not reflexive" does not mean "irreflexive". A relation can have neither or both.

## Equivalence relations and partitions
> **Definition (equivalence relation).** Reflexive, symmetric and transitive. The class of $x$ is $`[x]=\{y\in X: y\sim x\}`$.

Examples: equality; $x\sim y$ iff $5\mid x-y$ on $\mathbb{Z}$ (five classes, by remainder); parallelism of lines in a plane.

> **Definition (partition).** A system $\mathcal{P}$ of subsets of $X\neq\emptyset$ whose members are nonempty, pairwise disjoint and have union $X$. Its members are called blocks or cells.

> **Theorem (equivalences = partitions).** The classes of an equivalence relation form a partition $`X/\!\sim`$. Conversely "being in the same block" is an equivalence relation whose classes are the blocks. So equivalences and partitions on $X$ correspond one to one.

Why: reflexivity puts each $x$ into its own class (nonempty, covering $X$); symmetry and transitivity show two classes that share one element must coincide.

> **Example.** $x\sim y$ iff $|x|=|y|$ on $\mathbb{R}$ gives the blocks $`\{x,-x\}`$ (and $`\{0\}`$). Parallel lines give "directions"; congruent segments give "length".

## Partial orders
> **Definition (partial order).** Reflexive, antisymmetric and transitive. A *total order* is additionally dichotomous: any two elements are comparable.

> **Example.** $\le$ on $\mathbb{R}$ is a total order. $\subseteq$ on $`\mathcal{P}(\{a,b,c\})`$ and $\mid$ on $\mathbb{N}$ are partial orders only: $`\{a\}`$ and $`\{b,c\}`$ are incomparable, as are $4$ and $5$.

> **Definition (strict partial order).** Irreflexive and transitive; if also trichotomous it is a strict order. Examples: $<$ on $\mathbb{R}$ (strict order), $\subset$ on a power set (strict partial order only).

**Hasse diagram.** $x$ is an immediate predecessor of $y$ if $x\preceq y$, $x\neq y$ and nothing lies strictly in between. Draw a dot per element and a line from $x$ up to $y$ for each immediate predecessor pair; everything else follows by transitivity.

> **Definition (special elements).** In $(X;\preceq)$: least element is below everything, greatest is above everything; minimal means nothing different is below it, maximal means nothing different is above it.

> **Example.** $`\{1,\dots,8\}`$ with divisibility: least element $1$ (also the only minimal one), no greatest element, maximal elements $5,6,7,8$.

> **Mistake.** Minimal is not the same as least: a least element must be comparable with everything, a minimal one only needs nothing smaller.

## Functions
> **Definition (function).** A relation $f$ where every $x$ has at most one partner: $(x,y),(x,y')\in f\Rightarrow y=y'$. Write $f(x)=y$. $f:X\to Y$ means additionally $\mathrm{dmn}(f)=X$.

> **Example.** $`f=\{(x,x^2)\}`$ is a function, but $f^{-1}$ is not, since both $(4,2)$ and $(4,-2)$ are in it. For $f(x)=\sqrt{x}$, writing $f:\mathbb{R}\to\mathbb{R}$ is wrong (negative inputs have no value), but $`f:\mathbb{R}^+_0\to\mathbb{R}`$ is fine.

> **Definition (injective, surjective, bijective).** Injective: $f(x_1)=f(x_2)\Rightarrow x_1=x_2$. Surjective: $\mathrm{rng}(f)=Y$. Bijective: both. A bijection $X\to X$ is a permutation of $X$.

> **Example.** $x\mapsto x^2$ is neither on $\mathbb{R}\to\mathbb{R}$; surjective onto $`\mathbb{R}^+_0`$; bijective as $`\mathbb{R}^+_0\to\mathbb{R}^+_0`$. $x\mapsto x^3$ is a permutation of $\mathbb{R}$. $`\{1,\dots,n\}`$ has $n!$ permutations.

Surjectivity depends on the chosen target set $Y$; $f$ is injective exactly when $f^{-1}$ is a function.

> **Theorem (composition of functions).** If $f,g$ are functions, so is $g\circ f$. Composition preserves injectivity and (for $f:X\to Y$, $g:Y\to Z$) surjectivity.

## Operations
> **Definition (operation).** A binary operation on $X$ is a function $X\times X\to X$; a unary one is $X\to X$. It is associative if $`(a*b)*c=a*(b*c)`$ and commutative if $`a*b=b*a`$.

Division is not an operation on $\mathbb{R}$ (fails at $0$) but is one on $`\mathbb{R}\setminus\{0\}`$. Composition of functions is associative but not commutative: for $f(x)=x+1$, $g(x)=x^2$ we get $f(g(x))=x^2+1\neq(x+1)^2=g(f(x))$. Operations on functions act pointwise: $(f+g)(x)=f(x)+g(x)$.

> **Definition (operation-preserving map).** $`f:(X,*)\to(Y,\circ)`$ with $`f(x_1*x_2)=f(x_1)\circ f(x_2)`$.

> **Example.** $x\mapsto a^x$ turns addition into multiplication: $a^{x_1+x_2}=a^{x_1}a^{x_2}$.

## In one minute
- A relation is a subset of $X\times Y$; functions are relations with at most one output per input.
- Inverse swaps pairs; composition $R\circ S$ applies $S$ first; $(R\circ S)^{-1}=S^{-1}\circ R^{-1}$.
- Know the eight properties and test them pair by pair; "not symmetric" is not "antisymmetric".
- Equivalence = reflexive + symmetric + transitive; its classes form a partition, and every partition comes from one.
- Partial order = reflexive + antisymmetric + transitive; total if all pairs are comparable; draw it as a Hasse diagram.
- Least/greatest vs. minimal/maximal: the first pair must compare with every element.
- Injective, surjective, bijective; surjectivity depends on the target set.
