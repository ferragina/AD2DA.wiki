This is the material for the course "_Algorithms and Data structures for Data-intensive Applications_", taught in the master program in [Informatics for Digital Health](https://didattica.di.unipi.it/en/master-programme-in-informatics-for-digital-health/), held at the Department of Computer Science of the University of Pisa.

## General Infos

**Teachers**: <a href="https://www.santannapisa.it/en/paolo-ferragina">Paolo Ferragina</a> and <a href="https://pages.di.unipi.it/manzini/">Giovanni Manzini</a>

**CFU:** 9 (first semester). 

**Course ID:** 0002A.

**Language:** English.    

**Question time:** Paolo Ferragina: Monday: 15-17, or by appointment (also in video-conferencing through the <a href="https://teams.microsoft.com/l/channel/19%3AO9q8qIxe1smcUr3YbVZI9kI3unDQJ7qv4nOkoymbcy41%40thread.tacv2/General?groupId=65581510-815c-49a3-8c9f-ab8ebf19087d">virtual room</a> of the course. Giovanni Manzini: Tuesday: 15-17, or by appointment.

**News:** about this course will be distributed via a <a href="https://t.me/+pS8ExdytXdMwOGI0">Telegram channel</a>.

**Official lectures schedule:** The schedule and content of the lectures are available below and with the <a href="https://unimap.unipi.it/registri/dettregistriNEW.php?re=11065492::::&ri=9142">official registro</a>.


## Week Schedule of the Lectures
The course consists of 2 hours of lectures in the first three days of the week, from 11 AM to 1 PM.

- Monday:  11:00 - 13:00, Room PS4 
- Tuesday: 11:00 - 13:00, Room PS4 
- Wednesday:  11:00 - 13:00, Room Fib L1 

## Exam 

The exam will consist of a written test including two parts: **exercises and "oral" questions**. The exam is passed if in both parts the student gets a sufficient score (expressed in 30), which is then averaged.

The first (exercises) and the second (theory questions) parts of the exam can be split into different exam dates, even of different exam sessions. The exam dates are indicated in the calendar on ESAMI. In the case that the second part is not passed or the student abandons the exam, (s)he can keep the rank of the first exam, but this may occur just once. The second time this happens, the rank of the first part is dropped, and the student has to do both parts again.

The schedule of the next exams follows, but the official dates/hours of the exams are in the <a href="https://esami.unipi.it/calendario.php"> website </a> of the University of Pisa, where you have to register to participate in the exam.

- 11/11/2024, start at 11:00, room PS4 - Midterm Exam: text, results.



## Goals 

The goal of this course is to enrich and strengthen the knowledge about basic algorithms and data structures, learned in undergraduate courses, with further models, methodologies, tools, and techniques to design, analyze, experiment, and improve solutions for managing massive datasets of multimodal types: integer, string, vector, text, time series, and (labeled) graph.

These knowledge and skills constitute the building blocks upon which Big Data platforms and applications are built (e.g., key-value stores, graph DBs, vector DBs, Transformers, …), so this theoretical part will provide students with the “methodological toolbox” for designing and evaluating their big data solutions, and for choosing the right library to adopt for their implementation.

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
      <th scope="row">16/09/24</th>
      <td>Key issues about I/Os, RAM *versus* two-level memory model, (asymptotic) time and I/O-complexity, the role of the hierarchical memory in managing massive datasets, an example of I/O-analysis.</td>
      <td> Chap. 1 </td>
    </tr>
<tr> <th scope="row">17/09/24</th>
      <td> Some example of I/O-analysis: binary search versus B-tree search. Sorting versus Permuting, RAM versus two-level memory model. Designing a scan_and_sort-based permuter. I/O-complexity of sorting and permuting. I/O-complexity of the binary mergesort. </td>
      <td> Sect. 5.1, 5.1.1. Read B-tree <a href="https://en.wikipedia.org/wiki/B-tree"> note1 </a> and <a href="https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/btrees.pdf">note2</a></td>
</tr>
<tr>
      <th scope="row"> </th>
      <td><i>Students are warmly invited to refresh their know-how about the divide-and-conquer technique for algorithm design and Master Theorem for solving recurrent relations; and Binary Search Trees.</i> </td>
      <td>Lectures 2, 9, and 10 of <a href="http://videolectures.net/mit6046jf05_introduction_algorithms/">Demaine's course</a></td>
</tr>

<tr> <th scope="row">18/09/24</th>
      <td>Multi-way mergesort: I/O complexity and examples or real cases. The case of D disks, and the disk striping technique. Sampling m items out of n: the case of n known. </td>
      <td>Sect. 5.1.3 and 5.4 (no Greed Sort), 3.1 and 3.2. </td>
</tr>
<tr> <th scope="row">23/09/24</th>
      <td>Sampling m items from a stream of unknown length n: by a heap or by a reservoir, with their probabilistic analysis. Randomised data structure: skip list, with its time and space complexity.  </td>
      <td>Sect. 3.3, and <a href="http://didawiki.di.unipi.it/lib/exe/fetch.php/magistraleinformaticanetworking/ae/ae2011/04_ericksonnotes-treap-sl.pdf">notes on skip list</a></td>
</tr>
<tr> <th scope="row">25/09/24</th>
      <td>Sorting strings: the case of qsort with time/space analysis; the lower bound in the comparison model. LSD Radix sort with time/space complexity analysis. MSD Radix sort with time/space complexity analysis. The Trie data structure, building and searching a pattern, with the analysis of time/space complexity. </td>
      <td>Sect. 7.1 and 7.2.</td>
</tr>
<tr> <th scope="row">30/09/24 (part 1)</th>
      <td>Uncompacted trie and compacted trie, implementation with hash tables, and analysis of time and space. Ternary search tree, with time analysis. </td>
      <td>Sect. 7.3</td>
</tr>
<tr> <th scope="row">30/09/24 (part 2)</th>
      <td>Exercises on tries and ternary search trees. Multi-key quicksort with time/space analysis and its optimality. </td>
      <td>Sect. 7.3</td>
</tr>
<tr> <th scope="row">01/10/24</th>
      <td>Dedup of equal objects (files, strings, etc.) via sorting, hash tables in memory, and hash-based sorting (with its probabilistic analysis). Dedup of similar objects: Locality-sensitive hashing, the case of Hamming distance, with probabilistic analysis. </td>
      <td><a href="https://www.dropbox.com/scl/fi/ebhfx4wnzo0drhd9fk4qw/Lect-04-LSH-technique-and-dedup.pptx?rlkey=jjzi6r5dgfq3012jg3dtxn4q1&dl=0">Notes</a></td>
</tr>
<tr> <th scope="row">02/10/24</th>
      <td>Locality sensitive hashing, off-line and on-line over hamming distance, the case of Cosine-based similarity, and the case of file similarity (aka edit distance), with their probabilistic analysis. </td>
      <td>Same notes as previous lecture.</td>
</tr>
<tr> <th scope="row">07/10/24</th>
      <td>Locality sensitive hashing: the case of documents; singling, Jaccard similarity and its sketches, with their probabilistic analysis. </td>
      <td>Same notes as previous lecture.</td>
</tr>
<tr> <th scope="row">08/10/24</th>
      <td>The structure of a (Web) search engine: crawler, indexer, retriever, ranker. Inverted list: dictionary + posting lists, with examples. How to index a dictionary of variable length strings: (compacted) tries, Patricia trie, and two-level indexing with Front coding.</td>
      <td>Sect. 9.1, 9.1.1, 9.1.2, 9.4, 9.5.</td>
</tr>
<tr> <th scope="row">09/10/24</th>
      <td>Examples of two-level indexing for exact search and prefix search. Auto-completion search. List intersection: merge-based approach, binary-search-based approach, mutual partitioning, and two-level intersection. </td>
      <td>Chap. 6 (no 6.3).</td>
</tr>
<tr> <th scope="row">14/10/24 (part 1)</th>
      <td>Hash tables and the dictionary problem. Universal hashing: definition, properties, use in hashing with chaining. One example with proof, one example without proof. </td>
      <td>Chap 8, sect. 8.1, 8.2, 8.3 (theorem 8.3 no).</td>
</tr>
<tr> <th scope="row">14/10/24 (part 2)</th>
      <td>Cuckoo hashing: definition, properties, time and space complexity of the various operations (with proof). Minimal ordered perfect hashing: definition, properties, and implementation. Examples of Cuckoo and MOPH. </td>
      <td>Sect 8.5 and 8.6.</td>
</tr>
<tr> <th scope="row">16/10/24</th>
      <td>Exercises. </td>
      <td></td>
</tr>
<tr> <th scope="row">21/10/24</th>
      <td>Bloom Filter: properties, operations (interest and search), time and space cost, with proofs. Exercises. </td>
      <td></td>
</tr>
<tr> <th scope="row">22/10/24</th>
      <td>Textual ranking: TF-IDF, the vector space model, the case of sparse vectors, cosine similarity and its computation via Inverted Lists. Some approaches to speed up the computation of the "best" documents for a query. Exercises. </td>
      <td><a href="https://www.dropbox.com/scl/fi/hcdmyhgbkl0g4c7kxmgog/TF-IDF.ppt?rlkey=2kpvc7jn3h1nvsguuxcy3gdck&dl=0">Slides</a></td>
</tr>
<tr> <th scope="row">23/10/24</th>
      <td>Elastic search: an hands-on experience</td>
      <td><a href="https://www.dropbox.com/scl/fi/fi58ga63pnljdl0moxbts/Elastic_code_and_data.zip?rlkey=cbx2o392qfb4hup2fmixq0jo0&dl=0">Code</a> and <a href="https://www.dropbox.com/scl/fi/3we4plk5ya2tci2znz0qz/ElasticSearch2024.pptx?rlkey=mbni23gdtlk80z3agow36qa33&dl=0">slides</a></td>
</tr>
<tr> <th scope="row">28/10/24</th>
      <td>Document similarity search by clustering. How to implement e-errors search via overlap distance and k-grams. Prefix/suffix search via the Permuterm index.</td>
      <td>slides of previous lecture</td>
</tr>
<tr> <th scope="row">29/10/24</th>
      <td>Exercises</td>
      <td></td>
</tr>
<tr> <th scope="row">30/10/24</th>
      <td>Dynamic Programming: fibonacci, edit distance, weighted edit distance, dynamic time warping. And exercises. </td>
      <td></td>
</tr>
<tr> <th scope="row">04/11/24</th>
      <td>Exercises</td>
      <td></td>
</tr>
<tr> <th scope="row">05/11/24</th>
      <td>Exercises and hands-on on the <a href="https://www.pinecone.io/learn/series/faiss/faiss-tutorial/">library FAISS</a></td>
      <td></td>
</tr>
<tr> <th scope="row">06/11/24</th>
      <td>Exercises on the topics of the midterm exam</td>
      <td></td>
</tr>
<tr> <th scope="row">11/11/24</th>
      <td>MIDTERM EXAM in Sala Seminari EST </td>
      <td></td>
</tr>
<tr> <th scope="row">12/11/24</th>
      <td>Integer compression: Variable Byte and Gamma Code for posting list compression.
          Kraft inequality and the optimal length of an istantaneous code.</td>
      <td>Slides: <a href="slides/ic1a.pdf">part 1</a>, <a href="slides/ic1b.pdf">part 2</a></td>
</tr>
<tr> <th scope="row">13/11/24</th>
      <td>Integer compression: Elias gamma and delta codes; description, analysis, coding and decoding examples.</td>
      <td>Sect. 11.1</td>
</tr>

<tr> <th scope="row">18/11/24</th>
      <td>Elias-Fano integer representation. Description, space usage analysis, operations Access and NextGEQ</td>
      <td>Sects. 11.6 and 15.1.2. Slides: <a href="slides/eliasFano.pdf">Elias-Fano code</a> </td>
</tr>

<tr> <th scope="row">19/11/24</th>
      <td>Elias-Fano integer representation:  Python implementation.</td>
      <td>Code: <a href="code/eliasFano.py">Elias-Fano code</a> </td>
</tr>

<tr> <th scope="row">20/11/24</th>
      <td>Substring search: suffix tries, suffix trees, suffix arrays.</td>
      <td> Sect. 10.1, 10.2, 10.3. 
            Slides: <a href="slides/07_tries_and_suffix_tries_v2_edited.pdf">suffix tries</a>,
      <a href="slides/08_suffix_trees_v2_edited.pdf">suffix trees</a>,
      <a href="slides/09_suffix_arrays_v2_edited.pdf">suffix arrays</a>  </td>
</tr>

<tr> <th scope="row">25/11/24</th>
      <td>Python code for suffix tree construction and search. 
          Exercise: finding repetitions on suffix trees</td>
      <td>Code:  <a href="code/suffixTree.py">Suffix Tree class in Python</a></td>
</tr>

<tr> <th scope="row">26/11/24</th>
      <td>SA and LCP array construction from the suffix tree. 
          Exercise: longest common substring using suffix tree or SA/LCP array</td>
      <td>Code:  <a href="code/suffixTree.py">Suffix Tree class in Python (method `saLcp`)</a></td>
</tr>

<tr> <th scope="row">27/11/24</th>
      <td>The Burrows-Wheeler transform. Computation from the SA and inversion</td>
      <td>Sect. 14.1. Slides: <a href="slides/BWTindex4.pdf">bwt properties</a>,
            Code:  <a href="code/bwt.py">bwt computation and inversion</a></td>
</tr>

<tr> <th scope="row">3/12/24</th>
      <td>FM-index</td>
      <td>Sect. 14.5. Slides: <a href="slides/10_bwt_and_fm_index_v2_edited.pdf">BWT and FM-index</a>
            </td>
</tr>

<tr> <th scope="row">4/12/24</th>
      <td>Wavelet Trees</td>
      <td>Sect. 14.5. Slides: <a href="slides/WaveletIntro.pdf">Introduction to Wavelet Trees</a>,
            <a href="slides/WT_rangeq.pdf">Wavelet Trees for integer sequences</a>
      </td>
</tr>

<tr> <th scope="row">6/12/24</th>
      <td>Exercises on FM-indices and Wavelet Trees</td>
      <td> </td>
</tr>

<tr> <th scope="row">9/12/24</th>
      <td>Exercises on the topics of the second part of the course</td>
      <td> </td>
</tr>

<tr> <th scope="row">10/12/24</th>
      <td>Exercises on the topics of the second part of the course</td>
      <td> </td>
</tr>

<tr> <th scope="row">13/12/24</th>
      <td>Final exam at 11 AM in <b>room L1</b></td>
      <td> </td>
</tr>

</tbody>
</table>
