# 10 - Undirected Graphs

> Summary of lecture 10 of Discrete Mathematics 1. Not official material.

## What a graph is
> **Definition (graph).** A graph $G=(\varphi,E,V)$ has a nonempty vertex set $V$, an edge set $E$ (disjoint from $V$) and an incidence function $\varphi$ that gives each edge an unordered pair $`\{v,v'\}`$ of endpoints.

Because $\varphi$ may give two edges the same endpoints, this definition allows multigraphs.

> **Definition (loop, parallel edges, simple graph).** A loop has only one endpoint; parallel edges have the same endpoints; a simple graph has neither. A graph is finite if $V$ and $E$ are finite, and empty if $E=\emptyset$. From here on graphs are finite.

Two vertices are *adjacent* if an edge joins them; two edges are *incident* if they share an endpoint.

> **Definition (degree).** $d(v)$ is the number of edge-ends at $v$; a loop counts twice. A vertex with $d(v)=0$ is isolated.

> **Theorem (handshaking).** $\sum_{v\in V}d(v)=2|E|$.

Why: every edge contributes exactly two edge-ends (induction on $|E|$: adding one edge raises both sides by 2). Consequence: the number of odd-degree vertices is always even.

> **Example.** No graph has degrees $3,3,2,2,1$: the sum $11$ is odd.

## Subgraphs, isomorphism, special graphs
> **Definition (subgraph).** $G'$ is a subgraph of $G$ if $E'\subseteq E$, $V'\subseteq V$ and $\varphi'\subseteq\varphi$. It is the subgraph *spanned (induced)* by $V'$ if it keeps every edge of $G$ with both ends in $V'$.

> **Definition (isomorphism).** $G$ and $G'$ are isomorphic if there are bijections $f:E\to E'$ and $g:V\to V'$ such that $e$ is incident to $v$ exactly when $f(e)$ is incident to $g(v)$: the same graph with renamed parts.

Special graphs:
- $K_n$: complete graph, every two of the $n$ vertices adjacent; $(n-1)$-regular with $\binom n2$ edges (e.g. $K_6$ has 15).
- $n$-regular: every vertex has degree $n$.
- complement $\overline G$ of a simple graph: same vertices, edges exactly where $G$ has none.
- bipartite: $V=V_1\cup V_2$ disjoint and every edge goes between $V_1$ and $V_2$; $K_{m,n}$ joins all of $V_1$ ($m$ vertices) to all of $V_2$ ($n$ vertices).
- $C_n$: cycle on $n$ vertices; $P_n$: path, $C_{n+1}$ minus an edge ($n$ edges); $S_n=K_{n,1}$: star.

## Walks, trails, paths, cycles
> **Definition (walk).** A sequence $v_0,e_1,v_1,\dots,e_n,v_n$ where each $e_m$ joins $v_{m-1}$ and $v_m$; its length is $n$. It is closed if $v_0=v_n$.

| Name | Restriction |
|---|---|
| trail | no repeated edge |
| path | no repeated vertex (so also no repeated edge) |
| circuit | closed trail of length $\ge1$ |
| cycle | circuit whose only repeated vertex is start = end |

> **Property.** Every walk between two distinct vertices can be shortened to a path: whenever a vertex repeats, cut out the loop between its two visits.

> **Definition (connected, components).** $G$ is connected if any two vertices are joined by a walk (equivalently a path). "Joined by a walk" is an equivalence relation; the subgraphs spanned by its classes are the components.

## Trees
> **Definition (tree, forest).** A tree is a connected graph with no cycle. A forest is any graph with no cycle.

> **Theorem (trees, structural).** For a simple graph these are equivalent: $G$ is a tree; $G$ is minimally connected (removing any edge disconnects it); any two vertices are joined by exactly one path; $G$ is maximally acyclic (adding any edge creates a cycle).

> **Lemma (leaves).** A finite acyclic graph with at least one edge has at least two vertices of degree 1.

Why: take a longest path. An extra edge at its first vertex would either extend the path or close a cycle, both impossible; same for the last vertex.

> **Theorem (trees, counting).** For a simple graph on $n$ vertices these are equivalent: tree; acyclic with $n-1$ edges; connected with $n-1$ edges.

Proof idea: induction on $n$, removing a leaf each time. So a tree on 10 vertices has 9 edges, and a forest has $|V|$ minus the number of components edges.

> **Definition (spanning tree).** A subgraph that is a tree and contains every vertex. A spanning forest contains a spanning tree of each component.

Every finite connected graph has a spanning tree: keep deleting an edge of some cycle (this never disconnects) until no cycle is left. Likewise every finite graph has a spanning forest.

> **Property (many cycles).** A connected graph has at least $|E|-|V|+1$ cycles with different edge sets: each edge outside a spanning tree closes its own cycle with the tree. For $K_4$ the bound gives 3, though it has 7: the bound need not be exact.

