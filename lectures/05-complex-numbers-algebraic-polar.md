# 05 - Complex Numbers: Algebraic and Polar Form

> Summary of lecture 05 of Discrete Mathematics 1. Not official material.

## Why extend the reals
Each number system was enlarged to make some equation solvable: $\mathbb{N}$ lacks a solution of $x+2=1$, $\mathbb{Z}$ lacks one for $2x=1$, $\mathbb{Q}$ lacks one for $x^2=2$, and $\mathbb{R}$ lacks one for $x^2=-1$ because real squares are never negative. Complex numbers add a number $i$ with $i^2=-1$ and keep all the usual arithmetic rules.

## Algebraic form
> **Definition (complex number).** An expression $a+bi$ with $a,b\in\mathbb{R}$. $\mathrm{Re}(z)=a$ is the real part, $\mathrm{Im}(z)=b$ the imaginary part (a real number, without the $i$).

> **Rule (operations).** $(a+bi)+(c+di)=(a+c)+(b+d)i$ and $(a+bi)(c+di)=(ac-bd)+(ad+bc)i$.

The multiplication rule is just expanding brackets and replacing $i^2$ by $-1$. Formally, $\mathbb{C}$ is $\mathbb{R}\times\mathbb{R}$ with $(a,b)\leftrightarrow a+bi$; pairs suit computers, $a+bi$ suits hand calculation. Two complex numbers are equal exactly when both real and imaginary parts agree. Numbers $a+0i$ are the reals; $0+bi$ are called pure imaginary.

> **Example.** $(1+i)^2=1+2i+i^2=2i$.

> **Property (field).** Addition and multiplication are associative and commutative, $0$ and $1$ are neutral elements, every $z$ has an opposite $-z$, every $z\neq0$ has a reciprocal, and multiplication distributes over addition. So $(\mathbb{C},+,\cdot)$ is a field, like $\mathbb{Q}$ and $\mathbb{R}$.

> **Theorem (Fundamental Theorem of Algebra).** Every polynomial of degree $\ge1$ with complex coefficients has a root in $\mathbb{C}$. So $\mathbb{C}$ is algebraically closed: no further extension is needed to solve polynomial equations.

Geometrically, $a+bi$ is the point (or vector) $(a,b)$ of the complex plane: real axis horizontal, imaginary axis vertical.

## Absolute value and conjugate
> **Definition.** $|a+bi|=\sqrt{a^2+b^2}$ (distance from the origin) and $\overline{a+bi}=a-bi$ (mirror image in the real axis).

> **Lemma.** $z\overline{z}=|z|^2$, which is always real.

> **Property (conjugate and absolute value).**
> $\overline{\overline z}=z$, $\overline{z+w}=\overline z+\overline w$, $`\overline{zw}=\overline z\,\overline w`$, $`z+\overline z=2\,\mathrm{Re}(z)`$, $`z-\overline z=2\,\mathrm{Im}(z)\,i`$, $|z|\ge0$ with equality only for $z=0$, $|\overline z|=|z|$, $|zw|=|z||w|$, $|z+w|\le|z|+|w|$, and $z^{-1}=\overline z/|z|^2$ for $z\ne0$.

Why $|zw|=|z||w|$: $`|zw|^2=zw\overline{zw}=z\overline z\,w\overline w=|z|^2|w|^2`$.

Subtraction is $z-w=z+(-w)$ with $-(a+bi)=-a-bi$, and division is $z/w=z\cdot w^{-1}$ for $w\ne0$.

> **Rule (division in algebraic form).** Multiply numerator and denominator by the conjugate of the denominator: $`\dfrac{z}{w}=\dfrac{z\,\overline w}{|w|^2}`$. The new denominator is real, so it can be split into real and imaginary parts.

> **Example.** $\dfrac{3+i}{1-2i}=\dfrac{(3+i)(1+2i)}{1^2+2^2}=\dfrac{3+6i+i-2}{5}=\dfrac15+\dfrac75 i$.

> **Mistake.** Multiplying only the denominator by its conjugate, or forgetting that $i^2=-1$ flips a sign when expanding.

## Polar form
For $z=a+bi\neq0$ let $r=|z|$ and let $\varphi$ be the angle from the positive real axis to the vector $(a,b)$. Then $a=r\cos\varphi$ and $b=r\sin\varphi$.

> **Definition (polar form, argument).** $z=r(\cos\varphi+i\sin\varphi)$ with $r=|z|$. The argument $\arg z$ is the unique such angle in $[0,2\pi)$.

The angle is only fixed up to adding multiples of $2\pi$, and zero has no polar form (every angle would do).

> **Rule (algebraic to polar).** $r=\sqrt{a^2+b^2}$; $\varphi=\arccos(a/r)$ if $b\ge0$, and $\varphi=2\pi-\arccos(a/r)$ if $b<0$.

