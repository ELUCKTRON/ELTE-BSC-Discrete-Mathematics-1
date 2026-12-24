# 01 - Sets and Logic

> Summary of lecture 01 of Discrete Mathematics 1. Not official material.

## Statements and logical connectives
A proposition is a statement that is either true (T) or false (F). New propositions are built from old ones with connectives, and each connective is fully described by its truth table.

| $A$ | $B$ | $\neg A$ | $A\wedge B$ | $A\vee B$ | $A\to B$ | $A\leftrightarrow B$ |
|---|---|---|---|---|---|---|
| T | T | F | T | T | T | T |
| T | F | F | F | T | F | F |
| F | T | T | F | T | T | F |
| F | F | T | F | F | T | T |

There are three flavours of "or" in everyday speech:
- *inclusive* $A\vee B$: at least one is true;
- *exclusive* $A\oplus B$: exactly one is true;
- *conflicting* $`A\,\|\,B`$: at most one is true (think "do not do both").

> **Definition (implication).** $A\to B$ is false only when $A$ is true and $B$ is false; it says nothing about cause and effect.

So "if $2\cdot 2=5$ then dogs are mammals" is true: a false premise makes any implication true.

> **Rule.** $(A\to B)\leftrightarrow(\neg A\vee B)$, so an implication can always be rewritten with "not" and "or".

> **Mistake.** Reading $A\to B$ as "A causes B", or thinking a false premise makes the implication false.

## Laws of logic
Each law below is a tautology: it is true in every row of its truth table, which is exactly how it is proved.

| Law | Statement |
|---|---|
| idempotence | $A\wedge A\Leftrightarrow A$, $A\vee A\Leftrightarrow A$ |
| associativity | $A\wedge(B\wedge C)\Leftrightarrow(A\wedge B)\wedge C$, same for $\vee$ |
| commutativity | $A\wedge B\Leftrightarrow B\wedge A$, same for $\vee$ |
| distributivity | $A\wedge(B\vee C)\Leftrightarrow(A\wedge B)\vee(A\wedge C)$ and dually |
| absorption | $(A\wedge B)\vee A\Leftrightarrow A$, $(A\vee B)\wedge A\Leftrightarrow A$ |
| De Morgan | $\neg(A\wedge B)\Leftrightarrow\neg A\vee\neg B$, $\neg(A\vee B)\Leftrightarrow\neg A\wedge\neg B$ |
| contrapositive | $(A\to B)\Leftrightarrow(\neg B\to\neg A)$ |
| modus ponens | $((A\to B)\wedge A)\to B$ |
| syllogism | $((A\to B)\wedge(B\to C))\to(A\to C)$ |
| two-way implication | $((A\to B)\wedge(B\to A))\leftrightarrow(A\leftrightarrow B)$ |

> **Example.** Check the contrapositive in the row $`A=`$T, $`B=`$F: $A\to B$ is F, and $\neg B\to\neg A$ is $`\text{T}\to`$F, also F. Both sides agree in all four rows, so the law holds.

## Quantifiers
- $\exists$ means "there is at least one".
- $\forall$ means "for every".

> **Example.** $\exists x\in\mathbb{R}: x^2=5$ is true ($x=\sqrt5$). $\forall x\in\mathbb{R}: x^2\ge 0$ is true. $\forall n\in\mathbb{Z}\ \exists x\in\mathbb{R}: x>n$ is true, since $x=n+1$ works.

The order of quantifiers matters: "$`\exists x\ \forall n: x>n`$" would claim one real number above all integers, which is false.

## Why set theory needs axioms
Informally a set is a collection of objects, its elements. If any property were allowed to define a set, we get Russell's paradox: let $A$ be the set of all sets that do not contain themselves. If $A\in A$, then by its own rule $A\notin A$; if $A\notin A$, then $A$ qualifies, so $A\in A$. Either way we get a contradiction. Axiomatic set theory (Zermelo-Fraenkel) fixes this by allowing only certain ways of building sets.

The undefined basic notions are "set" and "$`x\in A`$" ($x$ is an element of $A$).

> **Definition (extensionality).** Two sets are equal exactly when they have the same elements.

Consequences: order and repetition do not matter, so $`\{a,b\}=\{b,a\}=\{a,a,b\}`$.

## Writing down sets
- **Roster notation:** list elements in braces, e.g. $`\{5, c, \{a,b\}, \emptyset\}`$ (elements may themselves be sets).
- **Set builder notation:** $`\{x\in A : F(x)\}`$ is the set of elements of an existing set $A$ that have property $F$. Restricting to an existing set $A$ is what avoids Russell's paradox.

> **Example.** $`\{x\in\mathbb{N}: 3\le x<10\}=\{3,4,\dots,9\}`$; $`\{n\in\mathbb{Z}:\exists m\in\mathbb{Z}: n=m^2\}`$ is the set of perfect squares.

> **Definition (empty set).** $`\emptyset=\{\}`$ is the set with no elements; it is unique by extensionality.

> **Mistake.** $`\emptyset\neq\{\emptyset\}`$: the first has no elements, the second has one element (the empty set).

A set whose elements are all sets is called a *system of sets*.

