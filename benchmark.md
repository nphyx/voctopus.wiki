
Benchmarks
==========
This page includes some benchmarks run against the current version of Voctopus.
They're useful for comparing the performance and memory use characteristics of
different schemas, and as a way to measure the impact of code changes. A brief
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



SCHEMA RGBM
===========

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.001s|  0.000s|  0.000s|  0.000s|  0.001s|
|  Expand|  0.001s|  0.007s|  0.038s|  0.304s|  2.487s|
|    Init|  0.002s|  0.015s|  0.041s|  0.318s|  2.653s|
|    Walk|  0.001s|  0.003s|  0.018s|  0.143s|  1.146s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.002s|  0.002s|     512|      74| 0.063MB|
|       5|  0.008s|  0.011s|    4096|     586| 0.500MB|
|       6|  0.068s|  0.077s|   32768|    4682| 4.000MB|
|       7|  0.530s|  0.608s|  262144|   37450|32.000MB|
|       8|  4.342s|  4.937s| 2097152|  299594|56.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      74| 0.063MB|
|       5|  0.008s|  0.008s|    4096|     586| 0.500MB|
|       6|  0.063s|  0.067s|   32768|    4682| 4.000MB|
|       7|  0.531s|  0.556s|  262144|   37450|32.000MB|
|       8|  3.919s|  4.066s| 2097152|  299594|56.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      74| 0.063MB|
|       5|  0.004s|  0.008s|    4096|     586| 0.500MB|
|       6|  0.033s|  0.048s|   32768|    4682| 4.000MB|
|       7|  0.263s|  0.367s|  262144|   37450|32.000MB|
|       8|  2.425s|  2.998s| 2097152|  299594|56.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.001s|     512|      74| 0.008MB|
|       5|  0.008s|  0.009s|    4096|     586| 0.063MB|
|       6|  0.071s|  0.073s|   32768|    4682| 0.500MB|
|       7|  0.588s|  0.603s|  262144|   37450| 4.000MB|
|       8|  4.902s|  5.081s| 2097152|  299594|32.000MB|

SCHEMA I8M24P
=============

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.003s|  0.019s|  0.152s|  1.225s|
|    Init|  0.002s|  0.007s|  0.066s|  0.543s|  4.693s|
|    Walk|  0.001s|  0.003s|  0.023s|  0.188s|  1.470s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      74| 0.031MB|
|       5|  0.009s|  0.011s|    4096|     586| 0.250MB|
|       6|  0.082s|  0.093s|   32768|    4682| 2.000MB|
|       7|  0.703s|  0.788s|  262144|   37450|16.000MB|
|       8|  5.998s|  6.672s| 2097152|  299594|28.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.001s|     512|      74| 0.031MB|
|       5|  0.008s|  0.010s|    4096|     586| 0.250MB|
|       6|  0.073s|  0.083s|   32768|    4682| 2.000MB|
|       7|  0.653s|  0.723s|  262144|   37450|16.000MB|
|       8|  5.418s|  6.024s| 2097152|  299594|28.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.000s|  0.001s|     512|      74| 0.031MB|
|       5|  0.003s|  0.005s|    4096|     586| 0.250MB|
|       6|  0.022s|  0.042s|   32768|    4682| 2.000MB|
|       7|  0.163s|  0.330s|  262144|   37450|16.000MB|
|       8|  1.318s|  2.646s| 2097152|  299594|28.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.001s|     512|      74| 0.004MB|
|       5|  0.008s|  0.010s|    4096|     586| 0.031MB|
|       6|  0.076s|  0.091s|   32768|    4682| 0.250MB|
|       7|  0.629s|  0.712s|  262144|   37450| 2.000MB|
|       8|  5.373s|  6.075s| 2097152|  299594|16.000MB|

SCHEMA I8M16P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|
|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.001s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.000s|  0.000s|  0.001s|  0.010s|
|    Init|  0.001s|  0.000s|  0.005s|  0.051s|
|    Walk|  0.000s|  0.001s|  0.002s|  0.021s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       3|  0.000s|  0.001s|      64|      10| 0.002MB|
|       4|  0.001s|  0.001s|     512|      74| 0.016MB|
|       5|  0.008s|  0.009s|    4096|     586| 0.125MB|
|       6|  0.061s|  0.076s|   32768|    3362| 1.000MB|
|*direct*|        |        |        |        |        |
|       3|  0.000s|  0.001s|      64|      10| 0.002MB|
|       4|  0.001s|  0.001s|     512|      74| 0.016MB|
|       5|  0.008s|  0.008s|    4096|     586| 0.125MB|
|       6|  0.061s|  0.065s|   32768|    3622| 1.000MB|
| *octet*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      10| 0.002MB|
|       4|  0.000s|  0.001s|     512|      74| 0.016MB|
|       5|  0.002s|  0.005s|    4096|     586| 0.125MB|
|       6|  0.021s|  0.037s|   32768|    3376| 1.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       3|  0.000s|  0.000s|      64|      10| 0.000MB|
|       4|  0.001s|  0.001s|     512|      74| 0.002MB|
|       5|  0.008s|  0.008s|    4096|     586| 0.016MB|
|       6|  0.062s|  0.066s|   32768|    3622| 0.125MB|
