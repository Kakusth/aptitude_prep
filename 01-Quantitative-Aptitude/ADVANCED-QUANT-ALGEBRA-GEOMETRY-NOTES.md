# Algebra, Modern Mathematics, Geometry & Mensuration

## 1. Algebra essentials
Identities:
- (a+b)² = a²+2ab+b²
- (a−b)² = a²−2ab+b²
- a²−b² = (a−b)(a+b)
- (a+b)³ = a³+3a²b+3ab²+b³
- (a−b)³ = a³−3a²b+3ab²−b³
- a³+b³ = (a+b)(a²−ab+b²)
- a³−b³ = (a−b)(a²+ab+b²)

Linear equations: isolate the variable; perform the same operation on both sides.
For simultaneous equations, use elimination when coefficients can be aligned; use substitution when one variable is already isolated.

Quadratic equation ax²+bx+c=0:
- Roots = [−b ± √(b²−4ac)]/(2a).
- Sum of roots = −b/a; product = c/a.
- Discriminant D=b²−4ac: positive → two distinct real roots; zero → equal real roots; negative → no real roots.
- If roots are α, β, equation is x²−(α+β)x+αβ=0.

**Shortcut:** For integer roots, test factor pairs of ac or use sum/product rather than applying the quadratic formula immediately.

## 2. Inequalities and equations
- When multiplying/dividing an inequality by a negative number, reverse the inequality sign.
- For absolute value: |x|=a (a≥0) gives x=a or x=−a.
- Translate words carefully: at least ≥; at most ≤; greater than >; less than <.
- For word problems, define variables with units and write the relationship before solving.

## 3. Number series and missing terms
Check patterns in this order:
1. First differences.
2. Second differences.
3. Multiplication/division pattern.
4. Alternating subsequences (odd and even positions separately).
5. Squares, cubes, primes, factorials.
6. Difference of squares/cubes or increasing increments.
7. Digit-based pattern.

**Tip:** Write differences below the series. For alternating patterns, split positions 1,3,5 and 2,4,6.

## 4. Permutation and combination
- n! = n(n−1)...1; 0! = 1.
- Permutations (order matters): nPr = n!/(n−r)!.
- Combinations (order does not matter): nCr = n!/[r!(n−r)!].
- nCr = nC(n−r); nPr = nCr × r!.
- Circular arrangement of n distinct people around a round table = (n−1)! when rotations are considered identical.
- If objects repeat: arrangements = n!/(p!q!...).
- “Together” restriction: treat the required group as one block, arrange blocks, then arrange within the block.
- “Not together”: total arrangements − arrangements together.
- Identical positions / repeated objects require division by their factorial counts.

**Decision rule:** Select/committee/team → combination. Rank/order/seat/sequence/password → permutation. If order changes the outcome, use permutation.

## 5. Probability
- Probability = favourable outcomes/total equally likely outcomes.
- 0 ≤ P(E) ≤ 1.
- P(not E)=1−P(E).
- P(A or B)=P(A)+P(B)−P(A and B).
- If mutually exclusive, P(A and B)=0.
- If independent, P(A and B)=P(A)P(B).
- Conditional probability P(A|B)=P(A and B)/P(B), if P(B)>0.
- “At least one” → 1−P(none).
- For repeated independent trials, multiply probabilities for a specified sequence.

**Trap:** Mutually exclusive and independent are not the same. Non-zero mutually exclusive events are dependent.

## 6. Set theory and Venn diagrams
- n(A∪B)=n(A)+n(B)−n(A∩B).
- For three sets: n(A∪B∪C)=sum of singles−sum of pairwise intersections+triple intersection.
- “Neither” = total−union.
- Draw regions first; fill the most constrained/intersection information before the single-set-only regions.

## 7. AP and GP
Arithmetic progression:
- nth term: aₙ=a+(n−1)d.
- Sum: Sₙ=n/2[2a+(n−1)d] = n(first+last)/2.

Geometric progression:
- nth term: aₙ=ar^(n−1).
- Sum for r≠1: Sₙ=a(rⁿ−1)/(r−1).
- Infinite sum for |r|<1: S∞=a/(1−r).

## 8. Geometry quick facts
- Triangle angle sum = 180°; exterior angle = sum of two opposite interior angles.
- Pythagoras (right triangle): hypotenuse² = other side² + other side².
- Common Pythagorean triples: 3-4-5; 5-12-13; 8-15-17; 7-24-25 and multiples.
- Equilateral triangle: each angle 60°; height = √3a/2; area = √3a²/4.
- Isosceles triangle: equal sides have equal opposite angles.
- Similar triangles: corresponding angles equal; corresponding sides proportional; area ratio = square of side ratio.
- Quadrilateral angle sum = 360°.
- Polygon interior angle sum = (n−2)×180°.
- Each exterior angle of a regular n-gon = 360°/n.
- Circle: circumference = 2πr; area = πr².
- Arc length = (θ/360°)×2πr; sector area = (θ/360°)×πr².
- Tangent at a point is perpendicular to the radius at that point.
- Angle in a semicircle is 90°.

## 9. Mensuration formulas
2D:
- Rectangle: area lb; perimeter 2(l+b).
- Square: area a²; perimeter 4a; diagonal a√2.
- Triangle: area ½bh; Heron: √[s(s−a)(s−b)(s−c)], s=(a+b+c)/2.
- Parallelogram: area bh.
- Trapezium: area ½(sum of parallel sides)×height.
- Rhombus: area ½d₁d₂.
- Circle: πr²; circumference 2πr.

3D:
- Cuboid: volume lbh; TSA 2(lb+bh+hl).
- Cube: volume a³; TSA 6a²; diagonal a√3.
- Cylinder: volume πr²h; CSA 2πrh; TSA 2πr(h+r).
- Cone: volume ⅓πr²h; slant height l=√(r²+h²); CSA πrl; TSA πr(l+r).
- Sphere: volume 4/3πr³; surface area 4πr².
- Hemisphere: volume 2/3πr³; CSA 2πr²; TSA 3πr².

**Scaling shortcut:** If every linear dimension is multiplied by k, perimeter scales by k, area by k², and volume by k³.

## 10. Exam traps
- Similar-triangle area ratio is the square of side ratio.
- Keep radius and diameter distinct.
- Surface area uses square units; volume uses cubic units.
- For circular arrangements, fix one person to remove rotational duplicates.
- “At least one” is usually easier through the complement.
- Check whether order matters before choosing nPr or nCr.
