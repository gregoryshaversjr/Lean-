# Q1974 (dm1): N=12 split-cubic sign and squareclass descent

Curve:

    E: w^2 = u^3 - u^2 - 4u + 4 = (u - 1)(u - 2)(u + 2).

Known affine rational points:

    (-2,0), (1,0), (2,0), (0,+/-2), (4,+/-6).

With

    u = X / Z^2,
    w = Y / Z^3,
    gcd(X,Z) = 1,

we get

    Y^2 = (X - Z^2)(X - 2Z^2)(X + 2Z^2).

Set

    F1  = X - Z^2,
    F2  = X - 2Z^2,
    Fm2 = X + 2Z^2.

## 0. Important correction: the factors are not pairwise coprime

The statement "the three factors are pairwise coprime because their differences
are Z^2, 3Z^2, 4Z^2" is not correct.  The primitive condition kills primes
coming from Z, but it does not kill primes already dividing the root differences.

The correct gcd bounds are

    gcd(F1,F2)  = 1,
    gcd(F1,Fm2) | 3,
    gcd(F2,Fm2) | 4.

Indeed:

    F1 - F2   = Z^2,
    Fm2 - F1  = 3Z^2,
    Fm2 - F2  = 4Z^2.

For the first difference, any common prime divides Z and then also X, contrary
to gcd(X,Z)=1.  For the second and third differences, the primes 3 and 2 can
remain.

This is not a cosmetic issue.  The known rational point u=0 gives

    (F1,F2,Fm2) = (-1,-2,2),

and the known rational point u=4 gives

    (F1,F2,Fm2) = (3,2,6).

So the factors are not each just +/- a square.  A sign-only split would miss
actual rational points.

## 1. If one tracks only signs, how many sign assignments are there?

If we temporarily ignore the 2 and 3 squareclasses, and write

    F1  = e1 a^2,
    F2  = e2 b^2,
    Fm2 = e3 c^2,

with ei in {+1,-1}, then the product being a square forces

    e1 e2 e3 = +1.

So there are four algebraic sign assignments:

    (+++), (+--), (-+-), (--+).

However, since Z != 0 in the affine denominator normalization,

    F2 < F1 < Fm2.

This real ordering immediately rules out (+--) and (-+-).  Thus only two
nonzero sign patterns are compatible with the order:

    (+++)   and   (--+).

The zero-factor cases must be split off separately:

    F1 = 0   gives u = 1,
    F2 = 0   gives u = 2,
    Fm2 = 0  gives u = -2.

## 2. The sign-only Pell-like equations

For a sign triple (e1,e2,e3), the simultaneous equations are

    e1 a^2 - e2 b^2 = Z^2,
    e3 c^2 - e1 a^2 = 3 Z^2,
    e3 c^2 - e2 b^2 = 4 Z^2.

Explicitly:

### (+++)

    a^2 - b^2 = Z^2,
    c^2 - a^2 = 3 Z^2,
    c^2 - b^2 = 4 Z^2.

This contains the root u=2 in the degenerate subcase b=0:

    (a,b,c,Z) = (+/-1, 0, +/-2, +/-1).

### (+--)

    a^2 + b^2 = Z^2,
    -c^2 - a^2 = 3 Z^2,
    -c^2 + b^2 = 4 Z^2.

The second equation is impossible over the integers for Z != 0.

### (-+-)

    -a^2 - b^2 = Z^2,
    -c^2 + a^2 = 3 Z^2,
    -c^2 - b^2 = 4 Z^2.

The first equation is impossible over the integers for Z != 0.

### (--+)

    b^2 - a^2 = Z^2,
    c^2 + a^2 = 3 Z^2,
    c^2 + b^2 = 4 Z^2.

This is the only other real sign pattern.  But the sign-only system is not the
right descent object for the N=12 curve, because it ignores the unavoidable 2
and 3 squareclasses.

## 3. Correct squareclass split

After removing the zero factors, the correct finite descent has

    F1  = d1 r^2,
    F2  = d2 s^2,
    Fm2 = d3 t^2,

where

    d1 in {+/-1, +/-3},
    d2 in {+/-1, +/-2},
    d3 = d1*d2 in Q*/Q*^2.

The real ordering F2 < F1 < Fm2 leaves the cases where d1 and d2 have the same
sign.  Thus there are eight actual squareclass cases:

    (d1,d2,d3) =
      ( 1,  1, 1),
      ( 1,  2, 2),
      ( 3,  1, 3),
      ( 3,  2, 6),
      (-1, -1, 1),
      (-1, -2, 2),
      (-3, -1, 3),
      (-3, -2, 6).

For every case the equations are

    d1 r^2 - d2 s^2 = Z^2,
    d3 t^2 - d1 r^2 = 3 Z^2,
    d3 t^2 - d2 s^2 = 4 Z^2.

The third equation follows from the first two, but it is often convenient to
include it in a native_decide search.

Equivalently, X is recovered by

    X = Z^2 + d1 r^2 = 2Z^2 + d2 s^2 = -2Z^2 + d3 t^2.

