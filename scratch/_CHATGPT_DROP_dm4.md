# Q2054 (dm4): finite substitute for the Weil-pairing obstruction?

Question: for the Mazur-over-`Q` proof we only need

```text
m ∈ {3,4,5,6,7,8,9,10,12}.
```

Can we avoid coding the full Weil pairing by a finite Hasse-bound computation proving

```text
E[m] fully rational over Q  =>  Q contains a primitive m-th root of unity?
```

## Bottom line

For these `m`, there is a finite `m`-case check *after* the usual structural input, but the proposed Hasse-table argument is not a complete replacement for the Weil pairing.

The Hasse idea proves only:

```text
if E has good reduction at one of some finite list of primes, then full rational E[m] is impossible.
```

It does **not** prove the universal statement over `Q`, because the curve may have bad reduction at every prime in any fixed finite list. Thus a fixed finite Hasse computation cannot close the proof unless it is supplemented by another theorem forcing one of the checked primes to be good. That supplemental theorem is essentially a different form of the Weil-pairing/cyclotomic determinant obstruction.

So for coding, the recommended route is:

1. keep/use the structural lemma from the Weil pairing, or equivalently the determinant/cyclotomic-character lemma;
2. close the Mazur-specific `m` range by a finite computation over the above nine values.

## Correcting the `m = 3`, `p = 2` sample

Assume `E[3](Q) = (Z/3Z)^2` and `E` has good reduction at `2`. Since `2 ∤ 3`, specialization injects the rational `3`-torsion into `E(F_2)`, so

```text
9 ∣ #E(F_2).
```

Write `#E(F_2) = 2 + 1 - a_2 = 3 - a_2`. Hasse gives

```text
|a_2| ≤ 2 sqrt(2) < 3,
```

so `a_2 ∈ {-2,-1,0,1,2}`. But `9 ∣ 3 - a_2` would force `a_2 = 3 - 9k`; near the Hasse range the only candidates are `a_2 = 3` and `a_2 = -6`, both outside the range. Equivalently, Hasse gives `1 ≤ #E(F_2) ≤ 5`, so no positive multiple of `9` can occur.

Thus `p = 2` rules out full rational `3`-torsion **only for curves with good reduction at 2**. If the hypothetical curve is bad at `2`, this argument says nothing.

## What the finite Hasse computation actually gives

For good `p ∤ m`, full rational `E[m]` gives an injection

```text
E[m](Q) ↪ E(F_p),
```

hence

```text
m^2 ∣ #E(F_p).
```

With `#E(F_p) = p + 1 - a_p` and `|a_p| ≤ 2 sqrt(p)`, the Hasse-only obstruction at `p` is the finite check

```text
there is no integer k ≥ 1 with |k m^2 - (p+1)| ≤ 2 sqrt(p),
```

or, without square roots,

```text
(k m^2 - (p+1))^2 ≤ 4p.
```

For fixed `m`, there are only finitely many obstructing primes: once `4 sqrt(p) > m^2`, every interval of length `> m^2` contains a multiple of `m^2`.

A direct computation gives the following obstructing primes `p ∤ m`.

| `m` | `m^2` | number of obstructing primes | max obstructing prime | obstructing primes |
|---:|---:|---:|---:|---|
| 3 | 9 | 1 | 2 | `[2]` |
| 4 | 16 | 3 | 7 | `[3, 5, 7]` |
| 5 | 25 | 5 | 13 | `[2, 3, 7, 11, 13]` |
| 6 | 36 | 8 | 53 | `[5, 7, 11, 13, 17, 19, 23, 53]` |
| 7 | 49 | 14 | 79 | `[2, 3, 5, 11, 13, 17, 19, 23, 29, 31, 67, 71, 73, 79]` |
| 8 | 64 | 22 | 223 | `[3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 83, 89, 97, 101, 103, 157, 163, 223]` |
| 9 | 81 | 33 | 283 | `[2, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 101, 103, 107, 109, 113, 127, 131, 137, 191, 193, 197, 199, 211, 277, 281, 283]` |
| 10 | 100 | 43 | 547 | `[3, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 127, 131, 137, 139, 149, 151, 157, 163, 167, 233, 239, 241, 251, 257, 263, 337, 347, 349, 353, 359, 443, 449, 547]` |
| 12 | 144 | 75 | 1223 | `[5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 251, 331, 337, 347, 349, 353, 359, 367, 373, 379, 383, 389, 479, 487, 491, 499, 503, 509, 521, 523, 631, 641, 643, 647, 653, 659, 661, 787, 797, 929, 937, 941, 1223]` |

