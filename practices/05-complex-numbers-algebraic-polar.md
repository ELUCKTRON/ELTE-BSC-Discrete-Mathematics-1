# 05 - Complex Numbers: Algebraic and Polar Form

> Summary of exercise sheet 05 of Discrete Mathematics 1. Not official material.

## Algebraic form

> **Definition.** $z = a + bi$ with $a, b \in \mathbb{R}$ and $i^2 = -1$. $\mathop{\mathrm{Re}} z = a$, $\mathop{\mathrm{Im}} z = b$ (a real number, without $i$), $\bar z = a - bi$, $|z| = \sqrt{a^2 + b^2}$.

> **Rule.** $(a+bi)(c+di) = (ac - bd) + (ad + bc)i$, and $z \bar z = |z|^2$ is real.

> **Rule (division).** Multiply numerator and denominator by the conjugate of the denominator: $\dfrac{a+bi}{c+di} = \dfrac{(a+bi)(c-di)}{c^2+d^2}$.

### 1. Basic calculations
Square roots of negative reals: $\sqrt{-k} = i\sqrt{k}$ for $k > 0$ (so $\sqrt{-9} = 3i$). Powers of $i$ repeat with period 4: $i, -1, -i, 1$.

> **Example.** $(3+2i)(1-i) = 3 - 3i + 2i + 2 = 5 - i$, and $\dfrac{1+3i}{1-i} = \dfrac{(1+3i)(1+i)}{2} = \dfrac{-2+4i}{2} = -1 + 2i$.

> **Pitfall.** $\mathop{\mathrm{Im}}(-2+7i) = 7$, not $7i$. And $-z$ (reflection in the origin) is not $\bar z$ (reflection in the real axis).

### 2. Equations in $\mathbb{C}$
For a linear equation with fractions: note the forbidden values, clear the denominator, collect the $z$ terms, and divide by the complex coefficient using the conjugate trick.

> **Example.** $\dfrac{z + 2i}{z - i} = 2$ (with $z \neq i$): $z + 2i = 2z - 2i$, so $z = 4i$.

### 3. Conditions on $|\cdot|$ and $\mathop{\mathrm{Re}}$
Write $z = x + yi$ and turn each condition into real equations.
- $\left|\dfrac{z-p}{q-z}\right| = 1$ means $|z-p| = |z-q|$: $z$ is equally far from $p$ and $q$ (a perpendicular bisector).
- $\mathop{\mathrm{Re}}\dfrac{z}{w} = c$: compute $z\bar w / |w|^2$ and take the real part, a linear equation in $x, y$.

> **Example.** $|z-1| = |z+1|$ gives $x = 0$, so $z = yi$. Then $\mathop{\mathrm{Re}}\dfrac{yi}{1+i} = \mathop{\mathrm{Re}}\dfrac{yi(1-i)}{2} = \dfrac{y}{2} = 1$ gives $z = 2i$.

## Polar form

> **Definition.** For $z \neq 0$: $z = r(\cos\varphi + i\sin\varphi)$ with $r = |z|$ and $\varphi = \arg z$, the angle from the positive real axis. The angle is only determined up to multiples of $2\pi$.

### 4. Algebraic to polar
1. $r = \sqrt{a^2 + b^2}$.
2. Find the reference angle from $\tan\alpha = |b|/|a|$ (or $\cos\varphi = a/r$).
3. Fix the quadrant from the signs of $a$ and $b$: if $b < 0$ the angle is negative (or above $\pi$).

> **Example.** $`-1 + \sqrt3\,i`$: $r = 2$, $\cos\varphi = -\tfrac12$, $b > 0$, so $\varphi = \tfrac{2\pi}{3}$. Pure cases: $5i$ has $r = 5, \varphi = \tfrac{\pi}{2}$; $7$ has $r = 7, \varphi = 0$.

Common angles to know: $\tfrac{\pi}{6}, \tfrac{\pi}{4}, \tfrac{\pi}{3}$ with sines $\tfrac12, \tfrac{\sqrt2}{2}, \tfrac{\sqrt3}{2}$.

### 5. Products, quotients and powers (de Moivre)

> **Formula (de Moivre).** Multiply moduli and add angles; divide moduli and subtract angles; for powers $z^n = r^n(\cos n\varphi + i\sin n\varphi)$.

Method for a large power or a long product/quotient:
1. Convert every factor to polar form.
2. Combine moduli and angles.
3. Reduce the final angle modulo $2\pi$.
4. Convert back to $a + bi$ if asked.

> **Example.** $(1+i)^{10}$: $1+i = \sqrt2(\cos\tfrac{\pi}{4} + i\sin\tfrac{\pi}{4})$, so $(1+i)^{10} = 32(\cos\tfrac{5\pi}{2} + i\sin\tfrac{5\pi}{2}) = 32i$.

For an expression like $\left|\dfrac{w_1}{w_2}\right|^{12}$ only the moduli matter: $|w_1|^{12}/|w_2|^{12}$.

### 6. $n$-th roots

> **Formula.** The $n$-th roots of $z = r(\cos\varphi + i\sin\varphi) \neq 0$ are $w_k = \sqrt[n]{r}\left(\cos\dfrac{\varphi + 2k\pi}{n} + i\sin\dfrac{\varphi + 2k\pi}{n}\right)$, $k = 0, \dots, n-1$.

There are exactly $n$ of them, all on a circle of radius $\sqrt[n]{r}$, forming a regular $n$-gon.

> **Example.** Cube roots of $-8 = 8(\cos\pi + i\sin\pi)$: radius $2$, angles $\tfrac{\pi}{3}, \pi, \tfrac{5\pi}{3}$, i.e. $1 + \sqrt3 i$, $-2$, $1 - \sqrt3 i$.

> **Mistake.** Taking the $n$-th root of the modulus but forgetting the $+\tfrac{2k\pi}{n}$ shift gives only one root instead of $n$.

When the radicand is itself a messy expression (powers and quotients), simplify it with de Moivre first, then apply the root formula.

### 7. Algebraic properties
Commutativity, associativity and distributivity follow by expanding both sides with the definition and comparing real and imaginary parts. The inverse of $z = a + bi \neq 0$ is $z^{-1} = \bar z / |z|^2 = \dfrac{a - bi}{a^2 + b^2}$.

## Methods
- Conjugate trick: divide complex numbers by multiplying with the denominator's conjugate.
- Clear denominators: solve linear equations in $\mathbb{C}$, keeping forbidden values in mind.
- Split into real equations: write $z = x + yi$ for conditions on $|\cdot|$ and $\mathop{\mathrm{Re}}$.
- Modulus and quadrant: convert to polar form via $r$ and the signs of $a$, $b$.
- de Moivre: powers, products and quotients in polar form, then reduce the angle.
- Root formula: $n$ roots with angles $(\varphi + 2k\pi)/n$.
- Expand and compare: prove algebraic laws of $\mathbb{C}$.