> **Example.** $`z=-1+\sqrt3\,i`$: $r=2$, $b>0$, so $\varphi=\arccos(-\tfrac12)=\tfrac{2\pi}{3}$. For $z=1-i$: $r=\sqrt2$, $b<0$, so $\varphi=2\pi-\tfrac\pi4=\tfrac{7\pi}4$.

> **Mistake.** Using $\arccos(a/r)$ alone for points below the real axis; it only returns angles in $[0,\pi]$.

## Multiplying, dividing and powers in polar form
Let $z=|z|(\cos\alpha+i\sin\alpha)$ and $w=|w|(\cos\beta+i\sin\beta)$.

> **Theorem (polar arithmetic).** $zw=|z||w|\big(\cos(\alpha+\beta)+i\sin(\alpha+\beta)\big)$, $\dfrac zw=\dfrac{|z|}{|w|}\big(\cos(\alpha-\beta)+i\sin(\alpha-\beta)\big)$, and (De Moivre) $z^n=|z|^n(\cos n\alpha+i\sin n\alpha)$.

Why: expand the product and apply the addition formulas for $\cos$ and $\sin$. Lengths multiply, angles add. Geometrically, multiplying by $z$ scales the plane by $|z|$ and rotates it by $\arg z$ about the origin. If $\alpha+\beta\ge2\pi$, subtract $2\pi$ to get back the argument.

> **Example.** $1+i=\sqrt2(\cos\tfrac\pi4+i\sin\tfrac\pi4)$, so $(1+i)^8=(\sqrt2)^8(\cos2\pi+i\sin2\pi)=16$.

## n-th roots
> **Definition.** $w$ is an $n$-th root of $z$ if $w^n=z$.

Two polar forms are equal exactly when the lengths agree and the angles differ by a multiple of $2\pi$. Applying this to $w^n=z$ gives:

> **Formula (n-th roots).** For $z=|z|(\cos\varphi+i\sin\varphi)\ne0$ the $n$-th roots are
> $w_k=\sqrt[n]{|z|}\Big(\cos\dfrac{\varphi+2k\pi}{n}+i\sin\dfrac{\varphi+2k\pi}{n}\Big)$, $k=0,1,\dots,n-1$.

They are $n$ distinct numbers on a circle of radius $\sqrt[n]{|z|}$, spaced $2\pi/n$ apart; other values of $k$ repeat them.

> **Example.** Cube roots of $8i$: $|8i|=8$, $\varphi=\tfrac\pi2$, so the roots have length $2$ and angles $\tfrac\pi6,\tfrac{5\pi}6,\tfrac{3\pi}2$: $\sqrt3+i$, $-\sqrt3+i$, $-2i$.

> **Mistake.** Dividing only $\varphi$ by $n$ and forgetting the $2k\pi/n$ shifts, which gives just one root instead of $n$.

## Roots of unity
> **Definition (roots of unity).** The $n$-th roots of $1$: $\varepsilon_k=\cos\dfrac{2k\pi}{n}+i\sin\dfrac{2k\pi}{n}$, $k=0,\dots,n-1$. They form a regular $n$-gon on the unit circle with a vertex at $1$.

> **Theorem.** If $w$ is one $n$-th root of $z$, then all of them are $w\varepsilon_0,w\varepsilon_1,\dots,w\varepsilon_{n-1}$.

So: find one root, then rotate it by the $n$-th roots of unity.

> **Definition (order, primitive root).** The order $o(w)$ of a root of unity $w$ is the least $n\ge1$ with $w^n=1$. A root of order exactly $n$ is a primitive $n$-th root of unity.

> **Example.** The 4th roots of unity are $1,i,-1,-i$ with orders $1,4,2,4$, so the primitive ones are $\pm i$.

> **Property.** If $\varepsilon$ is a primitive $n$-th root of unity, its powers $\varepsilon^0,\dots,\varepsilon^{n-1}$ are all the $n$-th roots of unity. $\varepsilon_k$ is primitive exactly when $\gcd(n,k)=1$.

> **Example.** Primitive 6th roots: $k=1,5$, giving $\tfrac12\pm\tfrac{\sqrt3}2 i$. Primitive cube roots: $-\tfrac12\pm\tfrac{\sqrt3}2 i$.

## In one minute
- $i^2=-1$; compute with $a+bi$ like with polynomials; $\mathbb{C}$ is an algebraically closed field.
- $|z|=\sqrt{a^2+b^2}$, $\overline z=a-bi$, $z\overline z=|z|^2$.
- Divide by multiplying top and bottom with the conjugate of the denominator.
- Polar form $r(\cos\varphi+i\sin\varphi)$; check the sign of $b$ when finding $\varphi$.
- Products: lengths multiply, angles add; De Moivre for powers.
- $n$-th roots: root of the length, angles $(\varphi+2k\pi)/n$ for $k=0..n-1$.
- Primitive $n$-th roots of unity are $\varepsilon_k$ with $\gcd(n,k)=1$ and generate all $n$-th roots of unity.
