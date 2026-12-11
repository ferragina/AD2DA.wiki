This is the material for the course "_Algorithms and Data structures for Data-intensive Applications_", taught in the master's program in [Informatics for Digital Health](https://didattica.di.unipi.it/en/master-programme-in-informatics-for-digital-health/), held at the Department of Computer Science of the University of Pisa.

## General Infos

**Teachers**: <a href="https://www.santannapisa.it/en/paolo-ferragina">Paolo Ferragina</a> and <a href="https://pages.di.unipi.it/manzini/">Giovanni Manzini</a>

**CFU:** 9 (first semester). 

**Course ID:** 0002A.

**Language:** English.    

**Question time:** by appointment on <a href="https://teams.microsoft.com/l/team/19%3ABkVmTjmvQEFJzFDmguw9hFuGT2EGTPR9OkDJckdtfYM1%40thread.tacv2/conversations?groupId=33bcc8a5-0dd3-418e-97d0-360a35f533a2&tenantId=c7456b31-a220-47f5-be52-473828670aa1">Teams' channel</a>, or at the end of the lectures.

**News:** about this course will be distributed via a <a href="https://t.me/ad4da2026_27">Telegram channel</a>.

**Official lecture schedule:** The schedule and lecture content are available below and in the <a href="https://unimap.unipi.it/registri/dettregistriNEW.php?re=11129909::::&ri=9142">official registro</a>.


## Week Schedule of the Lectures (tentative)
The course consists of 2 hours of lectures on the first three days of the week, from 11 AM to 1 PM.

- Monday:  11:00 - 13:00, Room PS4 
- Tuesday: 11:00 - 13:00, Room Fib I-lab
- Wednesday:  11:00 - 13:00, Room Fib I-lab

## Exam 

The exam will consist of a written test including two parts: **exercises** and **"theory" questions**. The exam is passed if in both parts the student gets a sufficient score (out of 30), which is then averaged.

The first (exercises) and the second (theory questions) parts of the exam can be split into different exam dates. The exam dates are indicated in the calendar on ESAMI. If a student decides to repeat an exam's part to improve it, as soon as (s)he participates in the exam (s)he loses the previous grade.


## Goals 

The goal of this course is to enrich and strengthen the knowledge about basic algorithms and data structures, learned in undergraduate courses, with further models, methodologies, tools, and techniques to design, analyze, experiment, and improve solutions for managing massive datasets of multimodal types: integer, string, vector, text, time series, and (labeled) graph.

This knowledge and skills constitute the building blocks upon which Big Data platforms and applications are built (e.g., key-value stores, graph DBs, vector DBs, Transformers, …), so this theoretical part will provide students with the “methodological toolbox” for designing and evaluating their big data solutions, and for choosing the right library to adopt for their implementation.

The theoretical lectures will be complemented by some hands-on experience in coding with relevant programming libraries that offer the above-mentioned building blocks. The course provides most of the algorithmic prerequisites for the other courses of this master’s degree. 


## Syllabus 
  * Key issues about I/Os, streaming, and hierarchical memory in managing massive datasets.
  * Algorithmic and data structure issues concerning atomic versus variable-length items.
  * Three fundamental tools: sorting, permuting, and sampling.
  * Key-value stores: From basic to advanced hash tables and tries. 
  * Textual search engines: compressing and accessing posting lists (integer sequences) and text collections. Deduplicating similar/equal texts, clustering text collections.
  * Bio-Informatics engines: compressing and indexing arbitrary text for exact substring search.
  * Vector DBs: nearest neighbor search, hamming, or Euclidean distance. 
  * Advanced storage: Streaming and random access to compressed raw files, time series, and (labeled) graphs.


Lectures will include in-depth discussions on the practical efficiency of the proposed algorithms and data structures, plus hands-on experience with coding solutions for some topics.


## Background and Notes of the Course

I strongly suggest refreshing your knowledge about basic Algorithms and Data Structures by looking at the well-known book <a href="https://mitpress.mit.edu/books/introduction-algorithms-third-edition">Introduction to Algorithms, Cormen-Leiserson-Rivest-Stein (third edition)</a>. Specifically, I suggest you look at chapters 2, 3, 4, 6, 7, 8, 10, 11 (no perfect hash), 12 (no randomly built), 15 (no optimal BST), 18, 22 (no strongly connected components). Also, you could look at the <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Video Lectures, by Erik Demaine and Charles Leiserson</a>, specifically Lectures 1-7, 9-10, and 15-17.

