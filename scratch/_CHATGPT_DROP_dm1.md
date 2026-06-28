# Q1970 (dm1): N=12 split-cubic descent notes

Curve:

    E: w^2 = u^3 - u^2 - 4u + 4 = (u - 1)(u - 2)(u + 2).

Known affine rational points:

    (-2,0), (1,0), (2,0), (0,+/-2), (4,+/-6),

plus the point at infinity.  This is compatible with the stated LMFDB data:
24.a1, rank 0, MW = Z/4 x Z/2, so 8 rational points total and 7 affine.

## Normalization

Use the usual denominator normalization

    u = X / Z^2,
    w = Y / Z^3,
    gcd(X,Z) = 1.

Then

    Y^2 = (X - Z^2)(X - 2Z^2)(X + 2Z^2).

Write

    F1  = X - Z^2,
    F2  = X - 2Z^2,
    Fm2 = X + 2Z^2.

Important correction: the three factors are not literally pairwise coprime in
all primitive cases.  Rather,

    gcd(F1,F2)  = 1,
    gcd(F1,Fm2) | 3,
    gcd(F2,Fm2) | 4.

So the only possible shared primes are the primes dividing root differences,
namely 2 and 3.

## Full split squareclass system

Away from the zero-factor cases u = 1, 2, -2, the split-cubic factorization gives
squareclasses

    F1  = d1 r^2,
    F2  = d2 s^2,
    Fm2 = d3 t^2,

with

    d1 in {+/-1, +/-3},
    d2 in {+/-1, +/-2},
    d3 = d1*d2 in Q*/Q*^2, so d3 in {+/-1, +/-2, +/-3, +/-6}.

The corresponding full 2-covering is an intersection of quadrics:

    d1 r^2 - d2 s^2 = Z^2,
    d3 t^2 - d1 r^2 = 3 Z^2,

or equivalently

    d3 t^2 - d2 s^2 = 4 Z^2.

This is the natural shape when all three roots are rational.  It is closer to a
full rational-2-torsion descent than to the N=10 single-quartic obstruction.

## Binary quartics from grouping one factor against the other two

There are three natural binary-quartic projections.

### 1. Isolate F1 = X - Z^2

Set

    X - Z^2 = d r^2,
    (X - 2Z^2)(X + 2Z^2) = d y^2,

with d in {+/-1, +/-3}.  Since X = Z^2 + d r^2, the quartic is

    Q1(d):  d y^2 = d^2 r^4 + 2 d r^2 Z^2 - 3 Z^4,
            d in {+/-1, +/-3}.

This is the quartic family from the two-factor split

    (X - Z^2)(X^2 - 4Z^4).

All four d-branches are already soluble from known points:

    d = -3  gives u = -2,
    d = -1  gives u = 0,
    d =  1  gives u = 2,
    d =  3  gives u = 4.

The remaining root u = 1 is the zero-factor case F1 = 0.

### 2. Isolate F2 = X - 2Z^2

Set

    X - 2Z^2 = d r^2,
    (X - Z^2)(X + 2Z^2) = d y^2,

with d in {+/-1, +/-2}.  Since X = 2Z^2 + d r^2, the quartic is

    Q2(d):  d y^2 = d^2 r^4 + 5 d r^2 Z^2 + 4 Z^4,
            d in {+/-1, +/-2}.

Again this is not an all-empty family.  For instance d = -2 contains u = 0,
and d = 2 contains u = 4.  The zero-factor case F2 = 0 is u = 2.

### 3. Isolate Fm2 = X + 2Z^2

Set

    X + 2Z^2 = d r^2,
    (X - Z^2)(X - 2Z^2) = d y^2,

with d in {+/-1, +/-2, +/-3, +/-6}.  Since X = -2Z^2 + d r^2, the quartic is

    Qm2(d): d y^2 = d^2 r^4 - 7 d r^2 Z^2 + 12 Z^4,
            d in {+/-1, +/-2, +/-3, +/-6}.

The positive branches d = 1,2,3,6 already occur from the known points
u = 2,0,1,4 respectively.  The zero-factor case Fm2 = 0 is u = -2.

## Can the proof enumerate points by proving the quartics have no non-trivial solutions?

Not in the same way as the N=10 obstruction.

For N=10, the normalization and coprime factorization leave a quartic whose bad
branches can be killed by finite congruence checks.  For N=12, the split cubic
puts the proof in full rational-2-torsion descent territory.  The quartic covers
above are not all empty.  In the Q1 family, every allowed squareclass d in
{+/-1,+/-3} is soluble, because each branch contains one of the known rational
points listed above.

Therefore a local obstruction proof cannot simply show that each quartic has no
solutions.  The correct target is either:

1. prove each surviving quartic branch has only the primitive solutions
   corresponding to the known points; or
2. do a 2-descent on E itself, prove rank 0, compute the torsion subgroup
   E(Q) = Z/4 x Z/2, and then read off the 7 affine points.

For Lean, option 2 is conceptually cleaner if enough elliptic-curve/MW machinery
is available.  If not, option 1 is still possible, but the lemmas are quartic
point-classification lemmas, not local nonexistence lemmas.

## Suggested Lean skeleton

1. Normalize denominators: u = X/Z^2, w = Y/Z^3, gcd(X,Z)=1.
2. Split off zero factors: X = Z^2, X = 2Z^2, X = -2Z^2, yielding u = 1,2,-2.
3. Prove the gcd lemmas:

       gcd(F1,F2) = 1,
       gcd(F1,Fm2) | 3,
       gcd(F2,Fm2) | 4.

4. Use either the full split squareclass system

       F1 = d1 r^2, F2 = d2 s^2, Fm2 = d3 t^2,

   or one quartic projection, especially

       d y^2 = d^2 r^4 + 2 d r^2 Z^2 - 3 Z^4,
       d in {+/-1, +/-3}.

5. Finish by showing the surviving branches give only u = 0 and u = 4, together
   with the three zero-factor roots; or replace this with a rank-zero/torsion
   computation from a 2-descent on E.

Bottom line: the binary quartics are Q1, Q2, and Qm2 above.  They are useful
for organizing the descent, but N=12 should not be treated as a proof that every
quartic is locally impossible.  Because the cubic is fully split, the natural
method is full 2-descent or explicit classification of the soluble quartic
covers.