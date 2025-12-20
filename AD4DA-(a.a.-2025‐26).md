This is the material for the course "_Algorithms and Data structures for Data-intensive Applications_", taught in the master's program in [Informatics for Digital Health](https://didattica.di.unipi.it/en/master-programme-in-informatics-for-digital-health/), held at the Department of Computer Science of the University of Pisa.

## General Infos

**Teachers**: <a href="https://www.santannapisa.it/en/paolo-ferragina">Paolo Ferragina</a> and <a href="https://pages.di.unipi.it/manzini/">Giovanni Manzini</a>

**CFU:** 9 (first semester). 

**Course ID:** 0002A.

**Language:** English.    

**Question time:** Paolo Ferragina: by appointment (also in video-conferencing through the <a href="https://teams.microsoft.com/l/team/19%3AW26jMp_zdCaL9PGqP-_bqMXPkzibkK10BofDMaFRMRc1%40thread.tacv2/conversations?groupId=96e635b5-26a7-421f-862f-f1d2f500b85e&tenantId=c7456b31-a220-47f5-be52-473828670aa1">virtual room</a> of the course). Giovanni Manzini: Tuesday 10:00 AM room 294, or by appointment.

**News:** about this course will be distributed via a <a href="https://t.me/+s262EhpBGlsyZDM0">Telegram channel</a>.

**Official lectures schedule:** The schedule and content of the lectures are available below and with the <a href="https://unimap.unipi.it/registri/dettregistriNEW.php?re=11081721::::&ri=9142">official registro</a>.


## Week Schedule of the Lectures (tentative)
The course consists of 2 hours of lectures in the first three days of the week, from 11 AM to 1 PM.

- Monday:  11:00 - 13:00, Room PS4 
- Tuesday: 11:00 - 13:00, Room PS4 
- Wednesday:  11:00 - 13:00, Room Fib M1 

## Exam 

The exam will consist of a written test including two parts: **exercises and "oral" questions**. The exam is passed if in both parts the student gets a sufficient score (expressed in 30), which is then averaged.

The first (exercises) and the second (theory questions) parts of the exam can be split into different exam dates, even of different exam sessions. The exam dates are indicated in the calendar on ESAMI. In the case that the second part is not passed or the student abandons the exam, (s)he can keep the rank of the first exam, but this may occur just once. The second time this happens, the rank of the first part is dropped, and the student has to do both parts again.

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

