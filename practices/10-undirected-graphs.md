# 10 - Undirected Graphs

> Summary of exercise sheet 10 of Discrete Mathematics 1. Not official material.

## Basic notions

> **Definition.** An undirected graph is $G = (V, E, \varphi)$ where $\varphi$ assigns to every edge a set of one or two endpoints. A **loop** has one endpoint; **parallel edges** share both endpoints. A **simple** graph has neither.

> **Definition.** The **degree** $d(v)$ counts edge-ends at $v$ (a loop counts twice). $K_n$ is the simple graph with all $\binom n2$ edges. The **complement** $\overline{G}$ of a simple graph has the same vertices and exactly the edges missing from $G$.

> **Definition.** $G \cong H$ (isomorphic) if a bijection of the vertices preserves adjacency (and edge multiplicities).

> **Definition.** A **walk** is a sequence of consecutive edges; a **trail** repeats no edge; a **path** repeats no vertex. A closed trail is a **circuit**, a closed path a **cycle**. $G$ is **connected** if every two vertices are joined by a path. A **bridge** is an edge whose removal increases the number of components. A **tree** is a connected graph without cycles.

> **Theorem (handshake).** $\sum_{v \in V} d(v) = 2|E|$. Hence the number of odd-degree vertices is always even.

> **Rule.** A tree on $n$ vertices has $n - 1$ edges; a connected graph on $n$ vertices has at least $n - 1$ edges; every tree with $n \ge 2$ vertices has at least two leaves (degree 1).

## Exercise types and how to solve them

### 1. Drawing a graph, degrees, isomorphism
Draw a point per vertex and a line per edge given by $\varphi$; read off degrees. To show two graphs are **not** isomorphic, find an invariant that differs: number of vertices or edges, degree sequence, an isolated vertex, number of components, a triangle.

> **Example.** $`V = \{p,q,r,s\}`$ with edges $pq, qr, rs$ (a path). Degrees $1,2,2,1$. Its complement has edges $pr, ps, qs$, again a path with degrees $1,2,2,1$: this graph is isomorphic to its complement.

For self-complementary graphs: $|E(G)| = |E(\overline G)| = \tfrac12\binom n2$ must be an integer, so $n \equiv 0$ or $1 \pmod 4$. Small examples: the 4-vertex path and the 5-cycle.

### 2. Is a degree sequence realizable?
**General graph (loops and parallel edges allowed):** possible iff the sum is even (pair up degrees with edges, fix leftovers with loops).

**Simple graph:** necessary conditions first, then a construction.
1. Sum even; every degree at most $n - 1$.
2. A vertex of degree $n - 1$ and one of degree $0$ cannot coexist.
3. If several vertices have high degree, count how many edges they force onto the others.
4. Havel-Hakimi: remove the largest degree $d$, subtract 1 from the next $d$ largest, re-sort, repeat. The sequence is realizable iff you end with all zeros and never get a negative number.

> **Example.** $3,3,2,2,2$: remove a 3, get $2,1,1,2 \to 2,2,1,1$; remove a 2, get $1,0,1 \to 1,1,0$; remove a 1, get $0,0$. Realizable.

> **Example.** $4,4,4,1,1$ on 5 vertices: each degree-4 vertex touches all others, so every vertex has degree at least 3. Not realizable.

Complement trick: a simple graph with degrees $d_i$ exists iff one with degrees $n - 1 - d_i$ exists; sometimes the complemented sequence is easier to analyse.

### 3. Two vertices of equal degree
In a simple graph on $n \ge 2$ vertices, degrees lie in $`\{0, \dots, n-1\}`$, but $0$ and $n-1$ exclude each other, leaving $n - 1$ possible values for $n$ vertices. By pigeonhole two degrees coincide. (Social version: in every group two people have the same number of acquaintances.)

### 4. Proofs about connectivity and cycles
- **Fewer edges than vertices, connected, $n \ge 2$:** all degrees are $\ge 1$ but the degree sum is $2|E| < 2n$, so some degree equals 1.
- **All degrees $\ge 2$ gives a cycle:** take a longest path; its end vertex has a second neighbour, which must already be on the path, closing a cycle.
- **A bridge lies on no cycle:** if edge $uv$ were on a cycle, the rest of the cycle still connects $u$ and $v$ after deleting $uv$.
- **A walk contains a path:** whenever a vertex repeats, cut out the part between its two visits; repeat.
- **$`G`$ disconnected implies $\overline G$ connected:** vertices in different components are adjacent in $\overline G$; two vertices in the same component share a neighbour from another component.
- **$`2n`$ vertices, all degrees $\ge n$, simple:** two non-adjacent vertices have $\ge 2n$ edge-ends towards the remaining $2n - 2$ vertices, so they share a neighbour. Hence connected.
- **$`n \ge 5`$: $G$ or $\overline G$ has a cycle:** a forest has at most $n - 1$ edges, and $2(n-1) < \binom n2$ when $n \ge 5$.

### 5. Triangle in $G$ or in $\overline G$ (6 vertices)
Colour the edges of $K_6$: edges of $G$ red, of $\overline G$ blue. A vertex $v$ has 5 edges, so at least 3 share a colour, say red to $a, b, c$. If any of $ab, bc, ca$ is red, it forms a red triangle with $v$; otherwise $abc$ is a blue triangle.

> **Note.** Five vertices are not enough: the 5-cycle and its complement (another 5-cycle) contain no triangle.

## Methods
- Invariant comparison: different degree sequences, components or cycles show non-isomorphism.
- Edge count halving: self-complementary graphs need $n \equiv 0, 1 \pmod 4$.
- Handshake parity: degree sum must be even.
- Havel-Hakimi: reduce a degree sequence step by step to decide simplicity.
- Complement degrees: replace $d_i$ by $n - 1 - d_i$.
- Pigeonhole on degrees: equal degrees in simple graphs.
- Longest path: forces a cycle or a leaf.
- Delete and reconnect: bridges and cycles.
- Colour argument: triangle in $G$ or $\overline G$ on 6 vertices.
