This is the material for the course "_Algorithms and Data structures for Data-intensive Applications_", taught in the master's program in [Informatics for Digital Health](https://didattica.di.unipi.it/en/master-programme-in-informatics-for-digital-health/), held at the Department of Computer Science of the University of Pisa.

## General Infos

**Teachers**: <a href="https://www.santannapisa.it/en/paolo-ferragina">Paolo Ferragina</a> and <a href="https://pages.di.unipi.it/manzini/">Giovanni Manzini</a>

**CFU:** 9 (first semester). 

**Course ID:** 0002A.

**Language:** English.    

**Question time:** by appointment or at the end of the lectures.

**News:** about this course will be distributed via a <a href="https://t.me/ad4da2026_27">Telegram channel</a>.

**Official lecture schedule:** The schedule and lecture content are available below and in the <a href="">official registro</a>.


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
      <td>Refreshing some basic concepts on the analysis of algorithms: RAM model, time and space complexity, asymptotic analysis, polynomial versus exponential algorithms. Key issues about I/Os and hierarchical memory in managing massive datasets. The two-level memory model and I/O-costs. An example of I/O-analysis on the simple problem of summing items stored in an array.</td>
      <td>Chap 1</td>
    </tr>
  </tbody>
</table>