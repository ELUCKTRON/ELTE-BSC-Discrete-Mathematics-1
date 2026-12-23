# 09 - Binomial Theorem and Inclusion-Exclusion

> Summary of lecture 09 of Discrete Mathematics 1. Not official material.

## Warm-up: combinations with repetition
One kind of selection is still open from combinatorics: the order is irrelevant, but an element may be picked several times.

> **Formula (combination with repetition).** The number of ways to pick $k$ elements from an $n$-element set, order irrelevant, repeats allowed, is $\binom{n+k-1}{k}$.

Why: encode a selection as a 0-1 string. Write one 1 for every copy of the first element, then a 0 as a separator, then the 1s of the second element, and so on. The string has $k$ ones and $n-1$ zeros, so length $n+k-1$, and every such string is exactly one selection. Choosing where the $k$ ones go fixes the string.

> **Example.** $`A=\{a,b,c,d\}`$, $k=8$. The selection "3 a, 1 b, 2 c, 2 d" becomes $`111\,0\,1\,0\,11\,0\,11`$; "5 a, 0 b, 0 c, 3 d" becomes $`11111\,0\,0\,0\,111`$. In total there are $\binom{11}{8}=165$ selections.

## Binomial coefficients
> **Definition (binomial coefficient).** For $0\le k\le n$, $`\binom nk=\dfrac{n!}{k!\,(n-k)!}`$ is the number of $k$-element subsets of an $n$-element set. For $k<0$ or $k>n$ set $\binom nk=0$.

Small values worth knowing: $\binom n0=\binom nn=1$, $\binom n1=n$, $\binom n2=\frac{n(n-1)}2$.

> **Property (symmetry).** $\binom nk=\binom n{n-k}$, because picking the members of a subset is the same as picking the elements left out.