The content of the course will be covered mostly by the book published by *Cambridge University Press* as <a href="https://www.cambridge.org/core/books/pearls-of-algorithm-engineering/95061352D7263CCCBD4F243018236EB2">Pearls of Algorithm Engineering</a> (with its [Errata Corrige](https://docs.google.com/document/d/1FhZ6HbhOxulCDzuAaGdUN8zEkTQbeCO3jJlOFklB6gM)), and in some small parts by notes and GitHub refs that will provide the materials of hands-on sessions.

If students wish to train themselves on the topics of this course, they can select some useful exercises from the following [superset](https://www.dropbox.com/s/qgb1im1o37lsgp0/Exercises%20for%20AD2DA.zip?dl=0).


## Lectures 

<table class="table">
  <thead>
    <tr>
      <th scope="col">Date</th>
      <th scope="col">Topic</th>
      <th scope="col">Notes and Refs</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">15/09/25</th>
      <td> Refreshed some basic concepts in algorithm analysis: the RAM model, time and space complexity, asymptotic analysis, and polynomial versus exponential algorithms. Key issues about I/Os and hierarchical memory in managing massive datasets. The two-level memory model and I/O-costs. An example of I/O-analysis on the simple problem of summing items stored in an array.</td>
      <td>Chap 1</td>
    </tr>
    <tr>
<th scope="row">16/09/26</th>
      <td>Some example of I/O-analysis: binary search versus B-tree search. Sorting versus Permuting, RAM versus two-level memory model. Designing a scan_and_sort-based permuter. I/O-complexity of sorting and permuting. I/O-complexity of the binary mergesort.</td>
      <td> Sect. 5.1, 5.1.1. Read B-tree <a href="https://en.wikipedia.org/wiki/B-tree"> note 1</a> and <a href="https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/btrees.pdf">note2</a></td>
    </tr>
<tr>
      <th scope="row"></th>
      <td><i>Students are warmly invited to refresh their know-how about the divide-and-conquer technique for algorithm design and Master Theorem for solving recurrence relations; and Binary Search Trees.</i> </td>
      <td>Lectures of <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Demaine's course</a></td>
</tr>
    <tr>
      <th scope="row">21/09/26</th>
      <td>Multi-way mergesort: I/O complexity and examples or real cases. The case of D disks, and the disk striping technique. The Snow Plow technique, with examples. </td>
      <td>Sect. 5.1, 5.1.2, 5.1.3 and 5.4 (no GreedSort)</td>
    </tr>
    <tr>
    <tr>
      <th scope="row">22/09/26</th>
      <td>NO LECTURE </td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">23/09/26</th>
      <td>Random sampling: definition, Reservoir sampling algorithm. Key-value stores: an introduction. Randomised data structure: skip list, with its time and space complexity. </td>
      <td> sect. 3.3 and <a href="http://didawiki.di.unipi.it/lib/exe/fetch.php/magistraleinformaticanetworking/ae/ae2011/04_ericksonnotes-treap-sl.pdf">notes</a> on skip-list (i.e. Sect 8.5)</td>
    </tr>
    <tr>
      <th scope="row">28/09/26</th>
      <td>Sorting strings: Multi-key Quicksort. Proof of correctness and time complexity. Lower bound on sorting strings. Ternary search trees: definition, construction, search by exact match, prefix, lexicographic, and range. Exercises. </td>
      <td>Sect. 7.1 and 7.3.</td>
    </tr>    
    <tr>
      <th scope="row">29/09/26</th>
      <td>Uncompacted trie and compacted trie, implementation with triples for edge labels, and analysis of time and space. How to index a dictionary of variable-length strings: (un)compacted tries, and two-level indexing with Front coding. How to implement search by exact match, prefix, lexicographic, and range. Auto-completion search: definition and implementation via tries. Exercises.</td>
      <td>Sect. 9.1, 9.1.1, 9.1.2, 9.4, 9.5.</td>
    </tr>
    <tr>
      <th scope="row">30/09/26</th>
      <td>Patricia Trie and its use in the two-level indexing scheme. Exercise. </td>
      <td>Sect. 9.5.</td>
    </tr>
    <tr>
      <th scope="row">5/10/26</th>
      <td>Codes: nonsingular, uniquely decodable and prefix free (istantaneous). Kraft inequality.
          Integer coding. Prefix free integer codes: Unary and Elias Gamma.
          Optimal length of an instantaneous code.</td>
      <td>Sects. 11, 11.1. <a href="slides/kraft.pdf">Slides</a></td>
    </tr>
    <tr>
      <th scope="row">6/10/26</th>
      <td>Entropy and its relationship with Huffman codes. Elias delta code. Variable-byte codes.
      <td>Sects. 12.1, 11.1, 11.4  
          <a href="slides/VBcodes.pdf">Slides</a> <a href="code/VBcodes.ipynb">Python notebook</a></td>
    </tr>
    <tr>
      <th scope="row">7/10/26</th>
      <td>Elias-Fano code: description, space bound and access operation. Exercises on the different integer coding schemes. 
      <td>Sect. 11.6, <a href="slides/eliasFano.pdf">Slides Elias Fano</a> </td>
    </tr>
    <tr>
      <th scope="row">12/10/26</th>
      <td>Rank/Select operations on binary strings. Elias-Fano code: nextGEQ operation. Exercises on Elias-Fano coding. 
      <td>Sects. 11.6, 15.1.1   <a href="slides/introRankSelect.pdf">Slides rank/select</a> (up to page 6).</td>
    </tr>
    <tr>
      <th scope="row">13/10/26 (morning)</th>
      <td>The structure of a (Web) search engine: crawler, indexer, retriever, ranker. Inverted list: dictionary + posting lists, with examples. List intersection: merge-based approach, binary-search-based approach, mutual partitioning, and two-level intersection. </td>
      <td>Chap. 6</td>
    </tr>
    <tr>
      <th scope="row">13/10/26 (afternoon)</th>
      <td>Intersection by multiple terms. Textual ranking: TF-IDF, the vector space model, the case of sparse vectors, document similarity based on cosine or Euclidean distance or scalar product. Some approaches to speed up the computation of the "best" documents for a query: using the top-k best TF-IDF of a term, or via clustering.</td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">14/10/26</th>
      <td>The problem of searching strings with e-errors in a dictionary. The case of (weighted) edit distance and the use of Dynamic Programming, with its time and space complexity. On the overlap distance and k-grams, and how to use them to approximate the edit distance. An example of overlap distance calculation on a dictionary of strings. </td>
      <td><a href="https://www.dropbox.com/scl/fi/i30k41dtjqv6t6amgjr07/Edit-distance.pptx?rlkey=y0ob6l4x54wgwtks112rfuaek&dl=0">Slides</a></td>
    </tr>
    <tr>
      <th scope="row">19/10/26</th>
      <td> Locality-sensitive hashing, off-line and on-line over Hamming distance, and probabilistic analysis.</td>
      <td><a href="https://www.dropbox.com/scl/fi/ebhfx4wnzo0drhd9fk4qw/Lect-04-LSH-technique-and-dedup.pptx?rlkey=jjzi6r5dgfq3012jg3dtxn4q1&e=1&dl=0">Slides</a></td>
    </tr>
    <tr>
      <th scope="row">20/10/26</th>
      <td>Exact and near-duplicate matches in documents. Locality-sensitive hashing for documents: shingling, Jaccard similarity and its sketches, with their probabilistic analysis. </td>
      <td></td>
    <tr>
      <th scope="row">21/10/26</th>
      <td>Exercises for the Midterm exam. </td>
      <td></td>
    </tr>
    <tr> <th scope="row">26/10/26</th>
      <td>Substring search: suffix tries and suffix trees.</td>
      <td> Sects. 10.1, 10.2, 10.3. 
            Slides: <a href="slides/07_tries_and_suffix_tries_v2_edited.pdf">suffix tries</a>,
      <a href="slides/08_suffix_trees_v3.pdf">suffix trees</a> </td>
    </tr>
    <tr> <th scope="row">27/10/26</th>
      <td>Exercise: finding repetitions on suffix trees. Suffix arrays and LCP arrays.</td>
      <td> Sects. 10.1, 10.2, 10.3. 
           Slides: <a href="slides/09_suffix_arrays_v3.pdf">suffix arrays</a> </td>
    </tr>
    <tr> <th scope="row">28/10/26</th>
      <td>Skew algorithm for suffix array construction. 
          From the suffix tree to SA/LCP array and viceversa.</td>
      <td> Sects. 10.2, 10.3. 
           Slides: <a href="slides/skew.pdf">suffix arrays</a> </td>
    </tr>
    <tr> <th scope="row">2/11/26</th>
      <td>Linear time computation of the LCP array. 
          Exercise: finding repetitions using suffix arrays and LCP arrays.
          Introduction to the Burrows-Wheeler Transform</td>
      <td>Sect. 10.2.2. Slides: <a href="slides/kasai_lcp.pdf">suffix arrays</a></td>
    </tr>
    <tr> <th scope="row">3/11/26</th>
      <td>The Burrows-Wheeler transform. Computation from the SA and inversion</td>
      <td>Sect. 14.1. Slides: <a href="slides/BWTcompression.pdf">BWT properties</a>,
            Code:  <a href="code/bwt.ipynb">BWT computation and inversion</a></td>
    </tr>
    <tr> <th scope="row">4/11/26</th>
      <td>The BWT as a compressed Suffix Array. The Wavelet tree data structure.</td>
      <td>Sect. 14.5. Slides: <a href="slides/BWTindexing.pdf">BWT as a compressed index</a>, 
          <a href="slides/introRankSelect.pdf">Wavelet trees</a>.</td>
    </tr>
    <tr> <th scope="row">9/11/26</th>
      <td>No classes for the general student assembly</td>
      <td></td>
    </tr>
    <tr> <th scope="row">10/11/26</th>
      <td>Wavelet trees for range quantile queries. Exercises on WT. BWT+WT = compressed Suffix Array. 
          Finding the positions of the occurrences.</td>
      <td>Sect. 14.5. Slides: <a href="slides/introRankSelect.pdf">Wavelet trees</a> and <a href="slides/BWTindexing.pdf">BWT as a compressed index</a>.  <a href=https://www.sciencedirect.com/science/article/pii/S1570866713000610>Review paper on Wavelet trees</a> </td>
    </tr>
   <tr> <th scope="row">11/11/26</th>
      <td>Compressed indices: final remarks and exercises.</td>
      <td>See final slides of BWTindexing.pdf</td>
    </tr>
    <tr> <th scope="row">16/11/26</th>
      <td>The Dictionary problem: Direct-Address Tables, Hash tables with chaining, results for simple uniform hashing. 
          Results for universal hashing: average length of the longest lists using 1 or 2 hash functions. </td>
      <td>Sects. 8.1, 8.2, 8.3 (no proof of Theorem 8.3)</td>
    </tr>
    <tr>
      <th scope="row">17/11/26</th>
      <td>Midterm exam. Room L1</td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">18/11/26</th>
      <td>Construction and properties of universal hash functions</td>
      <td>Sect. 8.3</td>
    </tr>
    <tr>
      <th scope="row">23/11/26</th>
      <td>Power of two choices. Cuckoo Hashing (1)</td>
      <td>Sects. 8.3, 8.6</td>
    </tr>
    <tr>
      <th scope="row">24/11/26</th>
      <td>Cuckoo Hashing (2)</td>
      <td>Sect. 8.6</td>
    </tr>
    <tr>
      <th scope="row">25/11/26</th>
      <td>Order Preserving Minimal Perfect Hashing. Bloom filters (1)</td>
      <td>Sects. 8.4 8.7</td>
    </tr>
    <tr>
      <th scope="row">30/11/26</th>
      <td>Bloom filters (2). Succinct representation of trees: LOUDS</td>
      <td>Sect. 8.7 (8.7.2 excluded). Slides: <a href="slides/suc_trees.pdf">Succinct trees</a></td>
    </tr>    
    <tr>
      <th scope="row">1/12/26</th>
      <td>Succinct representation of trees: Balanced Parentheses</td>
      <td>Slides: <a href="slides/suc_trees.pdf">Succinct trees</a> and 
                 <a href="slides/rangemM_trees.pdf">Range min-max trees</a>. 
                 Chapter 7 of <a href="https://users.dcc.uchile.cl/~gnavarro/CDSbook/">Compact Data Structures</a></td>
    </tr>
    <tr>
      <th scope="row">2/12/26</th>
      <td>Succinct representation of trees: DFUDS. XBWT for labeled trees</td>
      <td>Slides: <a href="slides/suc_trees.pdf">Succinct trees</a> and 
                 <a href="slides/xbwt3.pdf">XBWT</a>. 
                 Original <a href="https://dl.acm.org/doi/abs/10.1145/1613676.1613680">paper on the XBWT</a></td>
    </tr>    
    <tr>
      <th scope="row">9/12/26</th>
      <td>$k^2$ trees. Exercises for the Final exam</td>
      <td>Sect. 15.3.2 <a href="slides/k2_tree.pdf">Slides</a> </td>
    </tr>    
    <tr>
      <th scope="row">15/12/26</th>
      <td>Final exam: room C1 11:00 AM (only for students who passed the midterm)</td>
      <td> </td>
    </tr>    
  </tbody>
</table>