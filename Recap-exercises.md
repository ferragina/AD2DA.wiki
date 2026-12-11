## Integer coding

### Variable bytes encoding

Suppose that an integer sequence contains the values

 *7* (200 times)
 *22* (100 times)
 *64* (50 times)
 *250* (20 times)

Estimate the space usage of variable byte encoding using 8-bit blocks (7 data + 1 continuation) or 4-bit blocks (3 data + 1 continuation).


### Gamma encoding

Which are the smallest and the largest integer representable with a Gamma code of 17 bits?


<details>

<summary>Hint</summary>

The codeword starts with $0^{8}1$

</details>	


Decode the sequence $0110011000110000110000011000$


### Delta encoding

* Decode the sequence $(10)^{16}1$ (33 bits in total)

* Decode the sequence $01100110001100001100000110$

* Which is the first value obtained by delta-decoding the sequence $0^5 1 0^{55} 1 0^{55} \cdots$


### Comparison of encoding lengths

Encode the integers 10, 20, 30, 40 with Gamma, Delta and plain Variable-byte encoding (7+1). Which is the one producing the smallest total length?

<details>

<summary>Hint</summary>

Total lengths: 36 bits (Gamma and Delta), 32 bits (VB). 

</details>  




### Elias-Fano encoding 


Encode the sequence of integers: $2, 3, 5, 8, 13, 21, 34$ belonging to the universe $[0,40)$

<details>
<summary>Hint</summary>

$\ell=3,\; |L| = 21,\; |H|=12.$
</details>  



The Elias-Fano coding of a sequence of integers in $[0,101)$ is 
L = `00000000100001100011`, H= `11100010`. Which is the largest integer in the sequence? 

Find a sequence of 4 increasing integers, whose Elias-Fano encoding returns an array $L$ of all 0's


## Suffix tree, suffix array, LCP array

### Suffix tree

How many nodes are there in the suffix tree of `abcd$`. Justify your answer.  

### LCP array

