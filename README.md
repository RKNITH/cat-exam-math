# 📐 CAT MATHEMATICS — COMPLETE MASTER GUIDE
## 2200+ Formulas, Concepts, Theories & Short Tricks

> **Coverage**: Number System | Arithmetic | Algebra | Geometry | Mensuration | Trigonometry | Modern Math | Data Interpretation  
> **Level**: Beginner to Advanced | CAT / XAT / SNAP / GMAT / NMAT Ready

---

# TABLE OF CONTENTS

1. [Number System](#1-number-system)
2. [LCM and HCF](#2-lcm-and-hcf)
3. [Divisibility Rules](#3-divisibility-rules)
4. [Remainders](#4-remainders)
5. [Surds and Indices](#5-surds-and-indices)
6. [Logarithms](#6-logarithms)
7. [Percentages](#7-percentages)
8. [Profit, Loss and Discount](#8-profit-loss-and-discount)
9. [Simple Interest](#9-simple-interest)
10. [Compound Interest](#10-compound-interest)
11. [Ratio and Proportion](#11-ratio-and-proportion)
12. [Mixtures and Allegations](#12-mixtures-and-allegations)
13. [Time, Speed and Distance](#13-time-speed-and-distance)
14. [Time and Work](#14-time-and-work)
15. [Pipes and Cisterns](#15-pipes-and-cisterns)
16. [Linear Equations](#16-linear-equations)
17. [Quadratic Equations](#17-quadratic-equations)
18. [Progressions (AP, GP, HP)](#18-progressions)
19. [Polynomials and Functions](#19-polynomials-and-functions)
20. [Inequalities](#20-inequalities)
21. [Permutations and Combinations](#21-permutations-and-combinations)
22. [Probability](#22-probability)
23. [Set Theory](#23-set-theory)
24. [Geometry — Lines and Angles](#24-geometry--lines-and-angles)
25. [Triangles](#25-triangles)
26. [Quadrilaterals](#26-quadrilaterals)
27. [Circles](#27-circles)
28. [Coordinate Geometry](#28-coordinate-geometry)
29. [Mensuration — 2D](#29-mensuration--2d)
30. [Mensuration — 3D](#30-mensuration--3d)
31. [Trigonometry](#31-trigonometry)
32. [Heights and Distances](#32-heights-and-distances)
33. [Clocks and Calendars](#33-clocks-and-calendars)
34. [Data Interpretation Tricks](#34-data-interpretation-tricks)
35. [Miscellaneous Shortcuts](#35-miscellaneous-shortcuts)

---

# 1. NUMBER SYSTEM

## 1.1 Classification of Numbers

- **Natural Numbers (N)**: 1, 2, 3, 4, … (positive integers)
- **Whole Numbers (W)**: 0, 1, 2, 3, … (natural numbers + 0)
- **Integers (Z)**: …, -3, -2, -1, 0, 1, 2, 3, …
- **Rational Numbers (Q)**: p/q where p, q ∈ Z, q ≠ 0
- **Irrational Numbers**: Cannot be expressed as p/q (e.g., √2, π, e)
- **Real Numbers (R)**: Rational ∪ Irrational
- **Complex Numbers**: a + bi where i = √(−1)
- **Prime Numbers**: Exactly 2 factors: 1 and itself
- **Composite Numbers**: More than 2 factors
- **Co-prime Numbers**: gcd(a, b) = 1
- **Twin Primes**: Primes differing by 2 (e.g., 11, 13)
- **Perfect Numbers**: Sum of proper divisors = number itself (6, 28, 496)

## 1.2 Properties of Zero and One

- 0 is neither prime nor composite
- 1 is neither prime nor composite
- 2 is the only even prime number
- Every prime > 3 is of the form 6k ± 1

## 1.3 Number of Digits

| Range | Digits |
|-------|--------|
| 1–9 | 1 digit |
| 10–99 | 2 digits |
| 100–999 | 3 digits |
| 10^(n-1) to 10^n - 1 | n digits |

## 1.4 Counting Digits in a Series

- Digits in 1 to 9: 9 × 1 = 9
- Digits in 1 to 99: 9 + 90×2 = 189
- Digits in 1 to 999: 189 + 900×3 = 2889
- Digits in 1 to n: Calculate by range-wise addition

## 1.5 Tests for Prime Numbers

To check if n is prime, test divisibility by all primes ≤ √n.

- If none divide n, then n is prime.
- Primes up to 100: 2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97

## 1.6 Number of Factors (Divisors)

If n = p₁^a × p₂^b × p₃^c × …, then:

```
τ(n) = (a+1)(b+1)(c+1)…
```

**Examples**:
- 12 = 2² × 3¹ → τ(12) = (2+1)(1+1) = 6 → factors: 1,2,3,4,6,12
- 360 = 2³ × 3² × 5 → τ(360) = 4 × 3 × 2 = 24

## 1.7 Sum of Factors

If n = p₁^a × p₂^b × p₃^c, then:

```
σ(n) = [(p₁^(a+1) - 1)/(p₁ - 1)] × [(p₂^(b+1) - 1)/(p₂ - 1)] × …
```

**Example**: n = 12 = 2² × 3
```
σ(12) = [(2³-1)/(2-1)] × [(3²-1)/(3-1)] = 7 × 4 = 28
```

## 1.8 Product of All Factors

```
Product of factors = n^(τ(n)/2)
```

## 1.9 Number of Even and Odd Factors

- **Odd factors**: Set power of 2 = 0. Count remaining combinations.
- **Even factors** = Total factors − Odd factors

## 1.10 Euler's Totient Function φ(n)

Numbers from 1 to n co-prime to n:

```
φ(n) = n × ∏(1 - 1/p) for all prime p dividing n
```

**Examples**:
- φ(6) = 6 × (1 - 1/2) × (1 - 1/3) = 2
- φ(12) = 12 × (1/2) × (2/3) = 4
- φ(p) = p − 1 for prime p
- φ(pⁿ) = pⁿ - pⁿ⁻¹

## 1.11 Perfect, Abundant, Deficient Numbers

- **Perfect**: σ(n) = 2n → e.g., 6, 28, 496
- **Abundant**: σ(n) > 2n → e.g., 12 (σ=28 > 24)
- **Deficient**: σ(n) < 2n → e.g., 8 (σ=15 < 16)

## 1.12 Goldbach's Conjecture (for reference)

Every even integer > 2 can be expressed as sum of two primes.
- 4 = 2+2, 6 = 3+3, 8 = 3+5, 10 = 3+7 or 5+5

## 1.13 Wilson's Theorem

For any prime p:
```
(p - 1)! ≡ -1 (mod p)
```

## 1.14 Fermat's Little Theorem

For prime p and integer a with gcd(a, p) = 1:
```
a^(p-1) ≡ 1 (mod p)
```

## 1.15 Unit Digit Patterns (Cyclicity)

| Base | Cycle | Pattern |
|------|-------|---------|
| 0 | 1 | Always 0 |
| 1 | 1 | Always 1 |
| 2 | 4 | 2,4,8,6 |
| 3 | 4 | 3,9,7,1 |
| 4 | 2 | 4,6 |
| 5 | 1 | Always 5 |
| 6 | 1 | Always 6 |
| 7 | 4 | 7,9,3,1 |
| 8 | 4 | 8,4,2,6 |
| 9 | 2 | 9,1 |

**Trick**: To find unit digit of aⁿ, divide n by cycle length and use remainder.

## 1.16 Consecutive Numbers

- Sum of n consecutive integers starting from a: na + n(n-1)/2
- Product of n consecutive integers is divisible by n!
- Among any n consecutive integers, exactly one is divisible by n
- n(n+1) is always even
- n(n+1)(n+2) is always divisible by 6
- n(n+1)(2n+1)/6 is always integer

## 1.17 Sums of Powers

```
1 + 2 + 3 + … + n = n(n+1)/2
1² + 2² + 3² + … + n² = n(n+1)(2n+1)/6
1³ + 2³ + 3³ + … + n³ = [n(n+1)/2]²
1⁴ + 2⁴ + … + n⁴ = n(n+1)(2n+1)(3n²+3n-1)/30
```

## 1.18 Sum of Odd and Even Numbers

```
Sum of first n odd numbers = n²
Sum of first n even numbers = n(n+1)
Sum of odd numbers from 1 to (2n-1) = n²
```

## 1.19 Important Number Tricks

- **Trick 1**: n³ - n = n(n-1)(n+1) is divisible by 6
- **Trick 2**: n⁵ - n is divisible by 30
- **Trick 3**: n² - 1 = (n-1)(n+1)
- **Trick 4**: n² is always ≡ 0 or 1 (mod 4)
- **Trick 5**: n² is never ≡ 2 or 3 (mod 4)
- **Trick 6**: Any perfect square ends in 0,1,4,5,6,9 only
- **Trick 7**: A perfect square cannot end in 2,3,7,8

## 1.20 Rational and Irrational Operations

- Rational ± Rational = Rational
- Rational × Rational = Rational
- Irrational ± Irrational = May be rational or irrational
- Rational × Irrational = Irrational (if rational ≠ 0)
- √2 + √3 is irrational; √2 × √2 = 2 is rational

## 1.21 Absolute Value Properties

- |a| ≥ 0
- |a| = |-a|
- |ab| = |a||b|
- |a/b| = |a|/|b|
- |a + b| ≤ |a| + |b| (Triangle Inequality)
- ||a| - |b|| ≤ |a - b|

## 1.22 Floor and Ceiling Functions

- **Floor** ⌊x⌋: Greatest integer ≤ x
- **Ceiling** ⌈x⌉: Smallest integer ≥ x
- ⌊x⌋ + ⌈x⌉ = 2x if x is integer, else 2⌊x⌋ + 1
- ⌊x + n⌋ = ⌊x⌋ + n for integer n
- ⌊x⌋ + ⌊x + 1/2⌋ = ⌊2x⌋ (Hermite's identity)

## 1.23 Factorial and Related

- n! = n × (n-1) × (n-2) × … × 1
- 0! = 1
- Trailing zeros in n! = ⌊n/5⌋ + ⌊n/25⌋ + ⌊n/125⌋ + …
- Power of prime p in n! = ⌊n/p⌋ + ⌊n/p²⌋ + ⌊n/p³⌋ + …

**Example**: Trailing zeros in 100! = 20 + 4 = 24

---

# 2. LCM AND HCF

## 2.1 Definitions

- **HCF (GCD)**: Largest number dividing all given numbers
- **LCM**: Smallest number divisible by all given numbers

## 2.2 Key Relationship

```
HCF × LCM = Product of two numbers (for exactly two numbers)
HCF(a,b) × LCM(a,b) = a × b
```

**Important**: This formula holds ONLY for two numbers.

## 2.3 Properties

- HCF(a, b) divides LCM(a, b)
- HCF(a, b) ≤ min(a, b)
- LCM(a, b) ≥ max(a, b)
- HCF of fractions = HCF of numerators / LCM of denominators
- LCM of fractions = LCM of numerators / HCF of denominators
- If HCF = one of the numbers, then it divides all others
- a divides b ⟺ HCF(a,b) = a ⟺ LCM(a,b) = b

## 2.4 HCF by Euclidean Algorithm

```
HCF(a, b) = HCF(b, a mod b) until remainder = 0
```
**Example**: HCF(48, 18):
- 48 = 2×18 + 12 → HCF(18,12)
- 18 = 1×12 + 6 → HCF(12,6)
- 12 = 2×6 + 0 → HCF = 6

## 2.5 LCM Methods

- **Prime Factorization**: LCM = product of highest powers of all primes
- **Division Method**: Divide by common prime factors

## 2.6 HCF for Multiple Numbers

```
HCF(a, b, c) = HCF(HCF(a, b), c)
```

## 2.7 LCM for Multiple Numbers

```
LCM(a, b, c) = LCM(LCM(a, b), c)
```

## 2.8 Co-prime Numbers

- gcd(a,b) = 1 → co-prime
- If gcd(a,b) = 1 → LCM(a,b) = a × b
- Consecutive integers are always co-prime
- Consecutive odd numbers may or may not be co-prime

## 2.9 Tricks for LCM/HCF Problems

**Trick 1**: If numbers leave same remainder r when divided by N, then N = HCF of differences.

**Trick 2**: Largest number that divides a, b, c leaving same remainder = HCF(a-b, b-c, a-c)

**Trick 3**: Largest number that divides a, b, c leaving remainders r₁, r₂, r₃ = HCF(a-r₁, b-r₂, c-r₃)

**Trick 4**: Smallest number divisible by a, b, c = LCM(a, b, c)

**Trick 5**: Smallest number that when divided by a, b, c leaves remainder r = LCM(a,b,c) + r

**Trick 6**: Smallest number that when divided by a, b, c leaves remainders (a-d), (b-d), (c-d) = LCM(a,b,c) - d

## 2.10 Bell Ringing / Meeting Problems

If bells ring every a, b, c seconds, they ring together after LCM(a, b, c) seconds.

## 2.11 Number of Pairs with given LCM/HCF

For HCF = H, write numbers as Ha, Hb where gcd(a,b) = 1.
Then LCM = Hab.

---

# 3. DIVISIBILITY RULES

## 3.1 Standard Divisibility Rules

| Divisor | Rule |
|---------|------|
| 2 | Last digit even (0,2,4,6,8) |
| 3 | Sum of digits divisible by 3 |
| 4 | Last 2 digits divisible by 4 |
| 5 | Last digit 0 or 5 |
| 6 | Divisible by both 2 and 3 |
| 7 | Remove last digit, subtract 2× it from rest. Repeat. |
| 8 | Last 3 digits divisible by 8 |
| 9 | Sum of digits divisible by 9 |
| 10 | Ends in 0 |
| 11 | Alternating sum of digits divisible by 11 |
| 12 | Divisible by both 3 and 4 |
| 13 | Add 4× last digit to rest. Repeat. |
| 14 | Divisible by both 2 and 7 |
| 15 | Divisible by both 3 and 5 |
| 16 | Last 4 digits divisible by 16 |
| 17 | Subtract 5× last digit from rest |
| 18 | Divisible by both 2 and 9 |
| 19 | Add 2× last digit to rest |
| 20 | Last 2 digits divisible by 20 (i.e., by 4, ends in 0) |
| 25 | Last 2 digits divisible by 25 (00, 25, 50, 75) |

## 3.2 Divisibility by 7 (Detailed)

Method: Double the last digit, subtract from rest.
- 161: 16 - 2×1 = 14 ✓ (divisible by 7)
- 364: 36 - 2×4 = 28 ✓

## 3.3 Divisibility by 11

Alternating sum: (odd-position digits) - (even-position digits)
- 1364: (1+6) - (3+4) = 7 - 7 = 0 ✓
- 121: (1+1) - 2 = 0 ✓

## 3.4 Composite Divisibility Rules

- Div by 15: div by 3 AND div by 5
- Div by 21: div by 3 AND div by 7
- Div by 35: div by 5 AND div by 7

## 3.5 Divisibility Shortcuts

- n² - 1 always div by 8 if n is odd
- n(n+1) always div by 2
- n(n+1)(n+2) always div by 6
- n(n+1)(n+2)(n+3) always div by 24
- n⁵ - n always div by 30
- n⁷ - n always div by 42
- For any prime p > 3, p² - 1 is divisible by 24

---

# 4. REMAINDERS

## 4.1 Basic Remainder Theorems

```
If a ≡ r₁ (mod n) and b ≡ r₂ (mod n), then:
(a + b) ≡ (r₁ + r₂) mod n
(a × b) ≡ (r₁ × r₂) mod n
(aᵏ) ≡ (r₁ᵏ) mod n
```

## 4.2 Chinese Remainder Theorem

If n₁, n₂, …, nk are pairwise co-prime, then the system:
```
x ≡ a₁ (mod n₁)
x ≡ a₂ (mod n₂)
…
```
has a unique solution modulo N = n₁ × n₂ × … × nk.

## 4.3 Remainder Tricks

**Trick 1**: Remainder when dividing by 9:
Remainder = Sum of digits of number (mod 9). If sum > 9, add digits again.

**Trick 2**: Remainder when dividing by 11:
Use alternating digit sum method.

**Trick 3**: For large powers:
- Find the cyclicity pattern of remainders
- Use Fermat's Little Theorem when modulus is prime
- Use Euler's theorem for general case

## 4.4 Euler's Theorem for Remainders

If gcd(a, m) = 1, then:
```
a^φ(m) ≡ 1 (mod m)
```

## 4.5 Pattern of Remainders (Cyclicity)

**Example**: Remainder of 2^100 / 7
- 2¹ mod 7 = 2
- 2² mod 7 = 4
- 2³ mod 7 = 1 (cycle = 3)
- 100 = 33×3 + 1 → 2^100 mod 7 = 2¹ mod 7 = 2

## 4.6 Remainder of Large Factorials

- n! mod k = 0 for n ≥ k (since n! contains k as factor)
- 100! mod 7 = 0 (since 100 > 7)

## 4.7 Negative Remainders

- -1 mod n = n - 1
- Use negative remainders when close to modulus

**Example**: 49^99 mod 50
= (-1)^99 mod 50 = -1 mod 50 = 49

## 4.8 Remainder Theorems for Polynomials

**Remainder Theorem**: f(x) divided by (x-a) leaves remainder f(a).

**Factor Theorem**: (x-a) is factor of f(x) iff f(a) = 0.

---

# 5. SURDS AND INDICES

## 5.1 Laws of Indices

```
aᵐ × aⁿ = aᵐ⁺ⁿ
aᵐ / aⁿ = aᵐ⁻ⁿ
(aᵐ)ⁿ = aᵐⁿ
(ab)ⁿ = aⁿbⁿ
(a/b)ⁿ = aⁿ/bⁿ
a⁰ = 1 (a ≠ 0)
a⁻ⁿ = 1/aⁿ
a^(m/n) = ⁿ√(aᵐ)
```

## 5.2 Properties of Surds

- √a × √b = √(ab)
- √a / √b = √(a/b)
- (√a)² = a
- √(a²) = |a|
- ⁿ√a = a^(1/n)
- ᵐ√(ⁿ√a) = ^(mn)√a

## 5.3 Rationalization of Surds

```
1/(a + √b) = (a - √b)/(a² - b)
1/(√a + √b) = (√a - √b)/(a - b)
1/(√a - √b) = (√a + √b)/(a - b)
1/(a + b√c) = (a - b√c)/(a² - b²c)
```

## 5.4 Simplification of Nested Surds

```
√(a + √b) = √x + √y where x + y = a, xy = b/4
√(a - √b) = √x - √y where x + y = a, xy = b/4
```

**Example**: √(7 + 4√3) = √(4 + 3 + 2×2×√3) = √4 + √3 = 2 + √3

## 5.5 Comparison of Surds

To compare ⁿ√a and ᵐ√b: raise both to power (mn).

**Example**: Compare ³√5 and ⁴√7
= ¹²√(5⁴) vs ¹²√(7³)
= ¹²√625 vs ¹²√343
= ³√5 > ⁴√7

## 5.6 Key Values

```
√2 ≈ 1.414
√3 ≈ 1.732
√5 ≈ 2.236
√6 ≈ 2.449
√7 ≈ 2.646
√10 ≈ 3.162
√11 ≈ 3.317
√13 ≈ 3.606
∛2 ≈ 1.26
∛3 ≈ 1.44
```

## 5.7 Important Identities

```
(√a + √b)(√a - √b) = a - b
(a + b)² = a² + 2ab + b²
(a - b)² = a² - 2ab + b²
a² - b² = (a+b)(a-b)
a³ + b³ = (a+b)(a²-ab+b²)
a³ - b³ = (a-b)(a²+ab+b²)
a³ + b³ + c³ - 3abc = (a+b+c)(a²+b²+c²-ab-bc-ca)
If a+b+c=0, then a³+b³+c³ = 3abc
```

---

# 6. LOGARITHMS

## 6.1 Definition

```
logₐ(b) = x ⟺ aˣ = b
```

- a > 0, a ≠ 1 (base condition)
- b > 0 (argument condition)
- log₁₀ is common logarithm (log)
- logₑ is natural logarithm (ln)

## 6.2 Laws of Logarithms

```
logₐ(mn) = logₐm + logₐn
logₐ(m/n) = logₐm - logₐn
logₐ(mⁿ) = n·logₐm
logₐ(ⁿ√m) = (1/n)·logₐm
logₐa = 1
logₐ1 = 0
log_(aⁿ)(m) = (1/n)·logₐm
```

## 6.3 Change of Base Formula

```
logₐb = logₓb / logₓa
logₐb = 1 / log_b(a)
logₐb × log_bc = logₐc
logₐb × log_bc × log_cd = logₐd
```

## 6.4 Important Values

```
log 2 ≈ 0.3010
log 3 ≈ 0.4771
log 5 ≈ 0.6990 (= 1 - log 2)
log 7 ≈ 0.8451
log 11 ≈ 1.0414
log 1 = 0
log 10 = 1
log 100 = 2
ln e = 1
ln 2 ≈ 0.693
```

## 6.5 Useful Derived Values

```
log 4 = 2 log 2 ≈ 0.602
log 6 = log 2 + log 3 ≈ 0.778
log 8 = 3 log 2 ≈ 0.903
log 9 = 2 log 3 ≈ 0.954
log 15 = log 3 + log 5 ≈ 1.176
log 25 = 2 log 5 ≈ 1.398
```

## 6.6 Number of Digits in aⁿ

```
Number of digits = ⌊n·logₐ(10)⌋ + 1 for base 10
= ⌊log₁₀(aⁿ)⌋ + 1
= ⌊n·log a⌋ + 1
```

## 6.7 Characteristic and Mantissa

```
log N = characteristic + mantissa
```
- Characteristic: integer part (can be negative)
- Mantissa: fractional part (always positive)
- If N > 1: characteristic = (number of digits) - 1
- If 0 < N < 1: characteristic = -(number of zeros after decimal) - 1

## 6.8 Logarithm Inequalities

- If a > 1: logₐ(x) > logₐ(y) ⟺ x > y
- If 0 < a < 1: logₐ(x) > logₐ(y) ⟺ x < y

## 6.9 CAT-Level Log Tricks

**Trick 1**: log(1 + 1/n) approaches 0 as n → ∞
**Trick 2**: 2^10 = 1024 ≈ 10³, so log₁₀2 ≈ 3/10
**Trick 3**: For comparison: logₐb vs logₐc: compare b and c
**Trick 4**: logₐb > 1 iff (a>1 and b>a) or (0<a<1 and b<a)

---

# 7. PERCENTAGES

## 7.1 Basic Formula

```
Percentage = (Value / Total) × 100
Value = (Percentage / 100) × Total
```

## 7.2 Percentage Change

```
Percentage Change = [(New - Old) / Old] × 100
Percentage Increase = [(Increase / Original)] × 100
Percentage Decrease = [(Decrease / Original)] × 100
```

## 7.3 Successive Percentage Changes

If a value changes by x%, then y%:
```
Net change = x + y + (xy/100) %
```

**Example**: +20% then -10%:
= 20 - 10 + (20×(-10)/100) = 10 - 2 = 8% net increase

## 7.4 Multiple Percentage Changes

For changes a%, b%, c%:
```
Final = Initial × (1 + a/100) × (1 + b/100) × (1 + c/100)
```

## 7.5 Percentage to Fraction Equivalents

| % | Fraction |
|---|----------|
| 10% | 1/10 |
| 12.5% | 1/8 |
| 16.67% | 1/6 |
| 20% | 1/5 |
| 25% | 1/4 |
| 33.33% | 1/3 |
| 37.5% | 3/8 |
| 40% | 2/5 |
| 50% | 1/2 |
| 60% | 3/5 |
| 62.5% | 5/8 |
| 66.67% | 2/3 |
| 75% | 3/4 |
| 80% | 4/5 |
| 87.5% | 7/8 |
| 90% | 9/10 |

## 7.6 Important Percentage Relations

```
If A is x% of B, then B is [100x/(100-x)]% more than A
If A is x% more than B, then B is [100x/(100+x)]% less than A
If price increases by x%, consumption should decrease by [100x/(100+x)]% to keep expenditure same
If price decreases by x%, consumption can increase by [100x/(100-x)]% to keep expenditure same
```

## 7.7 Population Growth/Decline

```
P(t) = P₀(1 + r/100)ⁿ (for growth)
P(t) = P₀(1 - r/100)ⁿ (for decline)
```

## 7.8 Percentage Tricks

**Trick 1**: x% of y = y% of x
**Trick 2**: To find 15% → find 10%, halve it for 5%, add them
**Trick 3**: To find 12.5% → divide by 8
**Trick 4**: To find 33.33% → divide by 3
**Trick 5**: 1% of any number → move decimal 2 places left
**Trick 6**: If A is a% of C and B is b% of C, then A/B = a/b

---

# 8. PROFIT, LOSS AND DISCOUNT

## 8.1 Basic Formulas

```
Profit = SP - CP
Loss = CP - SP
Profit% = (Profit/CP) × 100
Loss% = (Loss/CP) × 100
SP = CP × (1 + Profit%/100)
SP = CP × (1 - Loss%/100)
CP = SP / (1 + Profit%/100)
CP = SP / (1 - Loss%/100)
```

## 8.2 Marked Price and Discount

```
Discount = MP - SP
Discount% = (Discount/MP) × 100
SP = MP × (1 - Discount%/100)
MP = SP / (1 - Discount%/100)
```

## 8.3 Combined Profit/Loss with Discount

```
If article marked x% above CP and discount of y% given:
Net Profit/Loss% = x - y - xy/100
```

## 8.4 Double Discount

Two successive discounts d₁% and d₂%:
```
Effective discount = d₁ + d₂ - (d₁×d₂)/100
SP = MP × (1 - d₁/100) × (1 - d₂/100)
```

## 8.5 False Weight Trick

If trader claims to sell at CP but uses false weight:
```
Gain% = [(True weight - False weight) / False weight] × 100
```

## 8.6 Two Articles at Same SP

If two articles sold at same SP, one at x% profit and one at x% loss:
```
Overall Loss% = x²/100 (always a loss)
```

## 8.7 Selling at Loss/Gain to Reach Target

```
If selling at 10% loss, to make 20% profit, new SP = old SP × (110/90)
```

## 8.8 CP when two articles bought at different prices

If n articles bought at CP₁ and m articles at CP₂:
```
Average CP = (n×CP₁ + m×CP₂) / (n + m)
```

## 8.9 Important Relationships

```
SP/CP = (100 + P%) / 100
CP/SP = 100 / (100 + P%)
If profit% on CP = x, then profit% on SP = 100x/(100+x)
If profit% on SP = x, then profit% on CP = 100x/(100-x)
```

## 8.10 Goods Sold by Weight Tricks

If seller sells A grams but declares it as B grams (B > A):
```
Profit% = (B - A)/A × 100
```

If he buys at x/kg and sells at y/kg:
```
Overall profit% = [(y/x) × (B/A) - 1] × 100
```

---

# 9. SIMPLE INTEREST

## 9.1 Basic Formulas

```
SI = PNR / 100
A = P + SI = P(1 + NR/100)
P = (100 × SI) / (N × R)
R = (100 × SI) / (P × N)
N = (100 × SI) / (P × R)
```

Where P = Principal, N = Time (years), R = Rate (%)

## 9.2 Key Relationships

```
SI for 2 years = 2 × SI for 1 year (linear growth)
If sum doubles in n years at SI: R = 100/n
If sum triples in n years at SI: R = 200/n
Amount after n years = P(1 + nR/100)
```

## 9.3 SI Tricks

**Trick 1**: If a sum at r% SI amounts to A₁ in t₁ years and A₂ in t₂ years:
```
P = (A₁t₂ - A₂t₁)/(t₂ - t₁)
r = (A₁ - A₂)/[P(t₁ - t₂)] × 100
```

**Trick 2**: If SI for n years at r% = x, then SI for m years at s% = x × (ms/nr)

**Trick 3**: SI is always less than CI for same period > 1 year.

## 9.4 Equal Installments in SI

Annual installment to pay off P in n years at r% SI:
```
Installment = 100P / [100n + rn(n-1)/2]
```

---

# 10. COMPOUND INTEREST

## 10.1 Basic Formulas

```
A = P(1 + R/100)ⁿ (annually)
CI = A - P = P[(1 + R/100)ⁿ - 1]
```

## 10.2 Different Compounding Periods

```
Half-yearly: A = P(1 + R/200)^(2n)
Quarterly: A = P(1 + R/400)^(4n)
Monthly: A = P(1 + R/1200)^(12n)
Continuously: A = Pe^(rn) where r = R/100
```

## 10.3 Effective Annual Rate (EAR)

```
EAR = (1 + r/n)ⁿ - 1
```
where r = nominal rate, n = compounding frequency per year.

## 10.4 CI vs SI Difference

```
CI - SI for 2 years = P(R/100)²
CI - SI for 3 years = P(R/100)²(3 + R/100)
= P(R/100)²(R/100 + 3)
```

## 10.5 Population/Depreciation

```
Growth: P_n = P₀(1 + r/100)ⁿ
Decay: P_n = P₀(1 - r/100)ⁿ
If growing at r₁% and declining at r₂%: P_n = P₀(1 + r₁/100)(1 - r₂/100)
```

## 10.6 Rule of 72

```
Time to double at r% CI ≈ 72/r years
```
**Example**: At 8%, doubles in 72/8 = 9 years (approx)

## 10.7 Rule of 114

```
Time to triple at r% CI ≈ 114/r years
```

## 10.8 Present Value (PV)

```
PV = FV / (1 + r)ⁿ
```

## 10.9 Amount When Rates Differ Each Year

```
A = P × (1 + r₁/100) × (1 + r₂/100) × (1 + r₃/100)
```

## 10.10 CI Shortcut Table

| Years | CI (at r%) |
|-------|-----------|
| 1 | r% of P |
| 2 | 2r + r²/100 % of P |
| 3 | 3r + 3r²/100 + r³/10000 % of P |

---

# 11. RATIO AND PROPORTION

## 11.1 Basics

```
Ratio a:b = a/b
Equivalent ratio: a:b = ka:kb for any k ≠ 0
```

## 11.2 Types of Ratios

- **Duplicate ratio** of a:b → a²:b²
- **Triplicate ratio** of a:b → a³:b³
- **Sub-duplicate ratio** of a:b → √a:√b
- **Sub-triplicate ratio** of a:b → ∛a:∛b
- **Inverse ratio** of a:b → b:a
- **Compound ratio** of a:b and c:d → ac:bd

## 11.3 Proportion

```
a:b :: c:d ⟺ a/b = c/d ⟺ ad = bc
```

- a, d are extremes; b, c are means
- Product of extremes = Product of means

## 11.4 Mean Proportional

```
Mean proportional between a and b = √(ab)
Third proportional to a and b: a:b = b:x → x = b²/a
Fourth proportional to a,b,c: a:b = c:x → x = bc/a
```

## 11.5 Componendo-Dividendo

```
If a/b = c/d, then:
(a+b)/(a-b) = (c+d)/(c-d) [Componendo-Dividendo]
(a+b)/b = (c+d)/d [Componendo]
(a-b)/b = (c-d)/d [Dividendo]
```

## 11.6 K-Method (Equal Ratios)

```
If a/b = c/d = e/f = k, then:
k = (a+c+e)/(b+d+f) = (pa+qc+re)/(pb+qd+rf) for any p,q,r
```

## 11.7 Variation

- **Direct**: y ∝ x → y = kx
- **Inverse**: y ∝ 1/x → y = k/x
- **Joint**: z ∝ xy → z = kxy
- **Partial**: z = ax + by

## 11.8 Dividing in Ratios

Sum S divided in ratio a:b:c:
```
First share = S × a/(a+b+c)
Second share = S × b/(a+b+c)
Third share = S × c/(a+b+c)
```

## 11.9 Age Ratio Tricks

If ratio of ages is a:b now, and after n years is p:q, then:
```
Current ages are: an/(p-a) and bn/(p-a) ... solve linearly
```

## 11.10 Ratio of Mixtures

If A and B are mixed in ratio x:y and A has concentration p, B has concentration q:
```
Resultant concentration = (px + qy)/(x + y)
```

---

# 12. MIXTURES AND ALLEGATIONS

## 12.1 Alligation Rule

When two quantities of different concentrations/costs are mixed:
```
Ratio of quantities mixed = (C₂ - Cm) : (Cm - C₁)
```
Where C₁ < Cm < C₂

**Cross method (Alligation Cross)**:
```
    C₁        C₂
         Cm
  (C₂-Cm) : (Cm-C₁)
```

## 12.2 Mean Price Formula

```
Mean price = (Total cost) / (Total quantity)
```

## 12.3 Replacement of Liquid

After k replacements of volume v from container of volume V:
```
Amount remaining = V × (1 - v/V)^k
Concentration = (1 - v/V)^k
```

## 12.4 Multiple Containers

If from two containers A (a liters) and B (b liters) removed c liters from A and added to B:
```
New concentration of B = (b×CB + c×CA)/(b + c)
```

## 12.5 Weighted Average via Alligation

**Trick**: If group of n₁ people has average a₁ and group of n₂ has average a₂:
```
Combined average = (n₁a₁ + n₂a₂)/(n₁ + n₂)
n₁/n₂ = (a₂ - Ac) / (Ac - a₁)
```

## 12.6 Mixture of Three Items

For three items with costs C₁, C₂, C₃ mixed in ratio a:b:c:
```
Average cost = (aC₁ + bC₂ + cC₃)/(a + b + c)
```

---

# 13. TIME, SPEED AND DISTANCE

## 13.1 Basic Formula

```
Speed = Distance / Time
Distance = Speed × Time
Time = Distance / Speed
```

## 13.2 Unit Conversions

```
1 km/hr = 5/18 m/s
1 m/s = 18/5 km/hr = 3.6 km/hr
1 km = 1000 m
1 mile = 1.6 km ≈ 5280 feet
```

## 13.3 Average Speed

```
Average speed (equal distances) = 2xy/(x+y) [Harmonic Mean]
Average speed (equal times) = (x+y)/2 [Arithmetic Mean]
```

**Important**: If distances are equal, average speed is harmonic mean, NOT arithmetic mean.

## 13.4 Relative Speed

```
Same direction: Relative speed = |s₁ - s₂|
Opposite direction: Relative speed = s₁ + s₂
```

## 13.5 Trains

**Crossing a pole/person**: Time = Length of train / Speed
**Crossing a platform/bridge**: Time = (Length of train + Length of platform) / Speed
**Two trains crossing each other**:
- Opposite direction: Time = (L₁ + L₂) / (s₁ + s₂)
- Same direction: Time = (L₁ + L₂) / |s₁ - s₂|

## 13.6 Boats and Streams

```
Downstream speed = Boat speed + Stream speed = (u + v)
Upstream speed = Boat speed - Stream speed = (u - v)
Boat speed = (Downstream + Upstream) / 2
Stream speed = (Downstream - Upstream) / 2
```

**Distance ratio**: If boat goes d₁ downstream in t₁ and d₂ upstream in t₂:
```
(u+v)/(u-v) = (d₁/t₁)/(d₂/t₂)
```

## 13.7 Circular Track

Two people start from same point on circular track of length L:
```
Same direction: Meet after L/|s₁-s₂| time
Opposite direction: Meet after L/(s₁+s₂) time
```

## 13.8 Meeting Problems

Two people A and B start from P and Q towards each other:
```
Time to meet = PQ / (sA + sB)
After meeting:
(Time taken by A after meeting) / (Time taken by B after meeting) = sB/sA
Also: sA/sB = √(tB/tA) where tA, tB are times taken to complete journey alone
```

## 13.9 Problems on Races

If A gives B a start of d meters in a race of D meters:
```
Ratio of speeds = D : (D - d)
A beats B by d meters means when A runs D, B runs (D-d)
```

## 13.10 Escalator Problems

```
Escalator + Walking: Steps seen = N/r + N/t where r = rate of escalator, t = walking time
Effective steps climbed per unit time = Walking rate + Escalator rate
```

## 13.11 Chase and Catch

If A starts t minutes before B, and B runs at sB, A at sA (sB > sA):
```
Time for B to catch A = (sA × t) / (sB - sA)
```

## 13.12 TSD Table Method

| Case | Distance | Speed | Time |
|------|---------|-------|------|
| Same time | D₁, D₂ | S₁, S₂ | T = D₁/S₁ = D₂/S₂ |
| Same distance | D | S₁, S₂ | T₁ = D/S₁, T₂ = D/S₂ |
| Same speed | D₁, D₂ | S | T₁/T₂ = D₁/D₂ |

---

# 14. TIME AND WORK

## 14.1 Basic Formulas

```
If A does a work in n days: A's 1-day work = 1/n
If A and B together do in n days: Combined 1-day work = 1/n
Combined work = 1/A + 1/B = (A+B)/(AB)
Time together = AB/(A+B)
```

## 14.2 Efficiency

```
If A is k times as efficient as B:
A completes in n days, B completes in kn days
Their combined time = kn/(k+1)
```

## 14.3 Partial Work

```
Work done in t days by A = t × (1/nA) = t/nA
Remaining work = 1 - t/nA
```

## 14.4 Work with Breaks

If A and B work on alternate days starting with A:
- Pairs of days needed = floor(total work / (A+B)'s 2-day work)
- Check remaining work

## 14.5 Fractional Work Problems

```
(A+B)'s 1-day = 1/A + 1/B
(A+B+C)'s 1-day = 1/A + 1/B + 1/C
```

## 14.6 Leaving Before Completion

If A and B start together, B leaves after t days, A finishes in T total days:
```
A's work alone = 1 - t/nB → time = (1 - t/nB) × nA
Total time T = t + remaining time by A
```

## 14.7 MDH Formula (Man-Day-Hours)

```
M₁D₁H₁/W₁ = M₂D₂H₂/W₂
```
Where M = men, D = days, H = hours/day, W = work

## 14.8 Negative Work (Spoiling/Destructing)

```
Net work per day = Creation rate - Destruction rate
```

**Example**: A builds wall in 10 days, B destroys in 30 days:
Net = 1/10 - 1/30 = 3/30 - 1/30 = 2/30 = 1/15
Wall built in 15 days.

## 14.9 Work and Wages

```
Wages are distributed in proportion to work done
Wage of A / Wage of B = (Work by A) / (Work by B) = (Days × Efficiency of A) / (Days × Efficiency of B)
```

---

# 15. PIPES AND CISTERNS

## 15.1 Basic Formulas

```
Pipe A fills in a hours: Rate = +1/a per hour
Pipe B drains in b hours: Rate = -1/b per hour
Combined rate = 1/a - 1/b
Time to fill = ab/(b-a) if b > a
```

## 15.2 Multiple Pipes

```
Combined filling rate = 1/a + 1/b + 1/c - 1/d
(where d is draining pipe)
```

## 15.3 Cistern Already Partially Filled

```
If cistern is 1/3 full, remaining to fill = 2/3
Time to fill remaining = (2/3) / (combined filling rate)
```

## 15.4 Leak Problems

```
Without leak, fills in a hours
With leak, fills in b hours (b > a)
Leak empties in: ab/(b-a) hours
```

## 15.5 CAT Trick: Pipe Problems as Work Problems

All work formulas apply to pipes:
- Filling pipe = positive work
- Draining pipe = negative work

---

# 16. LINEAR EQUATIONS

## 16.1 General Form

```
ax + b = 0 → x = -b/a
ax + by = c (two variables)
```

## 16.2 System of Two Equations

```
a₁x + b₁y = c₁
a₂x + b₂y = c₂
```

**By Cramer's Rule**:
```
x = (c₁b₂ - c₂b₁)/(a₁b₂ - a₂b₁)
y = (a₁c₂ - a₂c₁)/(a₁b₂ - a₂b₁)
```

## 16.3 Conditions for Solutions

```
Unique solution: a₁/a₂ ≠ b₁/b₂
No solution: a₁/a₂ = b₁/b₂ ≠ c₁/c₂ (parallel lines)
Infinite solutions: a₁/a₂ = b₁/b₂ = c₁/c₂ (same line)
```

## 16.4 Age Problems Setup

Let present ages = x and y. Set up equations from conditions.

## 16.5 Number System Problems

Two-digit number with digits a, b: Value = 10a + b
Reversed = 10b + a
Sum of digits = a + b
Difference of number and reverse = 9(a-b)

## 16.6 Substitution and Elimination

- Substitution: Express one variable, substitute in other equation
- Elimination: Multiply equations to make one variable's coefficient equal, then add/subtract

---

# 17. QUADRATIC EQUATIONS

## 17.1 Standard Form

```
ax² + bx + c = 0 (a ≠ 0)
```

## 17.2 Quadratic Formula

```
x = [-b ± √(b² - 4ac)] / 2a
```

## 17.3 Discriminant (D)

```
D = b² - 4ac
D > 0: Two distinct real roots
D = 0: Two equal real roots (repeated root)
D < 0: Two complex conjugate roots
```

## 17.4 Vieta's Formulas

```
Sum of roots = α + β = -b/a
Product of roots = αβ = c/a
Difference of roots = α - β = √D/a = √(b²-4ac)/a
```

## 17.5 Formation of Quadratic

```
x² - (α+β)x + αβ = 0
```

## 17.6 Nature of Roots

- Rational roots: D is perfect square
- Irrational roots: D > 0, not perfect square
- For integer coefficients: irrational roots come in conjugate pairs

## 17.7 Common Roots

For a₁x² + b₁x + c₁ = 0 and a₂x² + b₂x + c₂ = 0 to have common root:
```
(a₁c₂ - a₂c₁)² = (a₁b₂ - a₂b₁)(b₁c₂ - b₂c₁)
```

## 17.8 Roots Transformation

| Original roots | New equation |
|----------------|--------------|
| α, β | x²-(α+β)x+αβ=0 |
| 1/α, 1/β | cx²+bx+a=0 |
| α+k, β+k | replace x with x-k |
| kα, kβ | replace x with x/k |
| α², β² | find sum and product of squares |
| -α, -β | replace x with -x |

## 17.9 Maximum/Minimum of Quadratic

```
f(x) = ax² + bx + c
Vertex at x = -b/2a
Maximum/Minimum value = c - b²/4a = (4ac - b²)/4a
```
- If a > 0: minimum at vertex (parabola opens upward)
- If a < 0: maximum at vertex (parabola opens downward)

## 17.10 Sign of Quadratic Expression

For ax² + bx + c:
- If a > 0 and D < 0: always positive
- If a < 0 and D < 0: always negative
- If D > 0: sign changes between roots

## 17.11 Important Quadratic Identities

```
(x + 1/x)² = x² + 1/x² + 2
(x - 1/x)² = x² + 1/x² - 2
x² + 1/x² = (x + 1/x)² - 2
x³ + 1/x³ = (x + 1/x)³ - 3(x + 1/x)
x³ - 1/x³ = (x - 1/x)³ + 3(x - 1/x)
```

---

# 18. PROGRESSIONS

## 18.1 Arithmetic Progression (AP)

```
a, a+d, a+2d, a+3d, … (d = common difference)
nth term: aₙ = a + (n-1)d
Sum of n terms: Sₙ = n/2 × [2a + (n-1)d] = n/2 × (first + last)
Middle term: For odd n terms, middle = (a + l)/2
```

## 18.2 AP Properties

```
Three numbers in AP: a-d, a, a+d (sum = 3a)
Four numbers in AP: a-3d, a-d, a+d, a+3d
Sum of n terms of AP: n × (average of AP)
If sum = 0 in AP: a = -(n-1)d/2
Any term = AM of its neighbors: aₙ = (aₙ₋₁ + aₙ₊₁)/2
```

## 18.3 Arithmetic Mean

```
AM of a, b = (a+b)/2
AM of a, b, c = (a+b+c)/3
If A is AM of a and b: 2A = a + b
```

## 18.4 Geometric Progression (GP)

```
a, ar, ar², ar³, … (r = common ratio)
nth term: aₙ = arⁿ⁻¹
Sum of n terms: Sₙ = a(rⁿ-1)/(r-1) for r ≠ 1
Sum of n terms (r=1): Sₙ = na
Sum of infinite GP (|r| < 1): S∞ = a/(1-r)
```

## 18.5 GP Properties

```
Three terms in GP: a/r, a, ar (product = a³)
Four terms in GP: a/r³, a/r, ar, ar³
Product of n terms in GP = (first × last)^(n/2) = (middle term)ⁿ
Any term = GM of its neighbors: aₙ² = aₙ₋₁ × aₙ₊₁
```

## 18.6 Geometric Mean

```
GM of a and b = √(ab)
GM of a, b, c = ∛(abc)
If G is GM of a and b: G² = ab
```

## 18.7 Harmonic Progression (HP)

```
Reciprocals are in AP: 1/a, 1/(a+d), 1/(a+2d), …
nth term of HP = 1/[a + (n-1)d]
HM of a and b = 2ab/(a+b)
```

## 18.8 Relationships: AM, GM, HM

```
AM ≥ GM ≥ HM (for positive reals, equality when all equal)
GM² = AM × HM
```

## 18.9 Special Sequences

```
Sum of first n odd: 1+3+5+…+(2n-1) = n²
Sum of first n even: 2+4+6+…+2n = n(n+1)
Sum of squares: Σk² = n(n+1)(2n+1)/6
Sum of cubes: Σk³ = [n(n+1)/2]²
Sum of fourth powers: Σk⁴ = n(n+1)(2n+1)(3n²+3n-1)/30
```

## 18.10 Arithmetico-Geometric Series (AGP)

General term: a+(n-1)d multiplied by rⁿ⁻¹

Sum = a/(1-r) + dr/(1-r)² (for |r| < 1, infinite series)

## 18.11 CAT Tricks for Sequences

**Trick 1**: Sum of n terms of 1/1×2 + 1/2×3 + 1/3×4 + … = n/(n+1)
**Trick 2**: 1/(1×3) + 1/(3×5) + … = n/(2n+1) × (1/2 + 1/2) → telescoping
**Trick 3**: Squares of AP: Σ(a+(k-1)d)² = na² + a(n-1)nd + d²n(n-1)(2n-1)/6

---

# 19. POLYNOMIALS AND FUNCTIONS

## 19.1 Polynomial Basics

```
p(x) = aₙxⁿ + aₙ₋₁xⁿ⁻¹ + … + a₁x + a₀
Degree = n (highest power with nonzero coefficient)
```

## 19.2 Remainder and Factor Theorems

```
Remainder when p(x) divided by (x-a) = p(a)
(x-a) is factor of p(x) ⟺ p(a) = 0
```

## 19.3 Roots of Polynomials

For p(x) = axⁿ + bxⁿ⁻¹ + …:
```
Sum of roots = -b/a
Sum of products of roots (2 at a time) = c/a
Sum of products of roots (3 at a time) = -d/a
Product of all roots = (-1)ⁿ × (constant)/a
```

## 19.4 Synthetic Division

Divide p(x) by (x - r) using synthetic division for quick computation.

## 19.5 Rational Root Theorem

If p(x) = aₙxⁿ + … + a₀ has rational root p/q (in lowest terms), then p | a₀ and q | aₙ.

## 19.6 Descartes' Rule of Signs

Max positive roots = sign changes in p(x)
Max negative roots = sign changes in p(-x)

## 19.7 Important Functional Equations

```
f(x+y) = f(x) + f(y) → f(x) = cx (linear)
f(xy) = f(x) + f(y) → f(x) = c log x (logarithmic)
f(x+y) = f(x)f(y) → f(x) = aˣ (exponential)
f(x+y) = f(x)×f(y) with f continuous → f(x) = eˣ
```

## 19.8 Even and Odd Functions

```
Even: f(-x) = f(x) → symmetric about y-axis
Odd: f(-x) = -f(x) → symmetric about origin
f(x) = [f(x)+f(-x)]/2 + [f(x)-f(-x)]/2 (even + odd parts)
```

## 19.9 Modulus Function

```
|x| = x if x ≥ 0, -x if x < 0
|x| = √(x²)
|x - a| < b ⟺ a - b < x < a + b (b > 0)
|x - a| > b ⟺ x < a - b or x > a + b
```

## 19.10 Greatest Integer Function [x]

```
[x + n] = [x] + n for integer n
[x] + [-x] = 0 if x is integer, -1 otherwise
[x + y] ≥ [x] + [y]
Number of integers from 1 to n divisible by k = [n/k]
```

---

# 20. INEQUALITIES

## 20.1 Basic Properties

```
a > b and b > c → a > c (transitivity)
a > b → a + c > b + c (addition)
a > b and c > 0 → ac > bc (multiplication by positive)
a > b and c < 0 → ac < bc (multiplication by negative)
a > b > 0 → 1/a < 1/b
```

## 20.2 AM-GM Inequality

For positive reals a₁, a₂, …, aₙ:
```
(a₁ + a₂ + … + aₙ)/n ≥ (a₁a₂…aₙ)^(1/n)
Equality iff a₁ = a₂ = … = aₙ
```

**Variants**:
```
a + b ≥ 2√(ab) [for positive a, b]
a + 1/a ≥ 2 [for positive a, equality at a=1]
a²+b² ≥ 2ab [squaring AM-GM]
a³+b³+c³ ≥ 3abc [three variables]
```

## 20.3 Cauchy-Schwarz Inequality

```
(a₁²+a₂²+…+aₙ²)(b₁²+b₂²+…+bₙ²) ≥ (a₁b₁+a₂b₂+…+aₙbₙ)²
```

**Special case**: (a²+b²)(c²+d²) ≥ (ac+bd)²

## 20.4 Power Mean Inequality

For p > q:
```
[(a₁ᵖ + a₂ᵖ + … + aₙᵖ)/n]^(1/p) ≥ [(a₁q + … + aₙq)/n]^(1/q)
```

## 20.5 Triangle Inequality

```
|a + b| ≤ |a| + |b|
|a - b| ≥ ||a| - |b||
```

## 20.6 Quadratic Inequalities

For ax² + bx + c > 0:
- If a > 0, D < 0: always true
- If a > 0, D > 0 with roots α < β: x < α or x > β
- If a > 0, D = 0 with root α: x ≠ α

## 20.7 Modular Inequalities

```
|x| < a ⟺ -a < x < a
|x| > a ⟺ x < -a or x > a
|x - a| < b ⟺ a - b < x < a + b
```

## 20.8 Key CAT Inequalities

```
For x > 0: x + 1/x ≥ 2 (min at x=1)
For 0 < x < 1: x² < x < √x
For x > 1: x < √x < x^(2/3) < x^(1/2) ... (monotone relations)
n! > 2^n for n ≥ 3
n! < n^n for n ≥ 2
(n/e)^n < n! < n(n/e)^n (Stirling-like bounds)
```

---

# 21. PERMUTATIONS AND COMBINATIONS

## 21.1 Fundamental Counting Principle

If one operation can be done in m ways and another in n ways:
- **AND** (sequentially): m × n ways
- **OR** (alternatively): m + n ways

## 21.2 Factorial

```
n! = n × (n-1) × (n-2) × … × 1
0! = 1, 1! = 1
n! = n × (n-1)!
```

## 21.3 Permutations

```
ⁿPᵣ = n! / (n-r)! = n × (n-1) × … × (n-r+1)
ⁿPₙ = n!
ⁿP₁ = n
ⁿP₀ = 1
```

## 21.4 Combinations

```
ⁿCᵣ = n! / [r!(n-r)!] = ⁿPᵣ / r!
ⁿCᵣ = ⁿCₙ₋ᵣ
ⁿC₀ = ⁿCₙ = 1
ⁿC₁ = n
ⁿCᵣ + ⁿCᵣ₋₁ = ⁿ⁺¹Cᵣ (Pascal's Rule)
```

## 21.5 Special Permutations

**With repetition**: nʳ ways to arrange n objects in r places
**Circular**: (n-1)! for n distinct objects
**Necklace/Bracelet**: (n-1)!/2 (since flipping gives same arrangement)
**With identical objects**: n! / (p! × q! × r! × …)
**Rank of a word**: Sort letters, use factorial-based counting

## 21.6 Combinations Special Cases

```
Number of ways to select ≥1 from n distinct = 2ⁿ - 1
Number of subsets of n distinct = 2ⁿ
Σᵣ₌₀ⁿ ⁿCᵣ = 2ⁿ
Σᵣ₌₀ⁿ (-1)ʳ ⁿCᵣ = 0
ⁿC₀ + ⁿC₂ + ⁿC₄ + … = 2ⁿ⁻¹ (even-indexed sum)
ⁿC₁ + ⁿC₃ + ⁿC₅ + … = 2ⁿ⁻¹ (odd-indexed sum)
```

## 21.7 Distribution Problems

**n distinct objects into r distinct boxes**:
- Without restriction: rⁿ
- Each box has ≥1: r! × S(n,r) (Stirling numbers)

**n identical objects into r distinct boxes**:
- Without restriction: ⁿ⁺ʳ⁻¹Cᵣ₋₁
- Each box has ≥1: ⁿ⁻¹Cᵣ₋₁

## 21.8 Derangements

Number of ways n objects can be arranged so NO object is in original position:
```
D(n) = n! × Σₖ₌₀ⁿ (-1)ᵏ/k!
D(n) = n! [1 - 1/1! + 1/2! - 1/3! + … + (-1)ⁿ/n!]
D(n) ≈ n!/e (for large n)
D(1)=0, D(2)=1, D(3)=2, D(4)=9, D(5)=44
```

## 21.9 Binomial Theorem

```
(a + b)ⁿ = Σᵣ₌₀ⁿ ⁿCᵣ aⁿ⁻ʳ bʳ
General term: Tᵣ₊₁ = ⁿCᵣ aⁿ⁻ʳ bʳ
Middle term(s): for even n: T_{n/2+1}; for odd n: T_{(n+1)/2} and T_{(n+3)/2}
```

## 21.10 Binomial Coefficients

```
(1+x)ⁿ = 1 + nx + n(n-1)/2! x² + … (for |x|<1, any n)
(1-x)⁻¹ = 1 + x + x² + x³ + … (for |x|<1)
(1+x)⁻¹ = 1 - x + x² - x³ + … (for |x|<1)
```

## 21.11 CAT Shortcut Formulas

```
Handshakes: n people, each with everyone = ⁿC₂ = n(n-1)/2
Diagonals of n-gon = ⁿC₂ - n = n(n-3)/2
Lines from n points (no 3 collinear) = ⁿC₂
Triangles from n points (no 3 collinear) = ⁿC₃
```

---

# 22. PROBABILITY

## 22.1 Basic Definitions

```
P(E) = (Favorable outcomes) / (Total outcomes)
0 ≤ P(E) ≤ 1
P(E) + P(E') = 1
P(E') = 1 - P(E)
```

## 22.2 Addition Rule

```
P(A ∪ B) = P(A) + P(B) - P(A ∩ B)
P(A ∪ B ∪ C) = P(A) + P(B) + P(C) - P(A∩B) - P(B∩C) - P(A∩C) + P(A∩B∩C)
For mutually exclusive: P(A ∪ B) = P(A) + P(B)
```

## 22.3 Multiplication Rule

```
P(A ∩ B) = P(A) × P(B|A) = P(B) × P(A|B)
For independent events: P(A ∩ B) = P(A) × P(B)
```

## 22.4 Conditional Probability

```
P(A|B) = P(A ∩ B) / P(B)
```

## 22.5 Bayes' Theorem

```
P(Aᵢ|B) = P(B|Aᵢ)P(Aᵢ) / Σⱼ P(B|Aⱼ)P(Aⱼ)
```

## 22.6 Independence vs Mutual Exclusivity

- **Independent**: P(A∩B) = P(A)×P(B) — occurrence of one doesn't affect other
- **Mutually exclusive**: P(A∩B) = 0 — can't occur simultaneously
- Mutually exclusive events (with nonzero probabilities) are NOT independent

## 22.7 Geometric Probability

```
P = Favorable length/area/volume / Total length/area/volume
```

## 22.8 Binomial Distribution

```
P(X=k) = ⁿCₖ pᵏ (1-p)ⁿ⁻ᵏ
Mean = np
Variance = np(1-p)
SD = √[np(1-p)]
```

## 22.9 Expected Value

```
E(X) = Σ xᵢ P(xᵢ)
E(aX + b) = aE(X) + b
E(X + Y) = E(X) + E(Y)
For independent: E(XY) = E(X)E(Y)
```

## 22.10 Common Probability Values (Cards)

A deck has 52 cards: 4 suits × 13 cards (A,2-10,J,Q,K)
```
P(Ace) = 4/52 = 1/13
P(Heart) = 13/52 = 1/4
P(Face card) = 12/52 = 3/13
P(Red card) = 26/52 = 1/2
P(Ace of Spades) = 1/52
```

## 22.11 Dice Probabilities

Single die: P(n) = 1/6 for n ∈ {1,2,3,4,5,6}

Two dice:
```
P(sum=7) = 6/36 = 1/6 (highest for two dice)
P(sum=2) = P(sum=12) = 1/36
P(sum=k) = (6-|7-k|)/36 for k from 2 to 12
```

---

# 23. SET THEORY

## 23.1 Basic Operations

```
A ∪ B (union): elements in A or B
A ∩ B (intersection): elements in both A and B
A - B (difference): elements in A but not B
A' (complement): elements not in A
A △ B (symmetric difference) = (A-B) ∪ (B-A) = (A∪B) - (A∩B)
```

## 23.2 Cardinality Formulas

```
|A ∪ B| = |A| + |B| - |A ∩ B|
|A ∪ B ∪ C| = |A| + |B| + |C| - |A∩B| - |B∩C| - |A∩C| + |A∩B∩C|
|A - B| = |A| - |A ∩ B|
|A △ B| = |A| + |B| - 2|A ∩ B|
```

## 23.3 De Morgan's Laws

```
(A ∪ B)' = A' ∩ B'
(A ∩ B)' = A' ∪ B'
```

## 23.4 Power Set

```
|P(A)| = 2^|A|
A with n elements has 2ⁿ subsets
```

## 23.5 Inclusion-Exclusion Principle

For n sets:
```
|A₁ ∪ A₂ ∪ … ∪ Aₙ| = Σ|Aᵢ| - Σ|Aᵢ∩Aⱼ| + Σ|Aᵢ∩Aⱼ∩Aₖ| - … + (-1)ⁿ⁺¹|A₁∩…∩Aₙ|
```

## 23.6 Venn Diagram for CAT

For 3 overlapping sets A, B, C with universal set U:
- Only A = |A| - |A∩B| - |A∩C| + |A∩B∩C|
- Only B = |B| - |A∩B| - |B∩C| + |A∩B∩C|
- Only C = |C| - |A∩C| - |B∩C| + |A∩B∩C|
- Exactly 2 = |A∩B| + |B∩C| + |A∩C| - 3|A∩B∩C|
- At least 2 = |A∩B| + |B∩C| + |A∩C| - 2|A∩B∩C|
- All 3 = |A∩B∩C|
- None = |U| - |A∪B∪C|

---

# 24. GEOMETRY — LINES AND ANGLES

## 24.1 Types of Angles

```
Acute: 0° < θ < 90°
Right: θ = 90°
Obtuse: 90° < θ < 180°
Straight: θ = 180°
Reflex: 180° < θ < 360°
Full rotation: 360°
```

## 24.2 Angle Relationships

```
Complementary angles sum = 90°
Supplementary angles sum = 180°
Vertically opposite angles are equal
Co-interior (same-side interior) angles sum = 180° (parallel lines)
Alternate interior angles are equal (parallel lines)
Corresponding angles are equal (parallel lines)
```

## 24.3 Linear Pair

```
If two angles form a linear pair: sum = 180°
```

## 24.4 Transversal and Parallel Lines

When a transversal cuts two parallel lines:
- 8 angles formed, grouped in 4 pairs
- Corresponding = equal, Alternate = equal, Co-interior = 180°

## 24.5 Number of Lines through n Points

With no 3 collinear: ⁿC₂ lines
If k points are collinear: ⁿC₂ - ᵏC₂ + 1

---

# 25. TRIANGLES

## 25.1 Basic Properties

```
Sum of angles = 180°
Exterior angle = sum of two non-adjacent interior angles
Sum of any two sides > third side
|Difference of two sides| < third side
```

## 25.2 Types of Triangles

| Type | Property |
|------|---------|
| Equilateral | All sides equal, all angles 60° |
| Isosceles | Two sides equal, base angles equal |
| Scalene | All sides different |
| Right | One angle 90° |
| Acute | All angles < 90° |
| Obtuse | One angle > 90° |

## 25.3 Area Formulas

```
Area = (1/2) × base × height
Area = (1/2) ab sin C (where a, b are sides and C is included angle)
Area = √[s(s-a)(s-b)(s-c)] [Heron's formula, s = (a+b+c)/2]
Area = abc/(4R) [R = circumradius]
Area = rs [r = inradius, s = semi-perimeter]
Area = (1/2) × d₁ × d₂ × sin θ [for diagonals in general]
```

## 25.4 Special Triangles

**Equilateral triangle with side a**:
```
Area = (√3/4)a²
Height = (√3/2)a
Inradius = a/(2√3) = a√3/6
Circumradius = a/√3 = a√3/3
Inradius = Circumradius/2
```

**Right triangle**:
```
c² = a² + b² [Pythagorean theorem]
Area = (1/2)ab
Circumradius = c/2 (hypotenuse/2)
Inradius = (a + b - c)/2
```

## 25.5 Pythagorean Triplets

Common triplets: (3,4,5), (5,12,13), (7,24,25), (8,15,17), (9,40,41), (11,60,61), (12,35,37), (20,21,29)

Generating triplet: For any m > n > 0:
```
a = m² - n², b = 2mn, c = m² + n²
```

## 25.6 Angle Bisector Theorem

The bisector of angle A divides opposite side BC in ratio AB:AC.
```
BD/DC = AB/AC = c/b
```

## 25.7 Midpoint Theorem

The line segment joining midpoints of two sides is:
- Parallel to the third side
- Half the length of the third side

## 25.8 Medians and Centroid

```
Centroid divides each median in ratio 2:1 from vertex
Length of median mₐ = (1/2)√(2b² + 2c² - a²)
All three medians bisect each other's length × 2/3 from vertex
Area = 1/3 × (distance from vertex × median)
```

## 25.9 Apollonius Theorem

```
AB² + AC² = 2(AM² + BM²)
where M is midpoint of BC
```

Equivalently: mₐ² = (2b² + 2c² - a²)/4

## 25.10 Altitudes and Orthocenter

```
Area = (1/2) × a × hₐ = (1/2) × b × h_b = (1/2) × c × h_c
hₐ = 2×Area/a
Orthocenter is intersection of altitudes
In right triangle: orthocenter is at right angle vertex
```

## 25.11 Circumcircle

```
R = abc/(4 × Area)
= a/(2sinA) = b/(2sinB) = c/(2sinC) [Law of Sines]
```

## 25.12 Incircle

```
r = Area/s = (s-a)tan(A/2) = (s-b)tan(B/2) = (s-c)tan(C/2)
where s = (a+b+c)/2
```

## 25.13 Excircles

```
rₐ = Area/(s-a), r_b = Area/(s-b), r_c = Area/(s-c)
1/r = 1/rₐ + 1/r_b + 1/r_c
r × rₐ × r_b × r_c = Area²
```

## 25.14 Law of Sines

```
a/sinA = b/sinB = c/sinC = 2R
```

## 25.15 Law of Cosines

```
a² = b² + c² - 2bc cosA
b² = a² + c² - 2ac cosB
c² = a² + b² - 2ab cosC
cosA = (b² + c² - a²) / 2bc
```

## 25.16 Similar Triangles (AA, SAS, SSS criteria)

```
If △ABC ~ △DEF:
AB/DE = BC/EF = CA/FD = k (scale factor)
Area ratio = k²
Perimeter ratio = k
```

## 25.17 Basic Proportionality Theorem (Thales Theorem)

If a line is parallel to one side of a triangle, it divides the other two sides proportionally.
```
DE ∥ BC → AD/DB = AE/EC
```

---

# 26. QUADRILATERALS

## 26.1 Properties Summary

| Shape | Properties |
|-------|-----------|
| Parallelogram | Opp sides = and ∥; opp angles =; diagonals bisect each other |
| Rectangle | Parallelogram + right angles; diagonals equal |
| Rhombus | Parallelogram + all sides equal; diagonals perpendicular bisectors |
| Square | Rectangle + Rhombus |
| Trapezium | One pair parallel sides |
| Isosceles Trapezium | Non-parallel sides equal, diagonals equal |
| Kite | Two pairs adjacent sides equal; one diagonal bisects other perpendicularly |

## 26.2 Area Formulas

```
Parallelogram: Area = base × height = ab sinθ (a,b sides, θ angle)
Rectangle: Area = l × b, Perimeter = 2(l+b)
Rhombus: Area = (1/2)d₁d₂ (d₁, d₂ = diagonals)
Square: Area = a², Diagonal = a√2
Trapezium: Area = (1/2)(sum of parallel sides) × height
Kite: Area = (1/2)d₁d₂
```

## 26.3 Diagonals of a Parallelogram

```
d₁² + d₂² = 2(a² + b²) [law of parallelogram]
```

## 26.4 Cyclic Quadrilateral

A quadrilateral inscribed in a circle:
```
Opposite angles are supplementary: A + C = 180°, B + D = 180°
Brahmagupta's formula: Area = √[(s-a)(s-b)(s-c)(s-d)]
where s = (a+b+c+d)/2
Ptolemy's theorem: AC × BD = AB×CD + BC×AD (product of diagonals)
```

## 26.5 Sum of Angles of Polygons

```
Sum of interior angles of n-gon = (n-2) × 180°
Each interior angle of regular n-gon = (n-2) × 180° / n
Sum of exterior angles = 360°
Each exterior angle of regular n-gon = 360°/n
Number of diagonals = n(n-3)/2
```

## 26.6 Regular Polygon

```
Area = (1/4)na² × cot(π/n) (a = side length)
Inradius = (a/2)cot(π/n)
Circumradius = (a/2)cosec(π/n)
```

---

# 27. CIRCLES

## 27.1 Basic Formulas

```
Circumference = 2πr = πd
Area = πr²
Diameter = 2r
π ≈ 3.14159 ≈ 22/7
```

## 27.2 Arc and Sector

```
Arc length = (θ/360°) × 2πr = rθ (in radians)
Area of sector = (θ/360°) × πr²
= (1/2)r²θ (in radians)
= (1/2) × arc length × r
```

## 27.3 Chord Properties

```
Equal chords are equidistant from center
Perpendicular from center to chord bisects chord
The longest chord = diameter
Distance from center to chord: d = √(r² - (l/2)²)
where l = chord length
```

## 27.4 Tangent Properties

```
Tangent is perpendicular to radius at point of tangency
Two tangents from external point are equal
If PA, PB are tangents from P: PA = PB
Angle between tangent and chord = inscribed angle in alternate segment (Tangent-Chord Angle)
```

## 27.5 Angle in a Circle

```
Central angle = 2 × inscribed angle (on same arc)
Angles in same segment are equal
Angle in semicircle = 90°
Opposite angles of cyclic quadrilateral are supplementary
```

## 27.6 Power of a Point

**Outside circle**: P outside, two secants PAB and PCD:
```
PA × PB = PC × PD
```

**Outside circle with tangent**: PT tangent, PAB secant:
```
PT² = PA × PB
```

**Inside circle**: P inside, chords AB and CD:
```
PA × PB = PC × PD
```

## 27.7 Common Tangents

```
Two circles, radii r₁ > r₂, centers distance d:
External tangents: 2, length = √(d² - (r₁-r₂)²)
Internal tangents: 2 if d > r₁+r₂, else 0, length = √(d² - (r₁+r₂)²)
Total: 4 tangents if d > r₁+r₂
3 tangents if d = r₁+r₂ (externally tangent)
2 tangents if r₁-r₂ < d < r₁+r₂
1 tangent if d = r₁-r₂ (internally tangent)
0 tangents if d < r₁-r₂ (one inside other)
```

## 27.8 Inscribed and Circumscribed Circles

**Triangle with inradius r and circumradius R**:
```
OI² = R² - 2Rr [Euler's formula, O=circumcenter, I=incenter]
```

## 27.9 Secant-Tangent Relationships

```
If tangent from P = t, and secant from P through circle with segments a and b (a < b):
t² = a × b
```

---

# 28. COORDINATE GEOMETRY

## 28.1 Distance Formula

```
d = √[(x₂-x₁)² + (y₂-y₁)²]
3D: d = √[(x₂-x₁)² + (y₂-y₁)² + (z₂-z₁)²]
```

## 28.2 Midpoint Formula

```
M = ((x₁+x₂)/2, (y₁+y₂)/2)
```

## 28.3 Section Formula (Internal Division)

Point dividing P₁P₂ in ratio m:n internally:
```
x = (mx₂ + nx₁)/(m+n)
y = (my₂ + ny₁)/(m+n)
```

External Division:
```
x = (mx₂ - nx₁)/(m-n)
y = (my₂ - ny₁)/(m-n)
```

## 28.4 Centroid, Incenter, Circumcenter

```
Centroid: G = ((x₁+x₂+x₃)/3, (y₁+y₂+y₃)/3)
Centroid divides median 2:1 from vertex
```

Incenter:
```
I = (ax₁+bx₂+cx₃)/(a+b+c), (ay₁+by₂+cy₃)/(a+b+c))
where a, b, c are side lengths opposite vertices
```

## 28.5 Area of Triangle

```
Area = (1/2)|x₁(y₂-y₃) + x₂(y₃-y₁) + x₃(y₁-y₂)|
     = (1/2)|det[x₁ y₁ 1; x₂ y₂ 1; x₃ y₃ 1]|
```

## 28.6 Collinearity Condition

Points (x₁,y₁), (x₂,y₂), (x₃,y₃) are collinear iff:
```
x₁(y₂-y₃) + x₂(y₃-y₁) + x₃(y₁-y₂) = 0
```
Equivalently: Area = 0

## 28.7 Slope (Gradient)

```
m = (y₂-y₁)/(x₂-x₁) = tan θ
Horizontal line: m = 0
Vertical line: m = undefined (∞)
Parallel lines: m₁ = m₂
Perpendicular lines: m₁ × m₂ = -1
```

## 28.8 Equation of a Line

```
Slope-intercept: y = mx + c
Point-slope: y - y₁ = m(x - x₁)
Two-point: (y-y₁)/(y₂-y₁) = (x-x₁)/(x₂-x₁)
Intercept form: x/a + y/b = 1
General: ax + by + c = 0
Normal form: x cosα + y sinα = p
```

## 28.9 Distance Formulas for Lines

```
Point (x₁,y₁) to line ax+by+c=0:
d = |ax₁+by₁+c| / √(a²+b²)

Distance between parallel lines ax+by+c₁=0 and ax+by+c₂=0:
d = |c₁-c₂| / √(a²+b²)
```

## 28.10 Angle Between Two Lines

```
tan θ = |(m₁ - m₂)/(1 + m₁m₂)|
```
θ = 0° if parallel (m₁ = m₂)
θ = 90° if perpendicular (m₁m₂ = -1)

## 28.11 Circles in Coordinate Geometry

```
Standard form: (x-h)² + (y-k)² = r²  (center h,k; radius r)
General form: x²+y²+2gx+2fy+c=0
Center = (-g, -f), Radius = √(g²+f²-c)
Condition for real circle: g²+f²-c > 0
```

## 28.12 Tangent to a Circle

Tangent at point (x₁,y₁) on circle x²+y²=r²:
```
xx₁ + yy₁ = r²
```

## 28.13 Parabola

```
y² = 4ax (horizontal, opens right): focus (a,0), directrix x=-a
y² = -4ax (opens left)
x² = 4ay (vertical, opens up): focus (0,a), directrix y=-a
x² = -4ay (opens down)
```

## 28.14 Ellipse

```
x²/a² + y²/b² = 1 (a > b)
Foci: (±c, 0) where c = √(a²-b²)
Eccentricity: e = c/a < 1
Sum of focal distances = 2a
```

## 28.15 Hyperbola

```
x²/a² - y²/b² = 1
Foci: (±c, 0) where c = √(a²+b²)
Eccentricity: e = c/a > 1
Asymptotes: y = ±(b/a)x
```

---

# 29. MENSURATION — 2D

## 29.1 Area Formulas

| Shape | Formula |
|-------|---------|
| Square | a² |
| Rectangle | l × b |
| Triangle | (1/2)bh |
| Equilateral Triangle | (√3/4)a² |
| Right Triangle | (1/2) × legs |
| Parallelogram | base × height |
| Rhombus | (1/2)d₁d₂ |
| Trapezium | (1/2)(a+b)h |
| Circle | πr² |
| Semicircle | (1/2)πr² |
| Sector | (θ/360°)πr² |
| Segment | Area of sector - Area of triangle |
| Annulus (Ring) | π(R²-r²) |
| Regular hexagon | (3√3/2)a² |
| Regular n-gon | (na²/4)cot(π/n) |

## 29.2 Perimeter Formulas

```
Square: 4a
Rectangle: 2(l+b)
Circle: 2πr
Semicircle: πr + 2r
Sector: 2r + arc = 2r + rθ
Equilateral Triangle: 3a
Regular n-gon: na
```

## 29.3 Path Around a Figure

Width of path = w
```
Area of path around rectangle l×b: 2w(l+b) + 4w² = 2w(l+b+2w)
Area of path around circle of radius r: π(r+w)² - πr² = π(2rw+w²) = πw(2r+w)
```

## 29.4 Shaded Region Tricks

**Circle inscribed in square** (a = side = diameter = 2r):
```
Area of 4 segments = a² - πr² = a² - π(a/2)² = a²(1 - π/4)
```

**Square inscribed in circle** (diagonal = diameter = 2r):
```
Side = 2r/√2 = r√2
Area of circle outside square = πr² - 2r²
```

---

# 30. MENSURATION — 3D

## 30.1 Cube

```
Volume = a³
Surface area = 6a²
Diagonal = a√3
Face diagonal = a√2
```

## 30.2 Cuboid (Rectangular Parallelepiped)

```
Volume = lbh
TSA = 2(lb + bh + lh)
LSA = 2h(l+b)
Diagonal = √(l²+b²+h²)
```

## 30.3 Cylinder

```
Volume = πr²h
CSA (Lateral) = 2πrh
TSA = 2πr(r+h)
```

## 30.4 Hollow Cylinder

```
Volume = π(R²-r²)h
CSA = 2π(R+r)h
TSA = 2π(R+r)(h + R - r)
```

## 30.5 Cone

```
Volume = (1/3)πr²h
Slant height l = √(r²+h²)
CSA = πrl
TSA = πr(r+l)
```

## 30.6 Sphere

```
Volume = (4/3)πr³
SA = 4πr²
```

## 30.7 Hemisphere

```
Volume = (2/3)πr³
CSA = 2πr²
TSA = 3πr²
```

## 30.8 Frustum of a Cone

(Truncated cone with radii R and r, height h, slant l)
```
Volume = (πh/3)(R²+r²+Rr)
l = √[h²+(R-r)²]
CSA = π(R+r)l
TSA = π(R+r)l + π(R²+r²)
```

## 30.9 Prism

```
Volume = Base Area × Height
LSA = Perimeter of base × Height
TSA = LSA + 2 × Base Area
```

## 30.10 Pyramid

```
Volume = (1/3) × Base Area × Height
LSA = (1/2) × Perimeter of base × Slant height
TSA = LSA + Base Area
```

## 30.11 Tetrahedron (Regular)

```
Volume = (a³)/(6√2) = a³√2/12
Surface area = √3 × a²
Height = a√(2/3)
Inradius = a/(2√6)
Circumradius = a√(3/8) = a√6/4
```

## 30.12 Volume and Surface Area Relationships

```
If linear scale factor = k: Volume scales as k³, SA scales as k²
Sphere: V/SA = r/3
Cube: V/SA = a/6
Cylinder (equal height and diameter): V/SA = r/3
```

## 30.13 Cross-Section Tricks

When a 3D shape is cut:
- Cube cut diagonally: cross-section is rectangle or hexagon
- Cone cut parallel to base: smaller cone + frustum
- Sphere cut by plane: circle

---

# 31. TRIGONOMETRY

## 31.1 Trigonometric Ratios

In a right triangle with angle θ, opposite O, adjacent A, hypotenuse H:
```
sin θ = O/H
cos θ = A/H
tan θ = O/A = sin/cos
cot θ = A/O = cos/sin = 1/tan
sec θ = H/A = 1/cos
cosec θ = H/O = 1/sin
```

## 31.2 Standard Values

| θ | 0° | 30° | 45° | 60° | 90° |
|---|----|----|-----|-----|-----|
| sin | 0 | 1/2 | 1/√2 | √3/2 | 1 |
| cos | 1 | √3/2 | 1/√2 | 1/2 | 0 |
| tan | 0 | 1/√3 | 1 | √3 | ∞ |
| cosec | ∞ | 2 | √2 | 2/√3 | 1 |
| sec | 1 | 2/√3 | √2 | 2 | ∞ |
| cot | ∞ | √3 | 1 | 1/√3 | 0 |

## 31.3 Additional Values

| θ | 120° | 135° | 150° | 180° | 270° | 360° |
|---|------|------|------|------|------|------|
| sin | √3/2 | 1/√2 | 1/2 | 0 | -1 | 0 |
| cos | -1/2 | -1/√2 | -√3/2 | -1 | 0 | 1 |
| tan | -√3 | -1 | -1/√3 | 0 | ∞ | 0 |

## 31.4 Pythagorean Identities

```
sin²θ + cos²θ = 1
1 + tan²θ = sec²θ
1 + cot²θ = cosec²θ
sin²θ = 1 - cos²θ
cos²θ = 1 - sin²θ
tan²θ = sec²θ - 1
cot²θ = cosec²θ - 1
```

## 31.5 Reciprocal Identities

```
sin θ × cosec θ = 1
cos θ × sec θ = 1
tan θ × cot θ = 1
```

## 31.6 Quotient Identities

```
tan θ = sin θ / cos θ
cot θ = cos θ / sin θ
```

## 31.7 Compound Angle Formulas

```
sin(A+B) = sinA cosB + cosA sinB
sin(A-B) = sinA cosB - cosA sinB
cos(A+B) = cosA cosB - sinA sinB
cos(A-B) = cosA cosB + sinA sinB
tan(A+B) = (tanA + tanB) / (1 - tanA tanB)
tan(A-B) = (tanA - tanB) / (1 + tanA tanB)
cot(A+B) = (cotA cotB - 1) / (cotB + cotA)
```

## 31.8 Double Angle Formulas

```
sin 2A = 2 sinA cosA = 2tanA/(1+tan²A)
cos 2A = cos²A - sin²A = 1 - 2sin²A = 2cos²A - 1 = (1-tan²A)/(1+tan²A)
tan 2A = 2tanA/(1-tan²A)
```

## 31.9 Triple Angle Formulas

```
sin 3A = 3 sinA - 4 sin³A
cos 3A = 4 cos³A - 3 cosA
tan 3A = (3tanA - tan³A)/(1 - 3tan²A)
```

## 31.10 Half Angle Formulas

```
sin(A/2) = ±√[(1-cosA)/2]
cos(A/2) = ±√[(1+cosA)/2]
tan(A/2) = ±√[(1-cosA)/(1+cosA)] = sinA/(1+cosA) = (1-cosA)/sinA
```

## 31.11 Sum to Product

```
sinA + sinB = 2 sin[(A+B)/2] cos[(A-B)/2]
sinA - sinB = 2 cos[(A+B)/2] sin[(A-B)/2]
cosA + cosB = 2 cos[(A+B)/2] cos[(A-B)/2]
cosA - cosB = -2 sin[(A+B)/2] sin[(A-B)/2]
```

## 31.12 Product to Sum

```
2 sinA cosB = sin(A+B) + sin(A-B)
2 cosA sinB = sin(A+B) - sin(A-B)
2 cosA cosB = cos(A+B) + cos(A-B)
2 sinA sinB = cos(A-B) - cos(A+B)
```

## 31.13 Important Trig Identities

```
sin(90-θ) = cosθ, cos(90-θ) = sinθ
tan(90-θ) = cotθ, cot(90-θ) = tanθ
sin(90+θ) = cosθ, cos(90+θ) = -sinθ
sin(180-θ) = sinθ, cos(180-θ) = -cosθ
sin(-θ) = -sinθ (odd), cos(-θ) = cosθ (even)
```

## 31.14 Signs in Quadrants (ASTC)

- Q1 (0-90°): All positive
- Q2 (90-180°): Sin positive
- Q3 (180-270°): Tan positive
- Q4 (270-360°): Cos positive

**Mnemonic**: "All Students Take Calculus"

## 31.15 General Solutions

```
sinθ = sinα → θ = nπ + (-1)ⁿα
cosθ = cosα → θ = 2nπ ± α
tanθ = tanα → θ = nπ + α
```

## 31.16 Inverse Trigonometry

```
sin⁻¹(sinθ) = θ for θ ∈ [-π/2, π/2]
cos⁻¹(cosθ) = θ for θ ∈ [0, π]
tan⁻¹(tanθ) = θ for θ ∈ (-π/2, π/2)
sin⁻¹x + cos⁻¹x = π/2
tan⁻¹x + tan⁻¹(1/x) = π/2 for x > 0
tan⁻¹x + tan⁻¹y = tan⁻¹[(x+y)/(1-xy)] for xy < 1
```

## 31.17 Graphs Summary

- sin: amplitude 1, period 2π, starts at 0
- cos: amplitude 1, period 2π, starts at 1
- tan: period π, asymptotes at π/2 + nπ

---

# 32. HEIGHTS AND DISTANCES

## 32.1 Angles of Elevation and Depression

- **Elevation**: Looking up from horizontal = positive angle above horizontal
- **Depression**: Looking down from horizontal = positive angle below horizontal
- Angle of depression from A = Angle of elevation from B (alternate angles)

## 32.2 Standard Problems

**Object and shadow**:
```
Height/Shadow length = tanθ (θ = sun angle)
h₁/s₁ = h₂/s₂ at same time (same sun angle)
```

**Tower and its base**:
```
tan(angle of elevation) = height / horizontal distance
Height = d × tanα
```

**Two observers**:
If angles of elevation from A and B to top of tower C are α and β:
```
If A, B, C in vertical plane with AB = d:
Height = d sinα sinβ / sin(β-α)
```

**Pole on a building**:
Tower AB, pole BC, from point D:
```
tan(∠CAD) = (AB + BC)/AD
tan(∠BAD) = AB/AD
```

## 32.3 Important Results

```
If angles of elevation from two points at distance d from base are α and β:
Height = d√(tan α × tan β) if on opposite sides
Height = d × tanα × tanβ / (tanβ - tanα) if on same side
```

---

# 33. CLOCKS AND CALENDARS

## 33.1 Clock Basics

- Hour hand makes 360° in 12 hours → 0.5°/minute
- Minute hand makes 360° in 60 minutes → 6°/minute
- Second hand makes 360° in 60 seconds → 6°/second
- Relative speed of minute over hour = 6 - 0.5 = 5.5°/minute

## 33.2 Angle Between Hands

```
θ = |30H - 5.5M|
where H = hour, M = minutes past the hour
(Take the smaller angle if > 180°)
```

## 33.3 Coincidence of Hands

```
Hands coincide every 720/11 minutes ≈ 65.45 minutes
In 12 hours: 11 coincidences
In 24 hours: 22 coincidences
```

## 33.4 Time When Hands Are:

**Coincident**: 30H = 5.5M → M = (60H)/11
**At Right Angles**: |30H - 5.5M| = 90 (twice per hour, except 3 and 9 o'clock = once)
**Opposite (180°)**: |30H - 5.5M| = 180

## 33.5 Faulty Clock

```
If clock gains x minutes per hour:
Actual time passed = Indicated time × 60/(60+x)
If clock loses x minutes per hour:
Actual time passed = Indicated time × 60/(60-x)
```

## 33.6 Calendar Basics

- Ordinary year: 365 days = 52 weeks + 1 odd day
- Leap year: 366 days = 52 weeks + 2 odd days
- Century not divisible by 400: not a leap year (1900, 2100)
- Century divisible by 400: leap year (2000, 2400)
- Odd days in ordinary year: 1
- Odd days in leap year: 2

## 33.7 Counting Odd Days

```
January: 3, February: 0 (ordinary), 1 (leap), March: 3, April: 2
May: 3, June: 2, July: 3, August: 3, September: 2, October: 3
November: 2, December: 3
```

Total odd days in 100 years = 5
Total odd days in 200 years = 3
Total odd days in 300 years = 1
Total odd days in 400 years = 0

## 33.8 Doomsday Algorithm (Quick Calendar)

Certain dates always fall on same day in a given year (Doomsday):
4/4, 6/6, 8/8, 10/10, 12/12, 5/9, 9/5, 7/11, 11/7, last day of Feb.

## 33.9 Day Repetition

A calendar repeats:
- After 6 years then 11 years alternately (for non-century years)
- After 28 years exactly

---

# 34. DATA INTERPRETATION TRICKS

## 34.1 Percentage Calculations

**Approximate percentage trick**:
- Find 10%, then scale up/down
- 37% of 286 ≈ 40% of 286 - 3% of 286 ≈ 114.4 - 8.6 = 105.8

## 34.2 Ratio Comparison

```
a/b vs c/d: cross multiply
a/b > c/d iff ad > bc (when b,d > 0)
```

**Quick shortcut**: Compare (numerator/denominator) relative change direction.

## 34.3 Percentage Change Approximation

```
Small changes: If x increases by a% and y increases by b%:
xy increases by (a + b + ab/100)% ≈ (a + b)% for small a,b
```

## 34.4 Bar Chart Tricks

- Identify bars clearly before computing
- Find maximum and minimum quickly
- For relative comparison, no need to compute actual values

## 34.5 Line Graph Tricks

- Slope indicates rate of change
- Steeper slope = faster change
- Look for trend direction changes

## 34.6 Pie Chart Tricks

```
Central angle = (Value/Total) × 360°
Percentage = (Central angle / 360°) × 100
Value = (Central angle / 360°) × Total
```

## 34.7 Table DI Tricks

- Read row and column headers carefully
- Check units (thousands, lakhs, etc.)
- For percentage of total rows/columns, use totals

## 34.8 CAGR Formula

Compound Annual Growth Rate:
```
CAGR = (Final/Initial)^(1/n) - 1
where n = number of years
```

## 34.9 Index Number

```
Index = (Current Value / Base Value) × 100
```

---

# 35. MISCELLANEOUS SHORTCUTS

## 35.1 Multiplication Shortcuts

**Multiply by 9**: Multiply by 10 and subtract original
**Multiply by 11**: Sum adjacent digits, insert between
```
25 × 11 = 2(2+5)5 = 275
36 × 11 = 3(3+6)6 = 396
```
If sum > 9, carry over: 78 × 11 = 7(7+8)8 = 7(15)8 = 858

**Multiply numbers near 100**: 
```
96 × 97 = (100-4)(100-3) = 10000 - 700 + 12 = 9312
= (96-3)(100) + 96×3's complement? Use: a×b = [(a-deficit_b)×100 + deficit_a×deficit_b]
```

**Vedic Math: Crosswise multiplication**:
```
ab × cd = (a×c)|(a×d + b×c)|(b×d)
23 × 14: (2)(2×4+3×1)(3×4) = 2|11|12 = 2|11|12 = 322
```

## 35.2 Squaring Tricks

**Numbers ending in 5**:
```
a5² = a(a+1) followed by 25
25² = 2×3 | 25 = 625
35² = 3×4 | 25 = 1225
75² = 7×8 | 25 = 5625
```

**Near 50**:
```
n² = (n-50+50)² = (50+(n-50))²
= 2500 + 100(n-50) + (n-50)²
47² = 2500 - 300 + 9 = 2209
```

**Near 100**:
```
n² = (100 + (n-100))²
= 10000 + 200(n-100) + (n-100)²
97² = 10000 - 600 + 9 = 9409
```

## 35.3 Division Tricks

**Divide by 5**: Multiply by 2, divide by 10 (move decimal left)
**Divide by 25**: Multiply by 4, divide by 100
**Divide by 125**: Multiply by 8, divide by 1000

## 35.4 Squares and Cubes (Memory)

| n | n² | n³ |
|---|----|----|
| 1 | 1 | 1 |
| 2 | 4 | 8 |
| 3 | 9 | 27 |
| 4 | 16 | 64 |
| 5 | 25 | 125 |
| 6 | 36 | 216 |
| 7 | 49 | 343 |
| 8 | 64 | 512 |
| 9 | 81 | 729 |
| 10 | 100 | 1000 |
| 11 | 121 | 1331 |
| 12 | 144 | 1728 |
| 13 | 169 | 2197 |
| 14 | 196 | 2744 |
| 15 | 225 | 3375 |
| 16 | 256 | 4096 |
| 17 | 289 | 4913 |
| 18 | 324 | 5832 |
| 19 | 361 | 6859 |
| 20 | 400 | 8000 |
| 25 | 625 | 15625 |
| 30 | 900 | 27000 |
| 50 | 2500 | 125000 |
| 100 | 10000 | 1000000 |

## 35.5 Important CAT Approximation Values

```
π ≈ 3.14159 ≈ 22/7 ≈ 355/113
e ≈ 2.71828
√2 ≈ 1.414, 1/√2 ≈ 0.707
√3 ≈ 1.732, 1/√3 ≈ 0.577
√5 ≈ 2.236
√6 ≈ 2.449
√7 ≈ 2.646
√10 ≈ 3.162
∛2 ≈ 1.26
∛3 ≈ 1.442
∛5 ≈ 1.71
∛10 ≈ 2.154
```

## 35.6 Series Summation Tricks

```
1 + 1/2 + 1/4 + 1/8 + … = 2 (geometric, r=1/2)
1 + 1/3 + 1/9 + … = 3/2 (geometric, r=1/3)
1/(1×2) + 1/(2×3) + … + 1/(n(n+1)) = n/(n+1)
1/(1×3) + 1/(3×5) + … + 1/((2n-1)(2n+1)) = n/(2n+1)
1 + 2 + 4 + … + 2^(n-1) = 2ⁿ - 1
```

## 35.7 Number Patterns

```
11² = 121
111² = 12321
1111² = 1234321
11111² = 123454321
…
1 × 8 + 1 = 9
12 × 8 + 2 = 98
123 × 8 + 3 = 987
1234 × 8 + 4 = 9876
```

## 35.8 Magic Formulas

```
a² - b² = (a+b)(a-b)
(a+b)³ = a³ + 3a²b + 3ab² + b³
(a-b)³ = a³ - 3a²b + 3ab² - b³
a³ + b³ = (a+b)(a²-ab+b²)
a³ - b³ = (a-b)(a²+ab+b²)
(a+b+c)² = a²+b²+c²+2ab+2bc+2ca
a³+b³+c³-3abc = (a+b+c)(a²+b²+c²-ab-bc-ca)
If a+b+c=0: a³+b³+c³ = 3abc
(a+b)² × (a-b)² = (a²-b²)²
```

## 35.9 Digit Properties

```
Two-digit number ab = 10a + b
Three-digit number abc = 100a + 10b + c
Reversed two-digit: 10b + a
Difference: 9(a-b)
Sum: 11(a+b) ... not quite; for palindrome: 11×(a+b) for 2-digit only if a=b
For ab + ba = 11(a+b) always
ab - ba = 9(a-b)
For abc + cba = 100(a+c) + 10×2b + a+c = 101(a+c) + 20b
abc - cba = 99(a-c)
```

## 35.10 Vedic Math Sutras (Key)

1. **Anurupyena**: Proportionality (for LCM, proportions)
2. **Sunyam Samyasamuccaye**: Zero sum method (factoring)
3. **Nikhilam**: All from 9, last from 10 (complement method for multiplication near powers of 10)
4. **Urdhva Tiryagbhyam**: Vertically and crosswise (general multiplication)
5. **Paravartya Yojayet**: Transpose and apply (division)
6. **Anurupyena Sutra**: Corollary ratios

## 35.11 Modular Arithmetic Quick Reference

```
(a + b) mod m = [(a mod m) + (b mod m)] mod m
(a × b) mod m = [(a mod m) × (b mod m)] mod m
(aⁿ) mod m = [(a mod m)ⁿ] mod m
(-1)ⁿ mod m: -1 if n odd, +1 if n even (then take mod)
```

## 35.12 Tricks for Large Remainders

**Step method**:
1. Find a pattern or power cycle
2. Use Euler/Fermat's theorem
3. Use negative remainders when helpful
4. Use CRT for complex cases

**Example**: 7^100 mod 100
7^1=7, 7^2=49, 7^3=343→43, 7^4→01 (cycle of 4)
100 mod 4 = 0 → use 7^4 mod 100 = 2401 mod 100 = 01

## 35.13 CAT-Level Number Theory Results

```
Sum of all n-digit numbers = (n-digit count) × (sum of digits) × (10^(n-1) + 10^(n-2) + ... + 1) / (n digits per number)
Number of n-digit numbers = 9 × 10^(n-1)
Sum of all n-digit numbers = (Sum formula using AP)

For 1 to 9: Sum = 45
For 10 to 99: Sum = 4905
All 2-digit numbers: Sum = (10+11+...+99) = 4905
```

## 35.14 CAT Strategy Tips

1. **Don't compute unnecessarily**: Estimate, approximate
2. **Use options**: Back-solve from answer choices
3. **Elimination**: Knock out clearly wrong answers
4. **Digit analysis**: Use unit digits for quick elimination
5. **Parity check**: Odd/even analysis
6. **Sign check**: Positive/negative analysis
7. **Boundary conditions**: Check extreme values
8. **Symmetry**: Many CAT problems have symmetric solutions

---

# APPENDIX A: ALGEBRAIC IDENTITIES COMPENDIUM

```
(a+b)² = a²+2ab+b²
(a-b)² = a²-2ab+b²
(a+b)(a-b) = a²-b²
(a+b)³ = a³+3a²b+3ab²+b³
(a-b)³ = a³-3a²b+3ab²-b³
a³+b³ = (a+b)(a²-ab+b²)
a³-b³ = (a-b)(a²+ab+b²)
(a+b+c)² = a²+b²+c²+2(ab+bc+ca)
(a+b+c)³ = a³+b³+c³+3(a+b)(b+c)(c+a)
a³+b³+c³-3abc = (a+b+c)(a²+b²+c²-ab-bc-ca)
a⁴-b⁴ = (a²+b²)(a+b)(a-b)
a⁵+b⁵ = (a+b)(a⁴-a³b+a²b²-ab³+b⁴)
a⁵-b⁵ = (a-b)(a⁴+a³b+a²b²+ab³+b⁴)
(a+b)⁴ = a⁴+4a³b+6a²b²+4ab³+b⁴
(a-b)⁴ = a⁴-4a³b+6a²b²-4ab³+b⁴
a²+b²+c²-ab-bc-ca = (1/2)[(a-b)²+(b-c)²+(c-a)²]
(a²+b²)(c²+d²) = (ac+bd)²+(ad-bc)² = (ac-bd)²+(ad+bc)²
(a²+b²+c²)(x²+y²+z²) ≥ (ax+by+cz)²
```

---

# APPENDIX B: GEOMETRIC FORMULAS QUICK REFERENCE

## B.1 All Triangle Centers

| Center | Construction | Special Property |
|--------|-------------|-----------------|
| Centroid G | Medians | Divides median 2:1 |
| Orthocenter H | Altitudes | H is on vertex for right triangle |
| Circumcenter O | ⊥ bisectors | Equal dist from vertices = R |
| Incenter I | Angle bisectors | Equal dist from sides = r |
| Excenters | External bisectors | 3 excenters per triangle |

## B.2 Euler Line

Circumcenter O, Centroid G, Orthocenter H are collinear.
```
OG : GH = 1 : 2
OH = 3 × OG
```

## B.3 Nine-Point Circle

The nine-point circle passes through:
- Midpoints of the 3 sides
- Feet of the 3 altitudes
- Midpoints of AH, BH, CH (H = orthocenter)

Nine-point circle radius = R/2.

---

# APPENDIX C: TRIGONOMETRIC IDENTITIES COMPENDIUM

## C.1 Sum Formulas

```
sin A + sin B = 2 sin[(A+B)/2] cos[(A-B)/2]
sin A - sin B = 2 cos[(A+B)/2] sin[(A-B)/2]
cos A + cos B = 2 cos[(A+B)/2] cos[(A-B)/2]
cos A - cos B = -2 sin[(A+B)/2] sin[(A-B)/2]
tan A + tan B = sin(A+B)/(cos A cos B)
tan A - tan B = sin(A-B)/(cos A cos B)
cot A + cot B = sin(A+B)/(sin A sin B)
```

## C.2 Product Formulas

```
sin A sin B = (1/2)[cos(A-B) - cos(A+B)]
cos A cos B = (1/2)[cos(A-B) + cos(A+B)]
sin A cos B = (1/2)[sin(A+B) + sin(A-B)]
cos A sin B = (1/2)[sin(A+B) - sin(A-B)]
```

## C.3 Powers of Trig Functions

```
sin²A = (1 - cos 2A)/2
cos²A = (1 + cos 2A)/2
sin³A = (3 sinA - sin 3A)/4
cos³A = (3 cosA + cos 3A)/4
sin⁴A = (3 - 4cos 2A + cos 4A)/8
cos⁴A = (3 + 4cos 2A + cos 4A)/8
```

---

# APPENDIX D: IMPORTANT CONSTANTS AND APPROXIMATIONS

```
π = 3.14159265358979...
π² = 9.8696... ≈ 10
π/4 = 0.7854
2π = 6.2832
π/180 = 0.01745 (degrees to radians)
180/π = 57.296 (radians to degrees)
e = 2.71828182845...
e² = 7.389
ln 2 = 0.6931
ln 10 = 2.3026
log e = 0.4343
φ (Golden ratio) = (1+√5)/2 = 1.61803...
φ² = φ + 1 = 2.618...
1/φ = φ - 1 = 0.618...
√2 = 1.41421356...
√3 = 1.73205080...
√5 = 2.23606797...
√6 = 2.44948975...
√7 = 2.64575131...
∛2 = 1.25992...
∛3 = 1.44225...
∛5 = 1.70997...
```

---

# APPENDIX E: SHORTCUTS FOR SPECIFIC CAT QUESTION TYPES

## E.1 "Find the value of" type

- Use given condition to derive relationship
- Often use AM-GM or substitution
- Look for telescoping or simplification

## E.2 "How many" Counting type

- Use inclusion-exclusion for overlapping conditions
- Break into cases
- Use combinatorics formulas directly

## E.3 Optimization Problems

- For max area with given perimeter → square/circle
- For min perimeter with given area → square/circle
- AM-GM gives min/max conditions

## E.4 Data Sufficiency

- Check each statement alone first
- Check together if neither alone is sufficient
- Look for whether value can be uniquely determined

## E.5 Word Problems Setup

1. Define variables clearly
2. Translate each sentence to equation
3. Solve system
4. Check answer in context

---

# APPENDIX F: SPECIAL SEQUENCES AND SERIES

## F.1 Fibonacci Sequence

1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, …
```
F(n) = F(n-1) + F(n-2), F(1) = F(2) = 1
F(n) = [φⁿ - ψⁿ] / √5 where φ=(1+√5)/2, ψ=(1-√5)/2
GCD(F(m), F(n)) = F(GCD(m,n))
Σᵢ₌₁ⁿ F(i) = F(n+2) - 1
```

## F.2 Catalan Numbers

```
Cₙ = (2n)! / [(n+1)! n!] = ⁿCₙ/(n+1)
C₀=1, C₁=1, C₂=2, C₃=5, C₄=14, C₅=42
Counts: triangulations, balanced parentheses, valid BSTs
```

## F.3 Stirling Numbers

Second kind S(n,k): ways to partition n into k non-empty subsets.
```
S(n,1) = 1, S(n,n) = 1
S(n,2) = 2^(n-1) - 1
S(n,k) = k×S(n-1,k) + S(n-1,k-1)
```

---

# APPENDIX G: ADVANCED NUMBER THEORY

## G.1 Congruences

```
a ≡ b (mod m) iff m | (a-b)
a ≡ a (mod m) [reflexive]
a ≡ b → b ≡ a [symmetric]
a ≡ b, b ≡ c → a ≡ c [transitive]
If a ≡ b and c ≡ d (mod m): a+c ≡ b+d, ac ≡ bd
```

## G.2 Quadratic Residues

a is a quadratic residue mod p (prime) if x² ≡ a (mod p) has solution.
Number of QRs mod p = (p-1)/2.

## G.3 Lifting the Exponent Lemma

For odd prime p, p | a-b but p∤a, p∤b:
```
vₚ(aⁿ - bⁿ) = vₚ(a-b) + vₚ(n)
```

## G.4 Sum of Digits and Divisibility

```
Digit sum of n ≡ n (mod 9)
Alternating digit sum of n ≡ n (mod 11)
Last digit of n ≡ n (mod 10)
Last two digits of n ≡ n (mod 100)
```

---

# QUICK REFERENCE CARD

## Most Used Formulas at a Glance

```
AREA: Triangle = (1/2)bh, Circle = πr², Rect = lb, Trapezoid = (1/2)(a+b)h
VOLUME: Sphere = (4/3)πr³, Cylinder = πr²h, Cone = (1/3)πr²h, Cube = a³
DISTANCE: √[(x₂-x₁)²+(y₂-y₁)²]
QUADRATIC ROOTS: x = [-b ± √(b²-4ac)] / 2a
SI: PNR/100    CI: P(1+R/100)ⁿ - P
SPEED: D/T    WORK: 1/a + 1/b (combined rate)
AP: aₙ = a+(n-1)d, Sₙ = n/2[2a+(n-1)d]
GP: aₙ = arⁿ⁻¹, S∞ = a/(1-r) for |r|<1
nCr = n!/[r!(n-r)!]    nPr = n!/(n-r)!
PROB: P(A∪B) = P(A)+P(B)-P(A∩B)
SIN RULE: a/sinA = b/sinB = c/sinC = 2R
COS RULE: a² = b²+c²-2bc cosA
```

---

*This document covers 35 major topics with 2200+ formulas, concepts, properties, identities, theorems, shortcuts, and tricks for CAT Mathematics. Regular practice and revision of these formulas is key to mastery.*

**Last Updated**: CAT 2024-25 Syllabus Coverage  
**Difficulty Level**: Foundation → Advanced → CAT Expert Level  
**Total Sections**: 35 + 7 Appendices = 42 sections

---

> 💡 **Study Tip**: Don't just memorize; understand derivations. CAT tests application, not just recall. Practice each formula with at least 5 problems.