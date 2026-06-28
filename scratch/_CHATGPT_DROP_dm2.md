# Q1954 (dm2): N=14/N=16 local obstruction notes

## Executive answer

For these two curves, I would **not** try to prove the point enumeration by a
single `native_decide` sweep over `u = integer / square` residues.  The useful
local computations are better viewed as checks on the finite descent branches.
They are very helpful for killing the empty branches, but they do **not** by
themselves solve the branches that already contain a rational point at a root
or at infinity.

There is also a correction for the N=16 equation as stated:

\[
u^3-u^2-u = u(u^2-u-1),
\]

and \(u^2-u-1\) has discriminant \(5\).  Thus this cubic does **not** split
completely over \(\mathbb Q\).  The visible rational 2-torsion is only the point
with \(u=0\).  So the split-cubic argument applies directly to N=14, but not to
N=16 as written.

---

## N=14: \(w^2=u^3+u^2-2u=u(u-1)(u+2)\)

The roots are

\[
u=0,\quad u=1,\quad u=-2.
\]

With the usual normalization

\[
u=\frac{A}{B^2},\qquad w=\frac{C}{B^3},\qquad \gcd(A,B)=1,
\]

one obtains

\[
C^2=A(A-B^2)(A+2B^2).
\]

The fully split factorization gives squareclasses supported only at the primes
coming from the root differences, i.e. at \(2\) and \(3\).  A direct full
three-factor split is possible, but it creates many branches.  For a Lean proof,
the cleaner first descent is the 2-isogeny-style split using the rational
2-torsion point \(u=0\):

\[
C^2=A\bigl(A^2+AB^2-2B^4\bigr),
\]

and

\[
\gcd\bigl(A,A^2+AB^2-2B^4\bigr) \mid 2.
\]

For the nonzero case \(A\neq 0\), write

\[
A=dX^2,
\qquad
A^2+AB^2-2B^4=dZ^2,
\qquad
 d\in\{\pm1,\pm2\}.
\]

Substitution gives the quartic family

\[
\boxed{\quad
 dZ^2=d^2X^4+dX^2B^2-2B^4,
 \qquad d\in\{\pm1,\pm2\}.
\quad}
\]

### Useful local obstruction primes for N=14

For the primitive quartic equation above, with \(\gcd(X,B)=1\):

| branch | local obstruction | comment |
|---|---:|---|
| \(d=-1\) | mod \(3\) | also obstructed mod \(4\) |
| \(d=2\) | mod \(3\) | also obstructed mod \(8\) |
| \(d=1\) | none, as a complete branch obstruction | contains the known root \(u=1\), via \(X=\pm B, Z=0\) |
| \(d=-2\) | none, as a complete branch obstruction | contains the known root \(u=-2\), via \(X=\pm B, Z=0\) |

So the genuinely useful `native_decide` checks are small:

\[
\begin{aligned}
&d=-1: && -Z^2=X^4-X^2B^2-2B^4 &&\text{has no primitive solution mod }3, \\
&d=2:  && 2Z^2=4X^4+2X^2B^2-2B^4 &&\text{has no primitive solution mod }3.
\end{aligned}
\]

The 2-adic alternatives are also valid:

\[
 d=-1 \text{ is killed mod }4,
 \qquad
 d=2 \text{ is killed mod }8.
\]

The branch \(d=1\) is exactly the original square-\(u\) quartic

\[
Z^2=X^4+X^2B^2-2B^4=(X^2-B^2)(X^2+2B^2),
\]

which contains the known point \(u=1\).  The branch \(d=-2\) similarly contains
\(u=-2\):

\[
Z^2=-2X^4+X^2B^2+B^4=(B^2-X^2)(B^2+2X^2).
\]

A local obstruction cannot kill an entire branch that already has a rational
point.  To use `native_decide` here, it should be used only to kill the empty
branches; the surviving branches still need a separate argument that their only
affine rational points are the root cases.

### The mod-5 filter on the square-\(u\) quartic

The quartic usually arising from the N=14 Kubert obstruction is

\[
t^2=s^4+D^2s^2-2D^4=(s^2-D^2)(s^2+2D^2),
\qquad
u=(s/D)^2.
\]

Modulo \(5\), for primitive \((s,D)\), every solution is either in the infinity
chart \(D\equiv0\pmod5\) or satisfies