Which is the LCP array of the string  aaa...aa$ ($n$ a's in total)?

### Longest common substring 

Show how to compute in linear time the lexicographically smaller longest common substring between S and T, using the suffix tree for the string `S#T$`'. Next, show how to solve the problem still in linear time using the Suffix Aray and LCP array  of S#T$.


## BWT, FM-index and Wavelet trees


### Sample search on a FM-index


(Arrays and strings a 0-based).


Your are given the BWT string L = `cnnnnbbczaaaaaa$` of an unknown input string. 

1. Show that using two wavelet trees of appropriate shape you can represent L in 22 bits overall (considering only the bit strings associated to the internal nodes)

2. Show how to use the backward search procedure to find the occurrences of the substring `ban` (hint: there are 2 of them)

3. Assume we store the SA entries which are multiple of 5, ie `sa[0]=15`, `sa[12]=5`, `sa[13]=10`, `sa[15]=0`.   Count the number of backward steps required to locate the occurrences of `ban`. (solution: 3 steps for the first occurrence, 1 for the second). 

4. Invert the BWT and verify that the occurrences of `ban` are indeed at positions 8 and 1. 





### FM-index space usage (2025)

Suppose we want to build an FM-index for a sequence of length $2^{32}$ over an alphabet of size 4, so that each character can be represented with two bits. 

To represent the column $L$ and support rank operations over it, we consider the following two strategies:

1. As in Ben Langmead slides, store $L$ and a sample of the rank values for each alphabet symbol, sampling one position every 512. 

2. Use a wavelet tree in which in each node the rank1 operation is supported using a 25% overhead over the plain bit array.

Compare the space usage and running time of the two solutions. More in general, for which alphabet sizes the Wavelet tree approach is using less space than the sampling approach?


<details>

<summary>Hint</summary>

Strategy 1 takes $2|L|$ bits for $L$, and $|L|/512$ times 4 (the alphabet size), times 32 (bits for each sample) bits for the sampled rank values. 

</details>  



### FM-index locate operation

Let `gsysnss.mm..isi$siih` denote the BWT of an unknown string (note `$` < `.` < any other char). In addition to the BWT, the index stores  the positions of the suffix array entries which are multiple of 5 (counting from 0): sa[8]=5, sa[14]=10, sa[15]=0, sa[16]=15. 

Using the backward search procedure, we find that the pattern `miss` appears twice, in rows 10 and 11 of the rotations matrix. Describe the steps required for computing the position of the two occurrences in the indexed texts, and in particular detail with rank operations over the BWT are required for the computation.

### FM-index locate space

Estimate the total size usage of the sampled Suffix Array for a 4GB text over an alphabet of size 4, assuming that in order to locate a position of an occurrence we want to execute at most 32 applications of the LF-map. Which is the answer if the alphabet has size 16?




### Invalid BWTs

Let L denote the BWT of a string over the alphabet  `$` < `a` < `b`.  

1. prove that it cannot be L[0] = `$`
2. prove that L cannot start with `BAA`


<details>

<summary>Hint</summary>

The LF-map must be an order-n cycle, so we cannot have LF(i)=i.

</details>	


### Wavelet trees

* Consider a balanced WT of height 4 storing a sequence of n integers in the range [0,15]. Describe a procedure for *counting* the number of elements in the sequence greater of equal to 5, using a single tree traversal. Generalize replacing 5 with an arbitrary integer between 0 and 15. 

* Draw the shape of a Wavelet Tree for the integers 1,2,3,4,5, in which the root-to-leaf path for integer $i$, $i=1,\ldots,5$ has length at most equal to the length of the binary string $\gamma(i)$
 
* Using Kraft inequality, prove that there cannot be a wavelet tree with 5 leaves at depth respectively 1, 2, 3, 3, 3.

* Estimate the extra space of a wavelet tree in which the binary rank operation is supported splitting the inputs in blocks of size 512 and for each block using a block count of size 64 and 7 mini-block counts of 9 bits each. Which is the size of a mini-block? 

* The `popcount` operation computes in constant time the number of 1's in a 64 bit integer. Which is the fastest way to compute the number of  1's among the first 20 bits of an integer?


## Applications of hash functions


### Cuckoo hashing

Start with a single empty hash table `T` of size **11**, with slots numbered 0 through 10. Each key `k` can go in either `T[h1(k)]` or `T[h2(k)]`. The two hash functions index the same table. The symbol `//` denotes integer division (as in Python).

```text
h1(k) = k mod 11
h2(k) = ((k // 11) + 2) mod 11
```

Always start each insertion at `h1(k)` (even when `h2(k)` is empty). If the target slot is occupied, put the incoming key there and move the displaced key to its other candidate slot. Continue until a key reaches an empty slot.

1. Insert **12, 1, 13, and 24**, in that order. Show each displacement and give the final contents of all 11 slots.
2. Which slots do you inspect when looking up key **1**? 
3. Can key **133** also be stored with these hash functions? Justify your answer using the keys' candidate slots or the cuckoo graph.


<details>

<summary>Solution</summary>


**1. Insert the four keys**

First compute both candidate slots for each key.

| Key | `h1(k)` | `h2(k)` |
| ---: | ---: | ---: |
| 12 | 1 | 3 |
| 1 | 1 | 2 |
| 13 | 2 | 3 |
| 24 | 2 | 4 |
| 133 | 1 | 3 |

- **Insert 12.** Slot 1 is empty, so put 12 there.
- **Insert 1.** Put 1 in slot 1, displacing 12. The other candidate for 12 is slot 3, which is empty.
- **Insert 13.** Slot 2 is empty, so put 13 there.
- **Insert 24.** Slot 2 is occupied. Follow the displacement chain below.

| Step | Key being placed | Target slot | Displaced key | Next slot |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 24 | 2 | 13 | 3 |
| 2 | 13 | 3 | 12 | 1 |
| 3 | 12 | 1 | 1 | 2 |
| 4 | 1 | 2 | 24 | 4 |
| 5 | 24 | 4 | — | — |

At step 4, we revisit slot 2, which now contains 24. Key 1 takes that slot and 24 moves to its other candidate, the empty slot 4. Slot 2 is an `h1` candidate for 24 and an `h2` candidate for key 1.

| Slot | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Key | — | 12 | 1 | 13 | 24 | — | — | — | — | — | — |


**2. Look up key 1**

Check slot `h1(1) = 1`, which contains 12. Then check slot `h2(1) = 2`, which contains 1. Lookup takes at most two slot inspections, even when insertion displaces several keys.


**3. Try to insert 133**

**No placement exists with the original hash functions.** The four keys 12, 1, 13, and 133 have candidate slots only in the set `{1, 2, 3}`. Four keys cannot fit in three slots, regardless of where key 24 is stored.

In the cuckoo graph, slots are vertices and keys are edges between their candidate slots. The edges for 12, 1, and 13 form a triangle on slots 1, 2, and 3. Key 24 adds the edge from slot 2 to slot 4. Key 133 then adds a parallel edge to the edge for 12, giving the connected component **five edges and four vertices**. A placement would have to assign every edge to a distinct endpoint, which is impossible.

One way to recover is to rebuild the table with a new hash function. Keep `h2` and use this illustrative replacement for `h1`.

```text
h1_new(k) = (k + 4 * (k // 121)) mod 11
```

Reinserting 12, 1, 13, and 24 in the same order gives the table above. Now `h1_new(133) = 5`, so 133 goes straight into the empty slot 5.


</details>    




### Order-Preserving Minimal Perfect Hashing


Consider the following two hash functions (the symbol `//` denotes integer division as in Python):

```text
h1(k) = k mod 11
h2(k) = ((k // 11) + 2) mod 11
```

Construct an **order-preserving minimal perfect hash function (OPMPHF)** for `S = {12, 13, 24, 36, 47}`. Use increasing numerical order, so the smallest key must map to 0 and the largest to 4.

1. Draw the graph with vertices 0 through 10 and one edge per key connecting its two hash positions.
2. Assign labels `g[0], …, g[10]` so that `F(k) = (g[h1(k)] + g[h2(k)]) mod 5` equals the zero-based rank of every key in `S`.
3. Give the complete label array and verify the five outputs.


<details>

<summary>Solution</summary>

**1. Build the graph**

| Key `k` | `h1(k)` | `h2(k)` | Desired output `rank(k)` |
| ---: | ---: | ---: | ---: |
| 12 | 1 | 3 | 0 |
| 13 | 2 | 3 | 1 |
| 24 | 2 | 4 | 2 |
| 36 | 3 | 5 | 3 |
| 47 | 3 | 6 | 4 |

The five edges form a tree on vertices 1 through 6. The other five vertices are isolated.

```mermaid
flowchart TD
    V3["3"] ---|12| V1["1"]
    V3 ---|13| V2["2"]
    V2 ---|24| V4["4"]
    V3 ---|36| V5["5"]
    V3 ---|47| V6["6"]
```

**2. Assign the vertex labels**

For an edge `(u, v)` labeled with key `k`, require `g[u] + g[v] ≡ rank(k) (mod 5)`. Root the tree at vertex 3 and choose `g[3] = 2`. Once a parent's label is known, set the child's label to `(rank(k) - g[parent]) mod 5`. Each child has just one parent, so this traversal satisfies every edge constraint.

| Edge traversed | Key | Calculation | Child label |
| --- | ---: | --- | --- |
| 3 → 1 | 12 | `(0 - 2) mod 5` | `g[1] = 3` |
| 3 → 2 | 13 | `(1 - 2) mod 5` | `g[2] = 4` |
| 2 → 4 | 24 | `(2 - 4) mod 5` | `g[4] = 3` |
| 3 → 5 | 36 | `(3 - 2) mod 5` | `g[5] = 1` |
| 3 → 6 | 47 | `(4 - 2) mod 5` | `g[6] = 2` |

Assign 0 to the isolated vertices. The complete array is

```text
index   0  1  2  3  4  5  6  7  8  9 10
g       0  3  4  2  3  1  2  0  0  0  0
```

**3. Verify the function**

| Key `k` | Calculation | `F(k)` |
| ---: | --- | ---: |
| 12 | `(3 + 2) mod 5` | 0 |
| 13 | `(4 + 2) mod 5` | 1 |
| 24 | `(4 + 3) mod 5` | 2 |
| 36 | `(2 + 1) mod 5` | 3 |
| 47 | `(2 + 2) mod 5` | 4 |

The outputs are distinct, fill exactly the range 0–4, and increase with the keys. The two input hash functions use modulus 11 to address the label array, while the final sum uses modulus 5 to produce a rank. The rank guarantee applies to keys in `S`.


</details>

 

### Spectral Bloom Filter


Start with an array `C` of **11 counters**, indexed from 0 to 10 and initialized to zero. 
Use the same hash functions as in the preceding exercises:

```text
h1(k) = k mod 11
h2(k) = ((k // 11) + 2) mod 11
```

Use the **Minimum Selection** rule. For each occurrence of a key `k`, increment both counters at its hash positions. Estimate its frequency as `min(C[h1(k)], C[h2(k)])`. All keys used in this exercise hash to two distinct positions.

Insert the keys in the order shown, with the indicated multiplicities.

| Key | Number of occurrences |
| ---: | ---: |
| 12 | 2 |
| 13 | 3 |
| 24 | 4 |
| 36 | 1 |
| 47 | 2 |

1. Compute the two hash positions of each inserted key. Show the counter array after each group of insertions.
2. Estimate the frequencies of all five inserted keys and of the absent keys **0** and **25**. Which estimates are exact? Explain each error.
3. Suppose we need to report all keys with estimated frequency **at least 4**. Among the seven queried keys, which ones are reported? Which ones actually meet the threshold?


<details>
    <summary>Solution</summary>

**1. Fill the counter array**

Each occurrence adds 1 to both of its counters, so inserting `m` copies adds `m` to each of the two positions.

| Key | `h1(k)` | `h2(k)` | Amount added at each position |
| ---: | ---: | ---: | ---: |
| 12 | 1 | 3 | 2 |
| 13 | 2 | 3 | 3 |
| 24 | 2 | 4 | 4 |
| 36 | 3 | 5 | 1 |
| 47 | 3 | 6 | 2 |

| After inserting | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2 copies of 12 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 copies of 13 | 0 | 2 | 3 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 copies of 24 | 0 | 2 | 7 | 5 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 copy of 36 | 0 | 2 | 7 | 6 | 4 | 1 | 0 | 0 | 0 | 0 | 0 |
| 2 copies of 47 | 0 | 2 | 7 | 8 | 4 | 1 | 2 | 0 | 0 | 0 | 0 |

**2. Estimate the frequencies**

| Key | Hash positions | Counter values | Estimated frequency | True frequency |
| ---: | --- | --- | ---: | ---: |
| 12 | 1, 3 | 2, 8 | 2 | 2 |
| 13 | 2, 3 | 7, 8 | **7** | 3 |
| 24 | 2, 4 | 7, 4 | 4 | 4 |
| 36 | 3, 5 | 8, 1 | 1 | 1 |
| 47 | 3, 6 | 8, 2 | 2 | 2 |
| 0 | 0, 2 | 0, 7 | 0 | 0 |
| 25 | 3, 4 | 8, 4 | **4** | 0 |

- **Exact estimates.** Each of 12, 24, 36, and 47 has one counter that receives increments only from that key. Key 0 hashes to an untouched counter, so its estimate is also exact.
- **Overestimate for 13.** Counter 2 also receives four increments from 24. Counter 3 receives five additional increments from 12, 36, and 47. Even the smaller of the two counters exceeds 13's true frequency.
- **False positive for 25.** Key 25 was never inserted, but its two counters are already positive. Counter 3 was incremented by several keys, and counter 4 was incremented by 24.

With insertions only and counters large enough to hold their values, each occurrence of a key contributes to both of its counters. Each counter therefore holds at least the key's true frequency, so their minimum can only equal or overestimate it.

**3. Query with threshold**

The filter reports **13, 24, and 25**, whose estimated frequencies are 7, 4, and 4. Only **24** truly occurs at least four times. Keys 13 and 25 are false positives for this threshold. Every key whose true frequency reaches the threshold is reported because the estimate is an upper bound.

</details>






## Succinct representation of trees and graphs


Note: in the LOUDS representation in the slides the role of 0s and 1s is reversed with respect to Sect. 15.2.2 of the textbook. 
Use the one you prefer. 



### Binary tree representation 

Consider the following binary tree (some nodes have been labeled for convenience)


[[images/binaryTree.png|width=350px|alt=A binary tree with 12 nodes|align=center]]


Describe: 1) the binary tree representation, 2) the LOUDS representation, 3) the balanced parenthesis representation
(Note: the binary tree representation was in the 2025 program)

