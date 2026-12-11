# Sample Suffix Array Construction with Skew Algorithm

This worked example constructs the suffix array of `T = zbananacbananac`, a string of length 15. 
Indices start at 0. Positions congruent to 0 modulo 3 are **red** (R). Positions congruent to 1 or 2 modulo 3 are **black** (B).

```text
i      0  1  2  3  4  5  6  7  8  9 10 11 12 13 14
T[i]   z  b  a  n  a  n  a  c  b  a  n  a  n  a  c
       R  B  B  R  B  B  R  B  B  R  B  B  R  B  B
```

## 1. Sort and name the black triples

For each black position `i`, take the triple `T[i..i+2]`. Use `$`, smaller than any character in `T`, to pad positions past the end. Sort the triples with radix sort and assign the same name to identical triples. The names start at 2 so that 0 and 1 can represent the markers in the reduced string.

| Triple | Starting positions | Name |
| --- | --- | ---: |
| `ac$` | 13 | 2 |
| `ana` | 2, 4, 11 | 3 |
| `ban` | 1, 8 | 4 |
| `c$$` | 14 | 5 |
| `cba` | 7 | 6 |
| `nac` | 5 | 7 |
| `nan` | 10 | 8 |

Read the names in increasing order of their original positions within each residue class, first class 1 and then class 2. Put `#` between the two sequences and `$` at the end. Their numeric codes are 1 and 0, respectively.

```text
Position in T'    0  1  2  3  4  5  6  7  8  9 10 11
T'                4  3  6  8  2  1  3  7  4  3  5  0
Position in T     1  4  7 10 13  #  2  5  8 11 14  $
```

The suffixes at positions 1 and 8 in `T` both begin with the triples `ban` and `ana`. Their corresponding suffixes in `T'` begin with `(4, 3, 6)` and `(4, 3, 5)`. Since `5 < 6`, position **8 comes before 1**. The third triples, `c$$` and `cba`, decide the comparison after six identical characters.

## 2. Run Skew recursively on the reduced string

Apply the same modulo-3 partition to the **indices of `T'`**. Since 0 already occurs in `T'`, use `-1` as padding beyond its end. At this level, all black triples are distinct.

| Position in `T'` | Triple | Black suffix rank |
| ---: | --- | ---: |
| 11 | `(0, -1, -1)` | 1 |
| 5 | `(1, 3, 7)` | 2 |
| 4 | `(2, 1, 3)` | 3 |
| 1 | `(3, 6, 8)` | 4 |
| 8 | `(4, 3, 5)` | 5 |
| 10 | `(5, 0, -1)` | 6 |
| 2 | `(6, 8, 2)` | 7 |
| 7 | `(7, 4, 3)` | 8 |

The order of the triples gives the order of the black suffixes of `T'` directly. To sort the red suffixes, use the pair consisting of the first symbol and the rank of the black suffix starting one position later. The sorted keys are `9 → (3, 6)`, `6 → (3, 8)`, `0 → (4, 4)`, and `3 → (8, 3)`.

Merge the two lists using the rule in [Step 4](#4-merge-the-two-lists).

```text
Black suffixes of T'   [11, 5, 4, 1, 8, 10, 2, 7]
Red suffixes of T'     [9, 6, 0, 3]
Suffix array of T'     [11, 5, 4, 9, 1, 6, 8, 0, 10, 2, 7, 3]
```

Map the indices of `T'` back to positions in `T` using the table in Step 1, skipping indices 5 and 11, which hold the markers. This gives the sorted black suffixes of `T` and their ranks `rank(i)`.

| Position in `T` | 13 | 11 | 4 | 2 | 8 | 1 | 14 | 7 | 5 | 10 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Rank | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

## 3. Sort the red suffixes of the original string

For each red position `i`, sort by the pair `(T[i], rank(i+1))`. When the first characters are equal, the rank of the black suffix at `i+1` determines the order.

| Red position `i` | Key `(T[i], rank(i+1))` |
| ---: | --- |
| 6 | `(a, 8)` |
| 9 | `(a, 10)` |
| 12 | `(n, 1)` |
| 3 | `(n, 3)` |
| 0 | `(z, 6)` |

The sorted red suffixes start at `[6, 9, 12, 3, 0]`.

## 4. Merge the two lists

Compare the head of the red list, `i`, with the head of the black list, `j`. Use the following keys, comparing each pair of keys lexicographically.

| Black position `j` modulo 3 | Red key | Black key |
| ---: | --- | --- |
| 1 | `(T[i], rank(i+1))` | `(T[j], rank(j+1))` |
| 2 | `(T[i], T[i+1], rank(i+2))` | `(T[j], T[j+1], rank(j+2))` |

After skipping one or two characters, both remaining suffixes start at black positions or are empty. Use rank 0 for an empty suffix and the padding symbol for any character past the end of the string.

- **6 vs. 13.** Compare `(a, 8)` with `(a, 7)`. Output **13**.
- **6 vs. 11.** Compare `ac` with `an`. Output **6**.
- **9 vs. 11.** Both start with `an`. Compare `rank(11) = 2` with `rank(13) = 1`. Output **11**.

Each row below records one merge step. The last column gives the LCP with the suffix in the previous row.

| Red head | Black head | Output position | Suffix | LCP |
| ---: | ---: | ---: | --- | ---: |
| 6 | 13 | 13 | `ac` | — |
| 6 | 11 | 6 | `acbananac` | 2 |
| 9 | 11 | 11 | `anac` | 1 |
| 9 | 4 | 4 | `anacbananac` | 4 |
| 9 | 2 | 9 | `ananac` | 3 |
| 12 | 2 | 2 | `ananacbananac` | 6 |
| 12 | 8 | 8 | `bananac` | 0 |
| 12 | 1 | 1 | `bananacbananac` | **7** |
| 12 | 14 | 14 | `c` | 0 |
| 12 | 7 | 7 | `cbananac` | 1 |
| 12 | 5 | 12 | `nac` | 0 |
| 3 | 5 | 5 | `nacbananac` | 3 |
| 3 | 10 | 10 | `nanac` | 2 |
| 3 | — | 3 | `nanacbananac` | 5 |
| 0 | — | 0 | `zbananacbananac` | 0 |

**Final suffix array**

```text
[13, 6, 11, 4, 9, 2, 8, 1, 14, 7, 12, 5, 10, 3, 0]
```

## Reference

Juha Kärkkäinen, Peter Sanders, and Stefan Burkhardt. [Linear Work Suffix Array Construction](https://www.cs.helsinki.fi/u/tpkarkka/publications/jacm05-revised.pdf). *Journal of the ACM*, 2006.
