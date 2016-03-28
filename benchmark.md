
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
|  Create|  0.002s|  0.000s|  0.000s|  0.000s|  0.001s|
|  Expand|  0.002s|  0.006s|  0.041s|  0.316s|  2.572s|
|    Init|  0.002s|  0.008s|  0.039s|  0.297s|  2.490s|
|    Walk|  0.001s|  0.003s|  0.016s|  0.133s|  1.043s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.002s|  0.002s|     512|      74| 0.063MB|
|       5|  0.009s|  0.009s|    4096|     586| 0.500MB|
|       6|  0.063s|  0.067s|   32768|    4682| 4.000MB|
|       7|  0.527s|  0.527s|  262144|   37450|32.000MB|
|       8|  4.242s|  4.405s| 2097152|  299594|56.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.001s|     512|      74| 0.063MB|
|       5|  0.006s|  0.007s|    4096|     586| 0.500MB|
|       6|  0.048s|  0.057s|   32768|    4682| 4.000MB|
|       7|  0.401s|  0.470s|  262144|   37450|32.000MB|
|       8|  3.317s|  3.879s| 2097152|  299594|56.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.005s|  0.002s|     512|      74| 0.063MB|
|       5|  0.039s|  0.007s|    4096|     586| 0.500MB|
|       6|  0.306s|  0.045s|   32768|    4682| 4.000MB|
|       7|  2.440s|  0.322s|  262144|   37450|32.000MB|
|       8| 21.227s|  2.604s| 2097152|  299594|56.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.001s|     512|      74| 0.008MB|
|       5|  0.007s|  0.008s|    4096|     586| 0.063MB|
|       6|  0.054s|  0.065s|   32768|    4682| 0.500MB|
|       7|  0.452s|  0.540s|  262144|   37450| 4.000MB|
|       8|  3.840s|  4.426s| 2097152|  299594|32.000MB|

SCHEMA I8M24P
=============

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.001s|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.002s|  0.020s|  0.160s|  1.286s|
|    Init|  0.001s|  0.006s|  0.050s|  0.443s|  3.828s|
|    Walk|  0.000s|  0.003s|  0.031s|  0.206s|  1.561s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.001s|  0.001s|     512|      74| 0.031MB|
|       5|  0.010s|  0.009s|    4096|     586| 0.250MB|
|       6|  0.091s|  0.070s|   32768|    4682| 2.000MB|
|       7|  0.794s|  0.600s|  262144|   37450|16.000MB|
|       8|  5.179s|  5.021s| 2097152|  299594|28.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.000s|  0.002s|     512|      74| 0.031MB|
|       5|  0.007s|  0.008s|    4096|     586| 0.250MB|
|       6|  0.056s|  0.071s|   32768|    4682| 2.000MB|
|       7|  0.481s|  0.585s|  262144|   37450|16.000MB|
|       8|  4.091s|  4.923s| 2097152|  299594|28.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.004s|  0.001s|     512|      74| 0.031MB|
|       5|  0.025s|  0.006s|    4096|     586| 0.250MB|
|       6|  0.210s|  0.034s|   32768|    4682| 2.000MB|
|       7|  1.726s|  0.291s|  262144|   37450|16.000MB|
|       8| 14.053s|  2.257s| 2097152|  299594|28.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.001s|     512|      74| 0.004MB|
|       5|  0.007s|  0.008s|    4096|     586| 0.031MB|
|       6|  0.056s|  0.069s|   32768|    4682| 0.250MB|
|       7|  0.481s|  0.584s|  262144|   37450| 2.000MB|
|       8|  4.164s|  4.935s| 2097152|  299594|16.000MB|

SCHEMA I8M16P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|
|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.000s|  0.000s|  0.002s|  0.010s|
|    Init|  0.000s|  0.001s|  0.005s|  0.045s|
|    Walk|  0.000s|  0.000s|  0.004s|  0.028s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      10| 0.002MB|
|       4|  0.001s|  0.001s|     512|      74| 0.016MB|
|       5|  0.010s|  0.007s|    4096|     586| 0.125MB|
|       6|  0.076s|  0.061s|   32768|    3362| 1.000MB|
|*direct*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      10| 0.002MB|
|       4|  0.001s|  0.001s|     512|      74| 0.016MB|
|       5|  0.007s|  0.008s|    4096|     586| 0.125MB|
|       6|  0.055s|  0.066s|   32768|    3622| 1.000MB|
| *octet*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      10| 0.002MB|
|       4|  0.003s|  0.000s|     512|      74| 0.016MB|
|       5|  0.027s|  0.004s|    4096|     586| 0.125MB|
|       6|  0.218s|  0.032s|   32768|    3318| 1.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       3|  0.000s|  0.000s|      64|      10| 0.000MB|
|       4|  0.001s|  0.001s|     512|      74| 0.002MB|
|       5|  0.006s|  0.008s|    4096|     586| 0.016MB|
|       6|  0.055s|  0.064s|   32768|    3622| 0.125MB|