<details> 
<summary>Solution 1</summary>


```
a bc  de    f
1 11 1111 00101101 01000000 00
```

</details>
<details>


<summary>Solution 2</summary>


```
    a   b   c   d   e     f 
1 110 110 110 010 110 10 10 0000
```


</details>
<details>

<summary>Solution 3</summary>

```
ab  df    Bce    E    CA
((()((())))((()())(())))
```

</details>


Consider the binary tree representation and describe the sequence of rank/select operations required to move from node `a` to node `f`.
Recall that each node is identified by its position in the level order traversal, so a=1, b=2, c=3, d=5, e=6, f=8.


<details>

<summary>Solution</summary>


Starting with position pa=1 (id of `a`) we have:

* pb = leftChild(pa) = rank1(2*1) = 2
* pd = rightChild(pb) = rank1(2*2+1) = 5
* pf = leftChild(pd) = rank1(2*5) = 8



</details>


In the LOUDS representation describe the sequence of rank/select operations require to move from node `e` to the root of teh tree. Recall that each node is identified by its position in the level order traversal, so a=1, b=2, c=3, d=5, e=6, f=8


<details>

<summary>Solution</summary>

Starting with position pe=6 (id of `e`) we have:

* pc = parent(pe) = 1 + rank0(select1(6))  = 1 + 2 = 3
* pa = parent(pc) = 1 + rank0(select1(3)) = 1  

