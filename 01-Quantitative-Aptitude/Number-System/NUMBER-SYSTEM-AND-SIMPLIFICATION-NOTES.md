# Number System & Simplification — Placement Revision Notes

> Use this as a fast revision sheet after learning the concepts. Shortcuts are valid only under the stated conditions.

## 1. Number families
- Natural: 1, 2, 3, ... (some books include 0; check the convention).
- Whole: 0, 1, 2, ...
- Integers: ..., −2, −1, 0, 1, 2, ...
- Rational: expressible as p/q, q ≠ 0. Terminating and repeating decimals are rational.
- Irrational: non-terminating, non-repeating decimals such as √2 and π.
- Real: rational + irrational.
- Prime: exactly two positive factors, 1 and itself. 1 is neither prime nor composite.
- Co-prime: HCF is 1; the numbers need not themselves be prime.

## 2. Divisibility tests
| Divisor | Fast test |
|---|---|
| 2 | Last digit even |
| 3 | Sum of digits divisible by 3 |
| 4 | Last 2 digits divisible by 4 |
| 5 | Last digit 0 or 5 |
| 6 | Divisible by both 2 and 3 |
| 8 | Last 3 digits divisible by 8 |
| 9 | Sum of digits divisible by 9 |
| 10 | Last digit 0 |
| 11 | Difference between alternating digit sums is 0 or a multiple of 11 |
| 12 | Divisible by both 3 and 4 |
| 15 | Divisible by both 3 and 5 |
| 25 | Last 2 digits 00, 25, 50, 75 |

**11 test example:** For 918082, (9+8+8) − (1+0+2) = 22, so divisible by 11.

## 3. Prime factorization, factors and multiples
If N = p^a × q^b × r^c:
- Number of positive factors = (a+1)(b+1)(c+1).
- Sum of positive factors = [(p^(a+1)−1)/(p−1)] × [(q^(b+1)−1)/(q−1)] × ...
- Product of positive factors = N^(number of factors/2).
- A perfect square has even powers in its prime factorization.
- A perfect cube has powers divisible by 3.

**Shortcut:** To test primality, check divisibility only by primes up to √N. If none divide, N is prime.

## 4. HCF and LCM
For two positive integers a and b:
**a × b = HCF(a,b) × LCM(a,b)**

- HCF: take the smaller exponent of each common prime.
- LCM: take the larger exponent of every prime appearing.
- For fractions (positive): HCF = HCF(numerators)/LCM(denominators); LCM = LCM(numerators)/HCF(denominators).
- For same remainder questions: if numbers leave the same remainder on division by d, d divides every pairwise difference.
- Greatest divisor leaving the same remainder: HCF of differences.
- Least number divisible by all given numbers: their LCM.

**Trap:** The product identity above is for two integers, not a direct formula for three or more numbers.

## 5. Remainders and modular arithmetic
- (a+b) mod m = [(a mod m)+(b mod m)] mod m.
- (a×b) mod m = [(a mod m)(b mod m)] mod m.
- Reduce large numbers before multiplying.
- If a leaves remainder r, then a^n can be reduced using the repeating remainder cycle.
- For negative remainders, use the standard non-negative remainder: e.g. −1 mod 7 = 6.

**Remainder pattern:** Find powers of the base modulo m until a remainder repeats; use the cycle length to reduce the exponent.

## 6. Unit digit and cyclicity
Memorize unit-digit cycles:
- 0, 1, 5, 6: cycle length 1.
- 4, 9: cycle length 2.
- 2: 2, 4, 8, 6.
- 3: 3, 9, 7, 1.
- 7: 7, 9, 3, 1.
- 8: 8, 4, 2, 6.

**Method:** For a^n, divide n by the cycle length. Use the remainder as the cycle position; if remainder is 0, use the last position.

## 7. Factorials and trailing zeroes
- Trailing zeroes in n! = floor(n/5)+floor(n/25)+floor(n/125)+...
- Stop when the quotient becomes 0.
- Number of factors 2 in n! is floor(n/2)+floor(n/4)+floor(n/8)+...
- In a product, trailing zeroes = minimum count of paired 2s and 5s; usually 5s are fewer.
- Highest power of prime p dividing n! = floor(n/p)+floor(n/p²)+...

## 8. Fractions, decimals and comparison
- To compare positive fractions a/b and c/d, compare ad and bc; no decimal conversion needed.
- For a fraction of a number, multiply the number by numerator and divide by denominator.
- Terminating decimal: after reducing the fraction, denominator contains only factors 2 and/or 5.
- Recurring decimal: reduced denominator has another prime factor.
- Convert recurring decimals using algebra: set x equal to the decimal, multiply to align repeating parts, subtract.

Useful conversions:
| Fraction | Percent |
|---|---:|
| 1/2 | 50% |
| 1/3 | 33⅓% |
| 1/4 | 25% |
| 1/5 | 20% |
| 1/6 | 16⅔% |
| 1/8 | 12.5% |
| 1/9 | 11⅑% |
| 1/10 | 10% |
| 1/12 | 8⅓% |
| 1/16 | 6.25% |
| 1/20 | 5% |
| 1/25 | 4% |
| 1/40 | 2.5% |
| 1/50 | 2% |
| 1/100 | 1% |

## 9. Simplification, indices and surds
- Follow brackets → powers/roots → division/multiplication (left to right) → addition/subtraction (left to right).
- a^m × a^n = a^(m+n); a^m/a^n = a^(m−n); (a^m)^n = a^(mn).
- a^0 = 1 for a ≠ 0; a^(−n)=1/a^n.
- √(ab)=√a√b for non-negative a,b.
- Rationalize a denominator using the conjugate: (a+b)(a−b)=a²−b².
- Do not split √(a+b) into √a+√b; that is generally false.

## 10. Fast approach checklist
1. Check whether options allow divisibility, parity, unit-digit or estimation methods.
2. For large powers, reduce modulo the required divisor first.
3. For HCF/LCM, prime-factorize instead of listing multiples.
4. For factor-count questions, add 1 to each prime exponent and multiply.
5. For trailing zeroes, count factors of 5, not the visible zeroes.
6. For fraction comparison, cross-multiply.
7. For prime testing, stop at √N.

## Common traps
- 1 is not prime.
- A number divisible by 6 must be divisible by 2 and 3.
- HCF is never greater than the smallest input; LCM is never smaller than the largest.
- The digit-sum test works for 3 and 9, not for every divisor.
- In factorial trailing-zero questions, count 5, 25, 125, etc.
- Do not round intermediate values unless approximation is explicitly acceptable.

## Quick self-test
1. Is 91 prime? (No: 7 × 13.)
2. Number of factors of 360 = 2³×3²×5¹ → 4×3×2 = 24.
3. Trailing zeroes in 100! = 20+4 = 24.
4. Greatest number dividing 43, 91 and 183 leaving the same remainder = HCF(48, 140) = 4.
5. Unit digit of 7^202 = cycle length 4; 202 mod 4 = 2; answer 9.
