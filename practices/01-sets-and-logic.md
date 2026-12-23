# 01 - Sets and Logic

> Summary of exercise sheet 01 of Discrete Mathematics 1. Not official material.

## Basic notions used on the sheet

> **Definition.** $A \subseteq B$ means $`\forall x\,(x \in A \Rightarrow x \in B)`$; a proper subset $A \subsetneq B$ also needs $A \neq B$.

> **Definition.** For a system of sets $\mathcal{A}$ (a set whose elements are sets): $\bigcup \mathcal{A}$ collects everything that lies in *at least one* member, $\bigcap \mathcal{A}$ keeps only what lies in *every* member.

> **Definition.** $`A \setminus B = \{x \in A : x \notin B\}`$, $\overline{A} = U \setminus A$, $A \triangle B = (A \setminus B) \cup (B \setminus A)$, $`A \times B = \{(a,b) : a \in A, b \in B\}`$, $`\mathcal{P}(A) = \{S : S \subseteq A\}`$.

> **Law (De Morgan).** $\overline{A \cup B} = \overline{A} \cap \overline{B}$ and $\overline{A \cap B} = \overline{A} \cup \overline{B}$; also $A \setminus B = A \cap \overline{B}$.

> **Pitfall.** $\in$ and $\subseteq$ are different questions. $`2 \in \{1,2\}`$ but $`2 \subseteq \{1,2\}`$ is meaningless (2 is not a set here); $`\{2\} \subseteq \{1,2\}`$ is true while $`\{2\} \in \{1,2\}`$ is false.

## Exercise types and how to solve them

### 1. Computing sets explicitly
The sheet gives a universe and a few finite sets and asks for unions, intersections, differences, complements, and $\bigcup$, $\bigcap$ of a system of sets. Also: decide whether statements such as $`\{\emptyset\} \subseteq \bigcup X`$ hold.

Method: list each set first, then apply the operation element by element. For truth questions, first decide whether the left side is an *element* or a *set*, then check membership or inclusion.

> **Example.** $`X = \{\{1,4\},\{4,7\},\{0,4,9\}\}`$: $`\bigcup X = \{0,1,4,7,9\}`$, $`\bigcap X = \{4\}`$. So $4 \in \bigcap X$, but $`\{4\} \notin \bigcap X`$.

### 2. Reconstructing unknown sets from conditions
Given several equations such as $A \setminus B = \dots$, $C \setminus B = \dots$, find $A$, $B$, $C$; or show no sets satisfy a list of conditions.

1. Turn each condition into facts about single elements ("$`x`$ lies in $A$ but not in $B$").
2. Use empty intersections first: $B \cap C = \emptyset$ gives $C \setminus B = C$.
3. Place every element of the universe into one region of a three-set Venn diagram.
4. For "no such sets exist", assume an element exists where the conditions say one must, and derive a contradiction.

> **Example.** Want $A \cap B \neq \emptyset$, $B \subseteq C$ and $A \cap C = \emptyset$? Take $x \in A \cap B$; then $x \in C$ because $B \subseteq C$, so $x \in A \cap C$, a contradiction. No such sets.

### 3. Proving set identities
Two approaches:
- **Element chasing:** show $x \in \text{LHS} \iff x \in \text{RHS}$, translating $\cup, \cap, \overline{\ \cdot\ }, \setminus$ into $\lor, \land, \lnot, \land\lnot$ and using logical laws (distributivity, De Morgan, double negation).
- **Algebra of sets:** rewrite $\setminus$ as $`\cap\,\overline{\cdot}`$ and simplify with the known laws.

> **Example.** Show $A \setminus (B \cup C) = (A \setminus B) \cap (A \setminus C)$. $x$ is on the left $\iff x \in A \land \lnot(x \in B \lor x \in C) \iff (x \in A \land x \notin B) \land (x \in A \land x \notin C)$, which is the right side.

To **disprove** an identity, one small counterexample is enough; try $`A = \{1\}`$, $B = C = \emptyset$ and similar tiny sets first.

> **Mistake.** $(A \cup B) \setminus A = B$ is false in general: elements of $A \cap B$ are lost. Correct: $(A \cup B) \setminus A = B \setminus A$.

### 4. Simplifying expressions
Rewrite everything with $\cap$, $\cup$ and complement, then use absorption: $A \cup (A \cap B) = A$ and $A \cap (A \cup B) = A$.

> **Rule (absorption).** $A \cup (A \cap B) = A$, $A \cap (A \cup B) = A$.

### 5. Symmetric difference
Compute $A \triangle B$ as "in exactly one of them". Useful facts: $A \triangle \emptyset = A$, $A \triangle A = \emptyset$, $\triangle$ is associative and commutative, so $A \triangle (A \triangle B) = B$. For several sets, $A_1 \triangle \dots \triangle A_n$ is the set of elements lying in an **odd** number of the $A_i$; this makes associativity proofs easy.

> **Example.** $`\{1,2,3\} \triangle \{3,4\} = \{1,2,4\}`$; then $`\{1,2,4\} \triangle \{1,5\} = \{2,4,5\}`$.

### 6. Cartesian products
List pairs in order; $A \times B \neq B \times A$ unless $A = B$ or one is empty. $(A \times A) \times B$ has elements $((a,a'),b)$, which differ from triples $(a,a',b)$ in $A \times A \times B$.

> **Theorem.** For nonempty sets, $A \times B \subseteq C \times D \iff A \subseteq C$ and $B \subseteq D$. Also $(A \cup B) \times C = (A \times C) \cup (B \times C)$.

Nonemptiness matters: if $B = \emptyset$ then $A \times B = \emptyset$ is a subset of everything, whatever $A$ is.

### 7. Power sets
List subsets by size: $\emptyset$, singletons, pairs, ..., the whole set. An $n$-element set has $2^n$ subsets.

> **Rule.** $\mathcal{P}(A \cap B) = \mathcal{P}(A) \cap \mathcal{P}(B)$, but only $\mathcal{P}(A) \cup \mathcal{P}(B) \subseteq \mathcal{P}(A \cup B)$. Counterexample to equality: $`A = \{1\}`$, $`B = \{2\}`$, the subset $`\{1,2\}`$.

### 8. Natural numbers as sets
With $0 = \emptyset$ and $`n+1 = n \cup \{n\}`$, each number is the set of all smaller numbers: $`3 = \{0,1,2\} = \{\emptyset, \{\emptyset\}, \{\emptyset,\{\emptyset\}\}\}`$, and $n$ has exactly $n$ elements.

## Methods
- Explicit listing: write out each set, then apply the operation element by element.
- Element vs. subset check: decide whether the object is an element or a set before using $\in$ or $\subseteq$.
- Venn regions: place each element in exactly one region to rebuild unknown sets.
- Element chasing: translate set operations into logical connectives and apply logical laws.
- Counterexample: tiny sets to refute a claimed identity.
- Odd-count rule: an element lies in a chain of symmetric differences iff it is in an odd number of the sets.
- Subsets by size: list power sets systematically; check the count $2^n$.
