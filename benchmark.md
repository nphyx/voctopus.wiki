
Benchmarks
==========
This page includes some benchmarks run against the current version of Voctopus.
They're useful as a way to measure the impact of code changes. A brief
description of each test suite follows.

Init Tests
----------
These benchmarks cover certain maintenance operations:
* Create: the time it takes to instantiate a new Voctopus
* Expand: how long it takes to expand a buffer to maximum size 
* Init: the total time to initialize every voxel in the octree to full depth
* Walk: the total time to walk to each voxel in the tree

R/W Tests
---------
These tests measure how long reads and writes take using different interfaces. The
octree is expanded to full size so that expansions won't interrupt r/w.

* *Object*: how long it takes to read/write using the getVoxel and setVoxel methods
* *Direct*: time to read/write using the direct getter/setter methods (Voc.set[field])
* *Octet*: time to read/write using the octet batch write (Voc.set[field])

Memory Tests
------------
These tests measure r/w speeds without expansion, and how much memory is consumed
by Voctopus' on-demand buffer expansion. The direct-write interfaces are used here.


BEGIN BENCHMARK
===============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.002s|  0.000s|  0.001s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.000s|  0.000s|  0.000s|  0.008s|  0.042s|  0.330s|
|    Init|  0.002s|  0.004s|  0.006s|  0.020s|  0.130s|  1.170s|
|    Walk|  0.001s|  0.003s|  0.007s|  0.027s|  0.183s|  1.436s|

R/W Tests Depth 8
-----------------

|    Type|    Read|   Write|     R/s|     W/s|    Dims|  Voxels|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|   voxel|  6.804s|  4.652s| 2465787| 3606452|   256^3|16777216|
|  direct|  3.978s|  1.992s| 4217500| 8422297|   256^3|16777216|
|   octet| 14.556s|  2.121s| 1152598| 7910050|   256^3|16777216|

Memory Tests
------------

|   Depth|    Dims|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|-------:|
|       5|    32^3|  0.030s|  0.009s|   32768|     137| 0.063MB|
|       6|    64^3|  0.247s|  0.091s|  262144|   11611| 0.063MB|
|       7|   128^3|  1.948s|  0.821s| 2097152|  117403| 0.500MB|
|       8|   256^3| 15.712s|  9.731s|16777216| 1136611| 4.000MB|