> **Property (Pascal's rule).** $\binom{n}{k}=\binom{n-1}{k-1}+\binom{n-1}{k}$ for $1\le k\le n-1$.

Why: fix one element $z$. A $k$-subset either contains $z$ (choose the other $k-1$ from $n-1$) or does not (choose all $k$ from the other $n-1$).

Pascal's rule builds **Pascal's triangle**: row $n$ lists $\binom n0,\dots,\binom nn$, every inner entry is the sum of the two above it.

| $n$ | row |
|---|---|
| 0 | 1 |
| 1 | 1 1 |
| 2 | 1 2 1 |
| 3 | 1 3 3 1 |
| 4 | 1 4 6 4 1 |
| 5 | 1 5 10 10 5 1 |

> **Property (more identities).** Absorption $k\binom nk=n\binom{n-1}{k-1}$; Vandermonde $\binom{m+n}{k}=\sum_{i}\binom mi\binom n{k-i}$; hockey stick $\sum_{i=k}^{n}\binom ik=\binom{n+1}{k+1}$.

Proof ideas, again by double counting:
- absorption: choose a committee of $k$ and its chair; either committee first then chair ($\binom nk\cdot k$), or chair first then the other $k-1$ members ($n\binom{n-1}{k-1}$);
- Vandermonde: a $k$-subset of $m$ women and $n$ men has some $i$ women and $k-i$ men;
- hockey stick: sort the $(k+1)$-subsets of $`\{1,\dots,n+1\}`$ by their largest element $i+1$; the remaining $k$ come from $`\{1,\dots,i\}`$.

## The binomial theorem
> **Theorem (binomial).** For any numbers $x,y$ and $n\ge0$: $(x+y)^n=\displaystyle\sum_{k=0}^{n}\binom nk x^{n-k}y^{k}$.

Proof idea (the one shown on the board): write $(x+y)^n$ as $n$ brackets multiplied together. Multiplying out means taking either $x$ or $y$ from every bracket and summing all these products. A product equals $x^{n-k}y^k$ exactly when $y$ was taken from $k$ of the $n$ brackets, and those $k$ brackets can be chosen in $\binom nk$ ways. So $\binom nk$ is the coefficient.

> **Example.** $(x+y)^2=xx+xy+yx+yy=x^2+2xy+y^2$: the two mixed products $xy$ and $yx$ merge. For $n=3$ the term $xy^2$ arises as $xyy$, $yxy$, $yyx$, i.e. $\binom32=3$ times, giving $(x+y)^3=x^3+3x^2y+3xy^2+y^3$.

An alternative proof is induction on $n$: multiply $(x+y)^n$ by $(x+y)$, collect the two contributions to $x^{n+1-k}y^k$, and they add up by Pascal's rule.

> **Example.** Coefficient of $x^3$ in $(2x-1)^5$: take $k=2$ factors $-1$ and three factors $2x$, so $\binom52\cdot2^3\cdot(-1)^2=80$.

> **Mistake.** Dropping the constants: in $(2x-1)^5$ the coefficient is not just $\binom53$; the powers of $2$ and of $-1$ belong to it, and the sign alternates.

## Consequences of the theorem
Plugging in special values gives identities for free.

> **Formula (row sums).** $x=y=1$: $\sum_{k=0}^n\binom nk=2^n$. $x=1,y=-1$: $\sum_{k=0}^n(-1)^k\binom nk=0$ for $n\ge1$.

The first says all subsets of an $n$-set number $2^n$. The second says an $n$-set ($n\ge1$) has as many even-size subsets as odd-size ones, namely $2^{n-1}$ each.

> **Example.** $\sum_k\binom nk2^k=(1+2)^n=3^n$; this also counts ways to colour $n$ objects with three colours, choosing first which $k$ are not red.

Deriving $(1+x)^n=\sum\binom nk x^k$ and setting $x=1$ gives $\sum_k k\binom nk=n2^{n-1}$ (the total size of all subsets).

## Inclusion-exclusion
Adding the sizes of overlapping sets counts shared elements too often; inclusion-exclusion corrects this.

> **Rule (two sets).** $|A\cup B|=|A|+|B|-|A\cap B|$.

> **Example.** 30 students take algebra, 25 take physics, 10 take both: $30+25-10=45$ take at least one.

> **Rule (three sets).** $|A\cup B\cup C|=|A|+|B|+|C|-|A\cap B|-|A\cap C|-|B\cap C|+|A\cap B\cap C|$.

Why: an element in all three sets is added 3 times, removed 3 times, so the triple term puts it back once.

> **Theorem (inclusion-exclusion).** For finite sets $A_1,\dots,A_n$, the size of the union is the alternating sum over all nonempty index sets $I$ (formula below).

```math
\Big|\bigcup_{i=1}^{n}A_i\Big|=\sum_{\emptyset\ne I\subseteq\{1,\dots,n\}}(-1)^{|I|+1}\Big|\bigcap_{i\in I}A_i\Big|
```

Why: an element lying in exactly $t\ge1$ of the sets is counted $\binom t1-\binom t2+\dots\pm\binom tt=1-(1-1)^t=1$ times, by the alternating row sum above. So the binomial theorem is what makes the formula work.

> **Formula (complement form).** The elements of a universe $U$ lying in none of the $A_i$ number (empty $I$ contributes $|U|$):

```math
|U|-\Big|\bigcup_{i}A_i\Big|=\sum_{I\subseteq\{1,\dots,n\}}(-1)^{|I|}\Big|\bigcap_{i\in I}A_i\Big|
```

## Worked applications
> **Example (divisibility).** How many of $1,\dots,1000$ are divisible by none of $3,5,7$? Multiples of $d$ up to $N$: $\lfloor N/d\rfloor$. Singles $333+200+142=675$, pairs $66+47+28=141$, triple $\lfloor1000/105\rfloor=9$. At least one: $675-141+9=543$, so none: $1000-543=457$.

An intersection of "divisible by $a$" and "divisible by $b$" is "divisible by $\mathop{\mathrm{lcm}}(a,b)$", which is $ab$ for coprime $a,b$.

> **Definition (derangement).** A permutation of $`\{1,\dots,n\}`$ with no fixed point ($\pi(i)\ne i$ for all $i$). Their number is written $D_n$.

> **Formula (derangements).** $D_n=\displaystyle\sum_{k=0}^n(-1)^k\binom nk(n-k)!=n!\sum_{k=0}^n\frac{(-1)^k}{k!}$.

Why: let $A_i$ be the permutations fixing $i$. Fixing a chosen set of $k$ points leaves $(n-k)!$ permutations, and there are $\binom nk$ such sets; apply the complement form.

> **Example.** Four letters put into four addressed envelopes so that none is right: $D_4=24-24+12-4+1=9$. Values: $D_1=0$, $D_2=1$, $D_3=2$, $D_4=9$, $D_5=44$. Since the sum approaches $e^{-1}$, roughly $`37\%`$ of all permutations are derangements.

> **Formula (surjections).** The number of onto maps from an $n$-set to a $k$-set is $\displaystyle\sum_{i=0}^{k}(-1)^i\binom ki(k-i)^n$.

Why: $A_i$ = maps that miss the $i$-th target; a map missing $i$ given targets is any map into the other $k-i$.

> **Example.** Onto maps from 4 elements to 3: $3^4-3\cdot2^4+3\cdot1^4-0=81-48+3=36$.

> **Mistake.** Stopping after the pair terms, or forgetting to subtract from the total when the question asks for "none of" the properties.

## In one minute
- Repetition allowed, order irrelevant: $\binom{n+k-1}{k}$ via a 0-1 string with $k$ ones and $n-1$ separators.
- $\binom nk$ counts $k$-subsets; symmetry, Pascal's rule, absorption, Vandermonde all follow by double counting.
- $(x+y)^n=\sum\binom nk x^{n-k}y^k$: pick $y$ from $k$ of the $n$ brackets.
- Coefficients include the constants and signs inside the brackets.
- Special values: row sum $2^n$, alternating sum $0$.
- Inclusion-exclusion: add singles, subtract pairs, add triples, ...; complement for "none".
- Classic uses: divisibility counts, derangements $D_n=n!\sum(-1)^k/k!$, surjections.