I strongly suggest refreshing your knowledge about basic Algorithms and Data Structures by looking at the well-known book <a href="https://mitpress.mit.edu/books/introduction-algorithms-third-edition">Introduction to Algorithms, Cormen-Leiserson-Rivest-Stein (third edition)</a>. Specifically, I suggest you look at the chapters 2, 3, 4, 6, 7, 8, 10, 11 (no perfect hash), 12 (no randomly built), 15 (no optimal BST), 18, 22 (no strongly connected components). Also, you could look at the <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Video Lectures, by Erik Demaine and Charles Leiserson</a>, specifically Lectures 1-7, 9-10, and 15-17.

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
      <td>Key issues about I/Os, RAM *versus* two-level memory model, (asymptotic) time and I/O-complexity, the role of the hierarchical memory in managing massive datasets, an example of I/O-analysis.</td>
      <td> Chap. 1 </td>
    </tr>
    <tr>
      <th scope="row">16/09/25</th>
      <td>Some example of I/O-analysis: binary search versus B-tree search. Sorting versus Permuting, RAM versus two-level memory model. Designing a scan_and_sort-based permuter. I/O-complexity of sorting and permuting. I/O-complexity of the binary mergesort.</td>
      <td> Sect. 5.1, 5.1.1. Read B-tree <a href="https://en.wikipedia.org/wiki/B-tree"> note 1</a> and <a href="https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/btrees.pdf">note2</a></td>
    </tr>
    <tr>
      <th scope="row">17/09/25</th>
      <td>Multi-way mergesort: I/O complexity and examples or real cases. The case of D disks, and the disk striping technique. Key-value stores: an introduction. Randomised data structure: skip list, with its time and space complexity. </td>
      <td>Sect. 5.1 (no 5.1.2), 5.1.3 and 5.4 (no GreedSort), and <a href="http://didawiki.di.unipi.it/lib/exe/fetch.php/magistraleinformaticanetworking/ae/ae2011/04_ericksonnotes-treap-sl.pdf">notes</a> on skip-list (i.e. Sect 8.5)</td>
    </tr>
    <tr>
      <th scope="row">22/09/25</th>
      <td>No lecture because rooms were not accessible. </td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">23/09/25</th>
      <td>The structure of a (Web) search engine: crawler, indexer, retriever, ranker. Inverted list: dictionary + posting lists, with examples. List intersection: merge-based approach, binary-search-based approach, mutual partitioning, and two-level intersection. </td>
      <td>Chap. 6</td>
    </tr>
    <tr>
      <th scope="row">24/09/25</th>
      <td>Uncompacted trie and compacted trie, implementation with hash tables, and analysis of time and space. How to index a dictionary of variable-length strings: (un)compacted tries, and two-level indexing with Front coding. Exercise on two-level indexing.</td>
      <td>Sect. 9.1, 9.1.1, 9.1.2, 9.4, 9.5.</td>
    </tr>
    <tr>
      <th scope="row">29/09/25</th>
      <td>Patricia Trie and its use in the two-level indexing scheme. Textual ranking: TF-IDF, the vector space model, the case of sparse vectors, cosine similarity and its computation via Inverted Lists.</td>
      <td>Sect. 9.5. <a href="https://www.dropbox.com/scl/fi/hcdmyhgbkl0g4c7kxmgog/TF-IDF.ppt?rlkey=2kpvc7jn3h1nvsguuxcy3gdck&dl=0">Slides</a></td>
    </tr>
    <tr>
      <th scope="row">30/09/25</th>
      <td>Some approaches to speed up the computation of the "best" documents for a query: using IDF, using the term weights, or via clustering. Auto-completion search in a dictionary of strings. Exercises on two-level indexing (with Patricia Trie and Front coding), and on TF-IDF.</td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">01/10/25</th>
      <td>The problem of searching strings with e-errors in a dictionary. The case of (weighted) edit distance and the use of Dynamic Programming, with its time and space complexity. On the overlap distance and k-grams, and how to use them to approximate the edit distance. An example of overlap distance calculation on a dictionary of strings. </td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">06/10/25</th>
      <td>An example of a hybrid search engine and retrieval augmented generation, via Weaviate. On creating a text-based search engine using the well-known vector database Weaviate. Specifically, we focused on indexing and querying a textual collection and performing pure textual queries with bm25, vectorized queries with text-embedding models, and hybrid queries. A sketch of a RAG via Weaviate.</td>
      <td><a href="https://github.com/LorenzoBellomo/InformationRetrieval/blob/main/notebooks/4_SearchEngineWeaviate.ipynb">Notebook</a> and talk by Lorenzo Bellomo</td>
    </tr>
    <tr>
      <th scope="row">07/10/25</th>
      <td>Sorting atomic items. Lower bound for the comparison model. Quicksort: strategies for pivot selection, binary and ternary partition.</td>
      <td>Sects. 5.2, 5.3</td>
    </tr>
    <tr>
      <th scope="row">08/10/25</th>
      <td>Analysis of Quicksort with random pivot selection. Bounding the stack space usage. 
          Sorting strings: definition of the problem and lower bounds. </td>
      <td>Sect. 5.3, Chap. 7</td>
    </tr>
    <tr>
      <th scope="row">13/10/25</th>
      <td>Sorting strings: LSD and MSD radix sort. Multi-key Quicksort and ternary search trees. Proof of correctness. Analysis and comparison of their time complexities.</td>
      <td>Chap. 7</td>
    </tr>
    <tr>
      <th scope="row">14/10/25</th>
      <td>Locality sensitive hashing, off-line and on-line over hamming distance, the case of Cosine-based similarity, with their probabilistic analysis. An exercise.</td>
      <td><a href="https://www.dropbox.com/scl/fi/ebhfx4wnzo0drhd9fk4qw/Lect-04-LSH-technique-and-dedup.pptx?rlkey=jjzi6r5dgfq3012jg3dtxn4q1&e=1&dl=0">Slides</a></td>
    </tr>
    <tr>
      <th scope="row">15/10/25</th>
      <td>Exact and near duplicate matches in documents. Locality sensitive hashing: the case of documents; shingling, Jaccard similarity and its sketches, with their probabilistic analysis. </td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">20/10/25</th>
      <td>The Dictionary problem: Direct-Address Tables, Hash tables with chaining, results for simple uniform hashing. 
          Universal Hashing (1).</td>
      <td>Sects 8.1, 8.2, 8.3</td>
    </tr>
    <tr>
      <th scope="row">21/10/25</th>
      <td>Universal Hashing (2). Universal hash functions. Power of 2 choices. Cuckoo Hashing (1).</td>
      <td>Sects 8.3 (no proof of Theorem 8.3), 8.5</td>
    </tr>
    <tr>
      <th scope="row">22/10/25</th>
      <td>Cuckoo Hashing (2), Order Preserving Minimal Perfect Hashing (1)</td>
      <td>Sects 8.5, 8.6</td>
    </tr>
    <tr>
      <th scope="row">27/10/25</th>
      <td>Order Preserving Minimal Perfect Hashing (2), Bloom filters (1).</td>
      <td>Sects 8.6, 8.7</td>
    </tr>
    <tr>
      <th scope="row">28/10/25</th>
      <td>Bloom filters: Analysis, lower bound, and variants.</td>
      <td>Sect 8.7</td>
    </tr>
    <tr>
      <th scope="row">29/10/25</th>
      <td>Exercises for the midterm exam</td>
      <td><a href="https://www.dropbox.com/scl/fi/2fqi5mo73q9jlgr5nx556/ADDA_251104.pdf?rlkey=bg4fdi3slodpfegzdflterexa&dl=0">Text</a> and <a href="https://www.dropbox.com/scl/fi/13ub5vz642lmqiufnq6u9/ADDA_251104-soluzione.pdf?rlkey=s95fztgbr3jc352hssdlawchd&dl=0">solution</a></td>
    </tr>
    <tr>
      <th scope="row">3/11/25</th>
      <td>Set intersection using Bloom filters. Exercises on hash tables and Bloom filters.</td>
      <td>Sect 8.7.2</td>
    </tr>
    <tr>
      <th scope="row">4/11/25</th>
      <td>Midterm Exam</td>
      <td></td>
    </tr>
    <tr>
      <th scope="row">5/11/25</th>
      <td>Integer coding. Prefix free codes: Unary, Elias Gamma and Elias Delta</td>
      <td>Sects 11, 11.1</td>
    </tr>
    <tr>
      <th scope="row">10/11/25</th>
      <td>Kraft inequality and the optimal length of an instantaneous code. Variable-byte code (1).
      <td>Sect 11.4.  <a href="slides/kraft.pdf">Slides</a></td>
    </tr>
    <tr>
      <th scope="row">11/11/25</th>
      <td>Variable-byte code (2). (s,c) dense codes. Elias-Fano code: description and space bound. 
      <td>Sects 11.4, 11.6.  <a href="slides/VBcodes.pdf">Slides</a> <a href="code/VBcodes.ipynb">Python notebook</a> </td>
    </tr>
        <tr>
      <th scope="row">12/11/25</th>
      <td>Elias-Fano code: Access and NextGEQ operations. Rank/Select operations on binary strings. 
          Wavelet trees and rank/select operations on arbitrary strings. 
      <td>Sects 11.6, 15.1  <a href="slides/eliasFano.pdf">Slides Elias Fano</a>, 
                            <a href="slides/introRankSelect.pdf">Slides rank/select</a>, 
                            <a href="code/EliasFano.ipynb">Python notebook</a> </td>
    </tr>
    <tr> <th scope="row">17/11/25</th>
      <td>Substring search: suffix tries and suffix trees.</td>
      <td> Sect. 10.1, 10.2, 10.3. 
            Slides: <a href="slides/07_tries_and_suffix_tries_v2_edited.pdf">suffix tries</a>,
      <a href="slides/08_suffix_trees_v2_edited.pdf">suffix trees</a> </td>
    </tr>
    <tr> <th scope="row">18/11/25</th>
      <td>Exercise: finding repetitions on suffix trees. Suffix arrays and LCP arrays.</td>
      <td> Sect. 10.1, 10.2, 10.3. 
           Slides: <a href="slides/09_suffix_arrays_v2_edited.pdf">suffix arrays</a> </td>
    </tr>
    <tr> <th scope="row">24/11/25</th>
      <td>Suffix Array construction in linear time using the Skew (DC3) algorithm.
          Building the suffix tree from the suffix/LCP arrays. 
          Python code for suffix tree construction and search. 
          Exercise: finding repetitions using suffix arrays and LCP arrays.</td>
      <td> Sect. 10.2, 10.3. 
           Slides: <a href="slides/DC3_edited.pdf">suffix array construction</a> 
           Code:  <a href="code/SuffixTree.ipynb">Suffix Tree class in Python</a></td>
    </tr>
    <tr> <th scope="row">25/11/25</th>
      <td>The Burrows-Wheeler transform. Computation from the SA and inversion</td>
      <td>Sect. 14.1. Slides: <a href="slides/BWTcompression.pdf">bwt properties</a>,
            Code:  <a href="code/bwt.ipynb">bwt computation and inversion</a></td>
    </tr>
    <tr> <th scope="row">26/11/25</th>
      <td>Example of BWT inversion.  The BWT as a compressed SA: the FM-index.</td>
      <td>Sect. 14.5. Slides: <a href="slides/10_bwt_and_fm_index_v2_edited.pdf">/FM-indices</a></td>
    </tr>
    <tr> <th scope="row">1/12/25</th>
      <td>Comparison of different FM-index implementations (Wavelet Tree vs checkpoints).
          Exercise on counting the occurrences using a BWT. Compression of integer arrays</td>
      <td>Slides: <a href="slides/10_bwt_and_fm_index_v2_edited.pdf">FM-index</a> Sect. 15.1</td>
    </tr>
    <tr> <th scope="row">2/12/25</th>
      <td>Succinct representations of trees</td>
      <td>Sect. 15.2. Slides: <a href="slides/succinctTrees.pdf">succinct trees</a> </td>
    </tr>
    <tr> <th scope="row">3/12/25</th>
      <td>Succinct representations of graphs</td>
      <td>Sect. 15.3</td>
    </tr>
    <tr> <th scope="row">10/12/25</th>
      <td>Exercises for the final exam</td>
      <td></td>
    </tr>
    <tr> <th scope="row">17/12/25</th>
      <td>Final exam, room M1, 11:00 AM</td>
      <td><a href="exams/251217.pdf">text</a>, <a href="exams/251217solution.pdf">solution</a>.</td>
    </tr>
</table>