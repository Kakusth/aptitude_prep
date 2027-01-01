# Technical Aptitude — Placement Revision Notes

## 1. Pseudocode and output prediction
- Trace variables line by line; maintain a small table of variable values.
- Track loop start, condition, update and termination separately.
- Check whether loop bounds are inclusive (< vs ≤).
- Distinguish assignment (=) from comparison (==) where the language uses both.
- Integer division discards the fractional part in many common languages; verify language rules.
- Modulo gives remainder; be careful with negative operands because language behavior can differ.
- Arrays are commonly zero-indexed: n elements have indices 0 to n−1.
- For nested loops, count iterations; simple nested n×m loops perform n·m body executions.
- Break exits the nearest loop; continue skips to the next iteration.
- Recursion: identify base case, recursive call and return/unwinding order.
- Short-circuit AND stops when first condition is false; OR stops when first condition is true.

**Trace template:** iteration | variable values before | condition | output | update.

## 2. Complexity basics
| Pattern | Typical time |
|---|---|
| Single statement | O(1) |
| One loop to n | O(n) |
| Two nested loops to n | O(n²) |
| Three nested loops to n | O(n³) |
| Repeatedly halve/double n | O(log n) |
| Loop n with inner log n | O(n log n) |
| Two separate loops n and n | O(n), not O(n²) |
| Sorting with efficient comparison sort | Usually O(n log n) |

- Drop constants and lower-order terms: O(3n²+5n+2)=O(n²).
- Space complexity measures extra memory, including recursion stack where relevant.
- Binary search requires sorted/search-ordered data and takes O(log n).

## 3. Programming logic essentials
- If/else: check boundary conditions and branch order.
- Loops: initialize, test, update; missing update may cause an infinite loop.
- Arrays: check index range and off-by-one errors.
- Strings: check length, indexing, case sensitivity and immutability rules of the language.
- Functions: distinguish parameter from argument; trace return values.
- Recursion: every path must reach a base case.
- Sorting/searching: know linear search O(n), binary search O(log n), common sorting idea and complexity.
- Data structures: array (indexed), linked list (nodes), stack (LIFO), queue (FIFO), hash map (key-value), set (unique elements), tree (hierarchy), graph (vertices/edges).

## 4. Flowcharts
- Oval: start/end.
- Rectangle: process/calculation.
- Parallelogram: input/output.
- Diamond: decision (branches such as Yes/No).
- Arrow: flow direction.
- Trace every branch; ensure loops have a path back to the decision and a valid exit.

## 5. Debugging checklist
1. Reproduce the problem with the smallest input.
2. Check syntax and variable initialization.
3. Check boundary cases: empty, one element, zero, negative, maximum/minimum.
4. Check loop bounds and array indices.
5. Check data types, overflow and integer division.
6. Check null/empty values.
7. Verify expected vs actual output at each step.
8. Change one cause at a time and retest.

## 6. SQL essentials
- SELECT columns FROM table;
- WHERE filters rows before grouping.
- GROUP BY creates groups; HAVING filters groups after aggregation.
- ORDER BY sorts output; ASC default in many systems, DESC descending.
- COUNT(*) counts rows; COUNT(column) ignores NULL values.
- SUM, AVG, MIN, MAX are aggregate functions.
- DISTINCT removes duplicate result rows/values.
- INNER JOIN returns matching rows.
- LEFT JOIN returns all left rows plus matches; unmatched right columns become NULL.
- RIGHT JOIN is the reverse; FULL OUTER JOIN keeps unmatched rows from both sides where supported.
- Primary key uniquely identifies a row and cannot be NULL.
- Foreign key references a key in another table.
- WHERE col IS NULL, not WHERE col = NULL.
- BETWEEN includes both endpoints in standard SQL.
- LIKE: % means any sequence; _ means one character.
- DELETE removes rows; TRUNCATE removes all rows (implementation/transaction behavior varies); DROP removes the table object.
- INSERT adds rows; UPDATE changes existing rows.
- Normalization reduces redundancy and update anomalies.

**Logical query order (conceptual):** FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT/OFFSET. This helps explain why aggregate filters belong in HAVING.

## 7. Computer fundamentals
- CPU: control unit, ALU and registers; executes instructions.
- RAM: volatile working memory; ROM/non-volatile storage retains data without power.
- Cache: small, fast memory near CPU; generally faster than RAM.
- OS manages processes, memory, files, devices and security.
- Process = running program; thread = execution unit within a process.
- Compiler translates source program; interpreter executes through an implementation-specific runtime; many languages combine approaches.
- Database stores structured data; DBMS manages storage, queries, access and integrity.
- Network basics: IP identifies a network interface logically; MAC is a link-layer hardware/interface address; DNS maps names to addresses; HTTP is an application protocol.
- HTTP vs HTTPS: HTTPS protects HTTP communication using TLS.
- TCP is reliable, connection-oriented transport; UDP is connectionless with lower overhead and no delivery guarantee.
- OSI layers: Physical, Data Link, Network, Transport, Session, Presentation, Application.

## 8. Language-neutral traps
- Check integer vs floating-point division.
- Check operator precedence and parentheses.
- Check pre/post increment when the language uses them.
- Check pass-by-value/reference semantics in the language.
- Check whether strings/arrays are mutable.
- Check overflow and type conversion.
- Check short-circuit behavior.
- Never assume code behavior from Java/C/Python interchangeably; language rules differ.