This table is useful as a sanity check, but it does not prove the desired theorem. It proves a contradiction only if at least one listed prime is a good-reduction prime for `E`.

## Why the fixed-prime Hasse table cannot close the proof

No finite set of rational primes is guaranteed to contain a good-reduction prime for an arbitrary elliptic curve over `Q`.

For example, given any finite set `S`, choose a nonzero integer `D` divisible by all primes in `S` other than possibly `2` and `3`, and consider

```text
E_D : y^2 = x^3 + D.
```

Its discriminant is

```text
Δ = -432 D^2,
```

so `E_D` has bad reduction at every prime in `S` after choosing `D` as above. Therefore a proof that only checks a fixed finite list of good primes has a logical gap: the hypothetical curve could be bad at all those primes, and the Hasse divisibility test would never fire.

This does not produce a counterexample with full rational `m`-torsion; such a counterexample should not exist. It only shows that the proposed proof method is incomplete unless another input rules out the “bad at all checked primes” escape.

## The small finite computation that *does* fit the Mazur proof

The usual Weil-pairing argument is short and uniform:

* If `E[m]` is fully rational, choose a `Z/mZ`-basis `P,Q` of `E[m]` consisting of rational points.
* The Weil pairing value `e_m(P,Q)` is a primitive `m`-th root of unity.
* By Galois equivariance and rationality of `P,Q`, this value is fixed by `Gal(Qbar/Q)`, hence lies in `Q`.
* But the only roots of unity in `Q` are `±1`, so `Q` contains a primitive `m`-th root only for `m ≤ 2`.

For the Mazur-specific list this final step is just the finite check

```text
m ∈ {3,4,5,6,7,8,9,10,12}  =>  2 < m,
```

so no primitive `m`-th root of unity lies in `Q`.

## Equivalent determinant/Frobenius version

There is also a Frobenius determinant formulation, but it is morally the same cyclotomic obstruction.

If `E[m]` is fully rational, then for every good prime `p ∤ m`, Frobenius acts trivially on `E[m]`. Therefore

```text
det(Frob_p | E[m]) ≡ 1 mod m.
```

On the other hand, the determinant of Frobenius on `E[m]` is

```text
p mod m,
```

so every good `p ∤ m` would satisfy

```text
p ≡ 1 mod m.
```

But the bad primes are finite. Given the finite bad set `S`, put

```text
A = m * product_{q in S} q.
```

Any prime divisor `p` of `A - 1` is outside `S` and does not divide `m`. If all such prime divisors were `1 mod m`, then `A - 1` would be `1 mod m`; but `A - 1 ≡ -1 mod m`, impossible for `m > 2`. Hence some good prime has `p ≠ 1 mod m`, contradiction.

This proof avoids an explicit statement about primitive roots of unity, but the determinant formula is exactly the same cyclotomic content as the Weil pairing. It is not the finite Hasse table.

## Coding recommendation

Do **not** use the Hasse obstruction table as the main proof of the Weil-pairing step. It is only a good-reduction sanity check and cannot handle the finite-bad-prime escape.

For `dm4`, the clean coding target should be one of:

```text
full_rational_torsion_implies_primitive_root
```

via the Weil pairing, or

```text
full_rational_torsion_implies_frob_det_trivial
```

plus the elementary finite-bad-prime argument above.

Then dispatch the Mazur-specific values by finite evaluation over

```text
{3,4,5,6,7,8,9,10,12}.
```

If a temporary axiom is needed, it should be scoped to exactly this bridge, not to the Hasse table:

```text
axiom full_rational_E_m_over_Q_implies_mu_m_Q
  : E[m](Q) = (Z/mZ)^2 -> ∃ ζ : Q, IsPrimitiveRoot ζ m
```

and the small-`m` contradiction should be closed by the finite fact that `Q` has no primitive `m`-th roots for the nine listed `m`.
