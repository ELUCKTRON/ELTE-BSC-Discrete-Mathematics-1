# 06 - Complex Numbers: Geometry and Roots of Unity

> Summary of exercise sheet 06 of Discrete Mathematics 1. Not official material.

## Geometry in the complex plane
Think of $z = x + yi$ as the point $(x, y)$.

| Expression | Meaning |
|---|---|
| $\lvert z \rvert$ | distance from $0$ |
| $\lvert z - w \rvert$ | distance between $z$ and $w$ |
| $\bar z$ | mirror image in the real axis |
| $-z$ | mirror image in the origin |
| $(z+w)/2$ | midpoint of segment $zw$ |
| $\alpha z + (1-\alpha) w$ | point on segment $zw$, $0 \le \alpha \le 1$ |

> **Rule (maps of the plane).** $z \mapsto z + w$: shift by $w$. $z \mapsto wz$: rotate by $\arg w$ and scale by $\lvert w \rvert$ about $0$. $z \mapsto z/w$: rotate by $-\arg w$, scale by $1/\lvert w \rvert$. $z \mapsto \bar z$: reflect in the real axis.

### 1. Describing a transformation
Split the map into simple steps in the order they are applied.

> **Example.** $z \mapsto 2z + i$: first scale by 2 about the origin, then shift up by 1. $z \mapsto (1+i)z$: rotate $45^\circ$ and scale by $\sqrt2$. $z \mapsto 1/z = \bar z/\lvert z\rvert^2$: reflect in the real axis and invert the distance from $0$ ($r \mapsto 1/r$).

### 2. Rotating a plane vector
Write the vector $(a, b)$ as $a + bi$, multiply by $\cos\theta + i\sin\theta$, read off the coordinates.

> **Example.** Rotating $(2, 2)$ by $90^\circ$: $(2+2i)\cdot i = -2 + 2i$, i.e. the vector $(-2, 2)$.

### 3. Drawing sets of complex numbers
Translate each condition with $z = x + yi$:
- $\mathop{\mathrm{Re}} z > c$: open half-plane right of a vertical line; $\mathop{\mathrm{Im}} z < c$: below a horizontal line;
- $\lvert z - a \rvert = r$: circle with centre $a$; $\le r$: disk; $r_1 < \lvert z - a \rvert \le r_2$: ring;
- $\lvert z - a \rvert \le \lvert z - b \rvert$: half-plane of points closer to $a$, bounded by the perpendicular bisector of $a b$;
- $\mathop{\mathrm{Re}} z = \mathop{\mathrm{Im}} z$: the line $y = x$; $\ge$: the region below it.

Then combine with $\cap, \cup, \setminus, \triangle$ as in set theory.

> **Pitfall.** $\lvert z - i + 2 \rvert = \lvert z - (-2 + i) \rvert$: the centre is $-2 + i$, not $2 - i$. Always rewrite as $\lvert z - \text{centre} \rvert$.

Sets defined by a quadratic equation are finite: solve it. With $D = b^2 - 4ac$, find a square root $s$ of $D$ by solving $(u + vi)^2 = D$ (compare real and imaginary parts; $u^2 + v^2 = \lvert D \rvert$ helps), then $z = (-b \pm s)/2a$.

> **Example.** $z^2 - 3iz - 2 = 0$: $D = -9 + 8 = -1$, $s = i$, so $z = (3i \pm i)/2$, giving $2i$ and $i$.

### 4. Polygons from rotation
For a square with centre $K$ and vertex $A$, the other vertices are $`K + (A - K)\,i^k`$ for $k = 1, 2, 3$. For an equilateral triangle on $z, w$, the third vertex is $z + (w - z)(\cos 60^\circ \pm i\sin 60^\circ)$ (two choices), and the centroid is the average of the three vertices.

> **Example.** Centre $1 + i$, vertex $3 + i$: $A - K = 2$, so the other vertices are $1 + 3i$, $-1 + i$, $1 - i$.

## Roots of unity

> **Definition.** $\varepsilon$ is an $n$-th root of unity if $\varepsilon^n = 1$. Its **order** $o(\varepsilon)$ is the smallest such positive $n$; $\varepsilon$ is a **primitive** $n$-th root exactly when $o(\varepsilon) = n$.

> **Formula.** The $n$-th roots of unity are $\varepsilon_k = \cos\dfrac{2k\pi}{n} + i\sin\dfrac{2k\pi}{n}$, $k = 0, \dots, n-1$.

> **Theorem.** $\varepsilon^m = 1 \iff o(\varepsilon) \mid m$. Moreover $o(\varepsilon^k) = \dfrac{o(\varepsilon)}{\gcd(k, o(\varepsilon))}$.

### 5. Is $z$ a root of unity? Its order?
1. If $\lvert z \rvert \neq 1$, it is not (powers change the modulus), e.g. $1 + i$.
2. Write $\arg z = 2\pi \cdot \dfrac{p}{q}$. If this fraction is irrational (e.g. angle $`\sqrt2\,\pi`$), $z$ is not a root of unity.
3. Otherwise reduce $p/q$ to lowest terms: the order is $q$.
4. $z$ is an $n$-th root of unity for all multiples $n$ of $q$, and primitive only for $n = q$.

> **Example.** $z = \tfrac12 + \tfrac{\sqrt3}{2}i$ has angle $\tfrac{\pi}{3} = 2\pi\cdot\tfrac16$, so $o(z) = 6$: it is an $n$-th root of unity for $n = 6, 12, 18, \dots$ and primitive for $n = 6$. An angle of $\tfrac{\pi}{m}$ gives order $2m$.

### 6. Order arguments
Use the gcd formula or the divisibility rule.

> **Example.** If $o(\varepsilon) = 64$, then $\varepsilon^{16}$ has order 4, so $i = \varepsilon^{16}$ or $\varepsilon^{48}$. Then $i\varepsilon = \varepsilon^{17}$ or $\varepsilon^{49}$; both exponents are odd, coprime to 64, so $o(i\varepsilon) = 64$.

### 7. All $n$-th roots from one root
If $w^n = z$, then all $n$-th roots of $z$ are $`w\,\varepsilon_k`$, $k = 0, \dots, n-1$. With a primitive $n$-th root $\varepsilon$, the roots of unity are its powers $1, \varepsilon, \dots, \varepsilon^{n-1}$.

> **Example.** $(-2i)^3 = 8i$. With $\varepsilon = -\tfrac12 + \tfrac{\sqrt3}{2}i$: the cube roots of $8i$ are $-2i$, $-2i\varepsilon = \sqrt3 + i$, $-2i\varepsilon^2 = -\sqrt3 + i$.

## Methods
- Decompose the map: shift, rotate-and-scale, reflect, in order.
- Multiply by a unit complex number: rotate vectors and build polygons.
- Translate conditions: half-planes, circles, disks, rings, bisectors from $z = x + yi$.
- Complex quadratic formula: square root of the discriminant by comparing parts.
- Angle as a fraction of $2\pi$: decide root of unity and read off the order.
- Order rules: $o(\varepsilon) \mid m$ and the gcd formula for powers.
- One root times roots of unity: list all $n$-th roots without the general formula.