## Euler trails
> **Definition (Euler trail).** A trail using every edge exactly once; it may be open or closed.

> **Theorem (closed Euler trail).** A finite connected graph has a closed Euler trail if and only if every vertex has even degree.

Why: a closed trail enters and leaves each vertex equally often, so degrees are even. Conversely, build a closed trail; if edges remain, start a new trail at a vertex on it that still has unused edges. Even degrees mean the new trail can only get stuck back at its start, so the two can be spliced into a longer closed trail. Repeat.

> **Example.** $K_5$ is 4-regular, so it has a closed Euler trail; $K_4$ (all degrees 3) does not.

## Hamiltonian paths and cycles
> **Definition (Hamiltonian).** A Hamiltonian path or cycle visits every vertex exactly once. A graph with a Hamiltonian cycle is Hamiltonian.

> **Theorem (Dirac).** A simple graph with $|V|>2$ in which every degree is at least $|V|/2$ has a Hamiltonian cycle.

> **Example.** $K_{3,3}$: 6 vertices, all of degree $3\ge6/2$, so it is Hamiltonian.

> **Mistake.** Mixing up Euler (every *edge* once, easy even-degree test) and Hamilton (every *vertex* once, no simple test; Dirac is only sufficient).

## Planar graphs
> **Definition (planar).** A graph is planar if it can be drawn in the plane with edges meeting only at shared endpoints. Such a drawing cuts the plane into faces, exactly one of them unbounded.

Every finite graph can be drawn without crossings in space; the plane is the restrictive case. The number of faces does not depend on the drawing.

> **Theorem (Euler's formula).** For a connected planar graph drawn in the plane with $f$ faces: $|E|+2=|V|+f$.

Why: deleting an edge on a cycle merges two faces, lowering $|E|$ and $f$ by one; end with a tree, where $f=1$ and $|E|=|V|-1$.

> **Example.** The cube: $V=8$, $E=12$, $f=6$, and $12+2=8+6$.

> **Property (simple planar graphs).** If $|V|\ge3$ then $|E|\le3|V|-6$ (each face has at least 3 edges around it, each edge borders at most 2 faces, so $3f\le2|E|$; combine with Euler). Hence some vertex has degree at most 5.

> **Theorem (non-planar graphs).** $K_5$ is not planar: $10>3\cdot5-6$. $K_{3,3}$ is not planar: being bipartite it has no triangles, so faces need 4 edges, $4f\le18$, but Euler forces $f=5$.

> **Theorem (Kuratowski).** A finite simple graph is planar if and only if it has no subgraph topologically isomorphic to $K_5$ or $K_{3,3}$ (that is, equal to one of them after inserting or removing degree-2 vertices on edges).

## Weighted graphs and Kruskal
Graphs can carry labels on edges or vertices; real-valued edge labels are weights, and the weight of an edge set is the sum of its weights.

**Kruskal's algorithm** (minimum-weight spanning forest):
1. Start with all vertices and no edges.
2. Repeatedly add the cheapest remaining edge that does not create a cycle.
3. Stop when no edge can be added without a cycle.

> **Example.** Square $a,b,c,d$ with weights $ab=1$, $bc=2$, $cd=3$, $da=4$ and diagonal $ac=2$: take $ab$ (1), then $bc$ (2); $ac$ would close a cycle, skip; take $cd$ (3). Total weight 6.

Kruskal is *greedy*: it always makes the locally best choice. That works for spanning trees, but greedy choices can fail elsewhere, e.g. building a cheapest Hamiltonian cycle by always taking the cheapest next edge may force a very expensive closing edge.

## Directed graphs (brief)
In a digraph $\varphi$ assigns each edge an *ordered* pair $(v,v')$: start point and end point; edges with the same ordered pair are strictly parallel. Isomorphism and subgraphs work as before, respecting directions.

> **Definition (in/outdegree).** $d^+(v)$ counts edges leaving $v$, $d^-(v)$ edges entering it. $d^+(v)=0$: sink; $d^-(v)=0$: source.

> **Theorem (directed handshaking).** $\sum_v d^+(v)=\sum_v d^-(v)=|E|$.

## In one minute
- Degree sum is $2|E|$, so odd-degree vertices come in pairs.
- Walk, trail (no repeated edge), path (no repeated vertex), circuit, cycle.
- Tree: connected + acyclic; equivalently unique paths, or $n-1$ edges plus connected (or acyclic).
- Every connected graph has a spanning tree; Kruskal finds a cheapest one greedily.
- Closed Euler trail iff all degrees even (connected graph); Dirac is a sufficient Hamilton test.
- Planar: $|E|+2=|V|+f$, simple ones have $|E|\le3|V|-6$; $K_5$, $K_{3,3}$ are not planar.
