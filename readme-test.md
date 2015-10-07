# Smith-Waterman Algorithm for Spark  
**Insight Data Engineering, NYC, September - October 2015**  
Elizabeth Fong  

[Link to Demo](http://www.slideshare.net/ElizabethWaiMingFong/week-4-53376723)  

## Contents  
* [Background](http://github.com/elizabethfong/SparkSmithWaterman#background)  
* [Development Tools](http://github.com/elizabethfong/SparkSmithWaterman#development-tools) 
* [Data Source](http://github.com/elizabethfong/SparkSmithWaterman#data-source)  
* [Algorithm Pseudocode](http://github.com/elizabethfong/SparkSmithWaterman#algorithm-pseudocode)  
* [Parallelization](http://github.com/elizabethfong/SparkSmithWaterman#parallelization)

## Background

## Development Tools  
* Hadoop 2.7.1
* Apache Spark 1.4.1
* Java 8  
* Maven (for dependencies)

## Data Source
[National Center for Biotechnology Information](ftp://ftp.ncbi.nlm.nih.gov/refseq/release)
* total number of files = **518**
* total number of sequences = **12,321,160**
* total number of base pairs = **26,623,169,330**
* mean (average) number of base pairs per sequence = **2,160**
* median number of base pairs per sequence = **1,609**

## Algorithm Pseudocode
   // Pseudocode for matrix generation and filling   
   // Pseudocode for using Stack to extract sequence  

## Parallelization  
**Parallelize Reference Set**  
  
**Parallelize Algorithm**  