Since pa=1 we know we have reached the root which is the first node in the level order. 


</details>



### Generic tree representation

Consider the following tree (some nodes have been labeled for convenience)


[[images/tree.png|width=300px|alt=A tree with 11 nodes|align=center]]



Describe: 1) the LOUDS representation, 2) the balanced parenthesis representation

<details> 

<summary>Solution 1</summary>


```
      a        b      c    d
1 11110 000 1110 00 110 0 10 0
```

</details>

<details> 

<summary>Solution 2</summary>

```
a      b    c  d  DCBA
(()()()(()()(()(()))))
```
</details>



### Succinct graph representation (2025)

Consider the following adjacency lists, and show ho to compress them using reference compression.
Each list must be compressed referring to the previous list which has the largest intersection with it. 


```
Id    OutDeg    Successors
1     8         10 20 30 40 50 60 70 80
2     4          9 10 40 45
3     4          8  9 10 40
4     2         40 60
5     3         40 70 81
6     5         10 40 60
```

For each node, except the first, specify Reference, Copy Lists and Extra nodes. 


### Find the matrix

Which binary matrix as the $K^2$-tree representation given by the string `(1001)`$^7$ (28 bits in total) 


<details> 

<summary>Answer</summary>

The 8x8 ide tity matrix. 

</details>



### $K^2$ representation 

Draw the $k^2$ tree encoding the following matrix:


[[images/binaryMatrix.png|width=350px|alt=A 16x16 binary matrix |align=center]]


and compute the succinct binary representation of the tree.





<details> 

<summary>Solution</summary>


Tree representation:

[[images/k2tree.png|width=400px|alt=A k^2^ tree |align=center]]


The binary representation is obtained scanning the bits in level order, ie `101111010100...`

</details>