\[
s^2\equiv D^2\pmod5.
\]

Thus mod \(5\) is a useful residue filter: it kills the affine non-root chart
where \(D\) is a 5-adic unit and \(s^2\not\equiv D^2\).  But it is not a complete
proof, because solutions can reduce into the infinity chart \(D\equiv0\pmod5\).
In particular, this is weaker than a full mod-\(125\)-style obstruction.

---

## N=16 as written: \(w^2=u^3-u^2-u=u(u^2-u-1)\)

This cubic does not split over \(\mathbb Q\):

\[
u^2-u-1
\]

has discriminant \(5\).  Thus the split-cubic proof pattern

\[
u(u-a)(u-b)
\]

with \(a,b\in\mathbb Q\) does not apply to this equation.

The same denominator normalization gives

\[
C^2=A(A^2-AB^2-B^4),
\qquad
\gcd(A,B)=1.
\]

Here the gcd is actually exact:

\[
\gcd(A,A^2-AB^2-B^4)=1.
\]

For \(A\neq0\), this gives only the two squareclass branches

\[
A=dX^2,
\qquad
A^2-AB^2-B^4=dZ^2,
\qquad
 d\in\{\pm1\}.
\]

The quartics are

\[
\boxed{\quad
 dZ^2=X^4-dX^2B^2-B^4,
 \qquad d\in\{\pm1\}.
\quad}
\]

Equivalently:

\[
\begin{aligned}
d=1:  && Z^2&=X^4-X^2B^2-B^4, \\
d=-1: && -Z^2&=X^4+X^2B^2-B^4.
\end{aligned}
\]

The zero-factor case is \(A=0\), i.e. \(u=0\).

### Useful local obstruction primes for N=16

The prime \(3\) is the useful small prime, but it gives only a chart obstruction,
not a complete branch obstruction.

For the \(d=1\) quartic

\[
Z^2=X^4-X^2B^2-B^4,
\]

a primitive solution modulo \(3\) must reduce to the infinity chart:

\[
B\equiv0\pmod3.
\]

Indeed, if \(B\) is a 3-adic unit, then either \(X\equiv0\pmod3\), giving
\(-B^4\equiv -1\), or \(X\) is also a unit, giving
\(1-1-1\equiv -1\), and \(-1\) is not a square mod \(3\).

For the \(d=-1\) quartic

\[
-Z^2=X^4+X^2B^2-B^4,
\]

a primitive solution modulo \(3\) must reduce to the zero-torsion chart:

\[
X\equiv0\pmod3.
\]

So mod \(3\) is useful for pruning cases, but it does **not** eliminate the
whole branch: there are local solutions near the infinity/zero charts.  For
example, the \(d=1\) branch has compatible congruences with \(B\) divisible by
\(3\), and the \(d=-1\) branch has compatible congruences with \(X\) divisible by
\(3\).

The 2-adic filter on the N=16 square-\(u\) quartic

\[
t^2=s^4-D^2s^2-D^4
\]

is also useful but incomplete: primitive solutions modulo \(8\) force
\(D\equiv0\pmod4\) and \(s\) odd.  This again points toward the infinity chart;
it is not a contradiction by itself.

---

## Recommendation for the Lean proof

A good Lean shape is:

1. Normalize denominators: \(u=A/B^2\), \(w=C/B^3\), \(\gcd(A,B)=1\).
2. Handle zero factors separately.
3. Use the 2-isogeny-style descent rather than the full three-factor split.
4. Use `native_decide` for the genuinely empty local branches:
   * N=14: kill \(d=-1\) and \(d=2\) modulo \(3\) or with the 2-adic alternatives
     mod \(4\), mod \(8\).
   * N=16: use mod \(3\) as a chart filter, but do not expect it to kill both
     quartic branches globally.
5. Finish the surviving branches by a non-local argument: either a second descent,
   an infinite descent, or the already-known rank-zero/Mordell-Weil computation.

So the answer is: **yes for the empty descent branches, but no as a standalone
point-enumeration strategy**.  The split N=14 curve gives excellent small-prime
obstructions, especially \(p=3\) and the 2-adic checks.  The N=16 equation as
written is not split, and its useful local prime is mostly \(p=3\), but it only
forces reduction into the known/infinity charts rather than proving global
nonexistence.