## Subsets
> **Definition (subset).** $A\subseteq B$ means $\forall x: x\in A\to x\in B$. If also $A\neq B$, $A$ is a proper subset, $A\subset B$.

Every set is a subset of itself, and $\emptyset$ is a subset of every set (the condition is vacuously true).

> **Property (subset relation).** Reflexive: $A\subseteq A$. Transitive: $A\subseteq B$ and $B\subseteq C$ give $A\subseteq C$. Antisymmetric: $A\subseteq B$ and $B\subseteq A$ give $A=B$.

Antisymmetry is the standard way to prove two sets equal: show each is contained in the other. It follows from the two-way implication law plus extensionality.

## Set operations
> **Definition (union, intersection).** $`A\cup B=\{x: x\in A\vee x\in B\}`$, $`A\cap B=\{x: x\in A\wedge x\in B\}`$.

For a system of sets $\mathcal{A}$: $\bigcup\mathcal{A}$ collects the elements lying in *at least one* member, and $\bigcap\mathcal{A}$ those lying in *every* member.

> **Example.** $`\{a,b,c\}\cup\{b,c,d\}=\{a,b,c,d\}`$ and $`\{a,b,c\}\cap\{b,c,d\}=\{b,c\}`$. With intervals $I_n=[n,n+1]$: $`I_2\cap I_3=\{3\}`$, $I_8\cap I_{11}=\emptyset$, and the intersection of all $I_n$ is empty.

> **Definition (disjoint).** A system of sets is disjoint if the intersection of all its members is empty, and pairwise disjoint if any two members have empty intersection.

> **Example.** $`\{1,2\},\{2,3\},\{1,3\}`$: no element is in all three, so the system is disjoint, but each pair shares an element, so it is not pairwise disjoint.

> **Property (union and intersection).** Both are associative, commutative and idempotent. $A\cup\emptyset=A$, $A\cap\emptyset=\emptyset$. Also $A\subseteq B\iff A\cup B=B\iff A\cap B=A$.

> **Law (distributivity).** $A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$ and $A\cup(B\cap C)=(A\cup B)\cap(A\cup C)$.

**Proof pattern.** Every set law is proved the same way: take an arbitrary $x$, translate "$`x\in`$ left side" into a logical formula using the definitions, apply the matching logic law, and translate back. For example, $\cup$ is commutative because $\vee$ is commutative, and set distributivity comes from logical distributivity.

## Difference, complement, symmetric difference
> **Definition (difference, complement).** $`A\setminus B=\{x\in A: x\notin B\}`$. Inside a universal set $U$, the complement of $A$ is $\overline{A}=U\setminus A$.

> **Rule.** $A\setminus B=A\cap\overline{B}$.

> **Property (complement).** $\overline{\overline{A}}=A$, $\overline{\emptyset}=U$, $\overline{U}=\emptyset$, $A\cap\overline{A}=\emptyset$, $A\cup\overline{A}=U$, and $A\subseteq B\iff\overline{B}\subseteq\overline{A}$.

> **Law (De Morgan for sets).** $\overline{A\cap B}=\overline{A}\cup\overline{B}$ and $\overline{A\cup B}=\overline{A}\cap\overline{B}$.

These come straight from De Morgan's laws for $\wedge,\vee$; the subset rule comes from the contrapositive.

> **Definition (symmetric difference).** $A\triangle B=(A\setminus B)\cup(B\setminus A)$: the elements in exactly one of the two sets.

> **Rule.** $A\triangle B=(A\cup B)\setminus(A\cap B)$.

Proof idea: write both differences with complements, distribute, simplify using $B\cup\overline{B}=U$, and finish with De Morgan.

> **Example.** $`\{1,2,3\}\triangle\{2,3,4\}=\{1,4\}`$, and indeed $`\{1,2,3,4\}\setminus\{2,3\}=\{1,4\}`$.

## Power set
> **Definition (power set).** $2^A$ (or $`\mathcal{P}(A)`$) is the set of all subsets of $A$.

> **Example.** $`2^{\{a,b\}}=\{\emptyset,\{a\},\{b\},\{a,b\}\}`$, and $`2^{\emptyset}=\{\emptyset\}`$ (one element, not empty).

> **Formula.** For finite $A$: $|2^A|=2^{|A|}$, since each element is either in or out of a subset.

## In one minute
- Connectives are defined by truth tables; $A\to B$ is false only for $`\text{T}\to`$F.
- Logic laws (De Morgan, contrapositive, distributivity ...) are tautologies checked by truth tables.
- Order of quantifiers matters.
- Sets are equal iff they have the same elements; order and repetition are irrelevant.
- Prove $A=B$ by showing $A\subseteq B$ and $B\subseteq A$, or by an element-wise chain of logical equivalences.
- Set operations mirror logic: $\cup\leftrightarrow\vee$, $\cap\leftrightarrow\wedge$, complement $\leftrightarrow\neg$.
- $A\setminus B=A\cap\overline B$, $A\triangle B=(A\cup B)\setminus(A\cap B)$, $|2^A|=2^{|A|}$.
- Watch out for $\emptyset$ vs $`\{\emptyset\}`$ and for "disjoint" vs "pairwise disjoint".