## 4. Explicit equations in the eight squareclass cases

### Case A: (d1,d2,d3) = (1,1,1)

    r^2 - s^2 = Z^2,
    t^2 - r^2 = 3 Z^2,
    t^2 - s^2 = 4 Z^2.

Contains the root u=2, with s=0.

### Case B: (d1,d2,d3) = (1,2,2)

    r^2 - 2s^2 = Z^2,
    2t^2 - r^2 = 3 Z^2,
    2t^2 - 2s^2 = 4 Z^2.

No primitive solution modulo 8.

### Case C: (d1,d2,d3) = (3,1,3)

    3r^2 - s^2 = Z^2,
    3t^2 - 3r^2 = 3 Z^2,
    3t^2 - s^2 = 4 Z^2.

No primitive solution modulo 3.  Modulo 3, the first equation gives

    -s^2 = Z^2,

so s and Z are both divisible by 3.  Then X = Z^2 + 3r^2 is also divisible by 3,
contradicting gcd(X,Z)=1.

### Case D: (d1,d2,d3) = (3,2,6)

    3r^2 - 2s^2 = Z^2,
    6t^2 - 3r^2 = 3 Z^2,
    6t^2 - 2s^2 = 4 Z^2.

Contains the known point u=4, with

    (r,s,t,Z) = (+/-1,+/-1,+/-1,+/-1).

### Case E: (d1,d2,d3) = (-1,-1,1)

    -r^2 + s^2 = Z^2,
    t^2 + r^2 = 3 Z^2,
    t^2 + s^2 = 4 Z^2.

No primitive solution modulo 4.

### Case F: (d1,d2,d3) = (-1,-2,2)

    -r^2 + 2s^2 = Z^2,
    2t^2 + r^2 = 3 Z^2,
    2t^2 + 2s^2 = 4 Z^2.

Contains the known point u=0, with

    (r,s,t,Z) = (+/-1,+/-1,+/-1,+/-1).

### Case G: (d1,d2,d3) = (-3,-1,3)

    -3r^2 + s^2 = Z^2,
    3t^2 + 3r^2 = 3 Z^2,
    3t^2 + s^2 = 4 Z^2.

Contains zero-factor/root degeneracies.  For example u=-2 has t=0, and u=1
has r=0 in this squareclass closure.

### Case H: (d1,d2,d3) = (-3,-2,6)

    -3r^2 + 2s^2 = Z^2,
    6t^2 + 3r^2 = 3 Z^2,
    6t^2 + 2s^2 = 4 Z^2.

No primitive solution modulo 3.  Modulo 3, the first equation gives

    -s^2 = Z^2,

so s and Z are both divisible by 3.  Then X = Z^2 - 3r^2 is also divisible by 3,
contradicting gcd(X,Z)=1.

## 5. native_decide summary

A useful finite check is not the sign-only four-case split, but the eight-case
squareclass split above.  With the primitive local condition

    not (Z == 0 mod p and X == 0 mod p),

where

    X = Z^2 + d1 r^2,

native_decide can certify these local obstructions:

| case | local obstruction |
|---|---|
| (1,2,2) | no primitive solution mod 8 |
| (3,1,3) | no primitive solution mod 3, also mod 4 |
| (-1,-1,1) | no primitive solution mod 4 |
| (-3,-2,6) | no primitive solution mod 3, also mod 8 |

The surviving cases are exactly the cases containing the known rational points
or root degeneracies:

| case | surviving known point/charts |
|---|---|
| (1,1,1) | root u=2 |
| (3,2,6) | point u=4, w=+/-6 |
| (-1,-2,2) | point u=0, w=+/-2 |
| (-3,-1,3) | roots u=-2 and u=1 in the zero-factor closures |

Thus small-prime native_decide is very useful for pruning the empty branches,
but it is not by itself a complete enumeration proof.  A branch containing an
actual rational point has local points modulo every modulus, so no branch-level
local obstruction can kill it.

## 6. Recommended proof shape for Lean

1. Normalize denominators:

       u = X/Z^2,
       w = Y/Z^3,
       gcd(X,Z)=1.

2. Split off zero factors immediately:

       X = Z^2    -> u = 1,
       X = 2Z^2   -> u = 2,
       X = -2Z^2  -> u = -2.

3. For the nonzero-factor case, use the correct squareclass split with 2 and 3:

       F1  = d1 r^2,   d1 in {+/-1,+/-3},
       F2  = d2 s^2,   d2 in {+/-1,+/-2},
       Fm2 = d1*d2*t^2.

4. Use native_decide to kill the four locally impossible branches listed above.

5. Finish the surviving branches by explicit classification, or by a 2-descent /
   rank-zero / torsion computation on the elliptic curve itself.

Bottom line: there are four sign assignments if one ignores 2 and 3, but that
split is not valid for this curve.  The correct split has eight squareclass
cases.  Small-prime native_decide kills four of them, while the other four are
precisely the branches containing the known points or root degeneracies.  A
complete Lean proof still needs classification of the surviving branches, or a
2-descent/Mordell-Weil computation for E(Q).