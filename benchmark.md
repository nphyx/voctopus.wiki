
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
|  Create|  0.001s|  0.001s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.007s|  0.040s|  0.349s|  2.758s|
|    Init|  0.005s|  0.027s|  0.050s|  0.342s|  2.987s|
|    Walk|  0.000s|  0.003s|  0.018s|  0.147s|  1.340s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.002s|  0.002s|     512|      75| 0.063MB|
|       5|  0.008s|  0.011s|    4096|     587| 0.500MB|
|       6|  0.066s|  0.080s|   32768|    4683| 4.000MB|
|       7|  0.624s|  0.741s|  262144|   37451|32.000MB|
|       8|  4.448s|  4.981s| 2097152|  299595|56.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      75| 0.063MB|
|       5|  0.008s|  0.008s|    4096|     587| 0.500MB|
|       6|  0.061s|  0.067s|   32768|    4683| 4.000MB|
|       7|  0.520s|  0.556s|  262144|   37451|32.000MB|
|       8|  3.837s|  4.097s| 2097152|  299595|56.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.000s|  0.003s|     512|       2| 0.063MB|
|       5|  0.004s|  0.006s|    4096|       2| 0.500MB|
|       6|  0.035s|  0.042s|   32768|       2| 4.000MB|
|       7|  0.268s|  0.325s|  262144|       2|32.000MB|
|       8|  2.341s|  2.575s| 2097152|       2|56.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.002s|  0.002s|     512|      75| 0.008MB|
|       5|  0.008s|  0.009s|    4096|     587| 0.063MB|
|       6|  0.069s|  0.076s|   32768|    4683| 0.500MB|
|       7|  0.581s|  0.634s|  262144|   37451| 4.000MB|
|       8|  4.804s|  5.273s| 2097152|  299595|32.000MB|

SCHEMA I8M24P
=============

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.001s|  0.000s|  0.000s|
|  Expand|  0.000s|  0.003s|  0.020s|  0.161s|  1.308s|
|    Init|  0.002s|  0.007s|  0.071s|  0.549s|  4.809s|
|    Walk|  0.001s|  0.002s|  0.023s|  0.186s|  1.492s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.002s|  0.001s|     512|      75| 0.031MB|
|       5|  0.010s|  0.011s|    4096|     587| 0.250MB|
|       6|  0.084s|  0.094s|   32768|    4683| 2.000MB|
|       7|  0.723s|  0.804s|  262144|   37451|16.000MB|
|       8|  6.058s|  6.684s| 2097152|  299595|28.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      75| 0.031MB|
|       5|  0.009s|  0.010s|    4096|     587| 0.250MB|
|       6|  0.072s|  0.084s|   32768|    4683| 2.000MB|
|       7|  0.618s|  0.724s|  262144|   37451|16.000MB|
|       8|  5.288s|  6.327s| 2097152|  299595|28.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.001s|  0.000s|     512|       2| 0.031MB|
|       5|  0.003s|  0.004s|    4096|       2| 0.250MB|
|       6|  0.022s|  0.030s|   32768|       2| 2.000MB|
|       7|  0.178s|  0.245s|  262144|       2|16.000MB|
|       8|  1.588s|  2.131s| 2097152|       2|28.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.002s|     512|      75| 0.004MB|
|       5|  0.010s|  0.011s|    4096|     587| 0.031MB|
|       6|  0.083s|  0.094s|   32768|    4683| 0.250MB|
|       7|  0.622s|  0.736s|  262144|   37451| 2.000MB|
|       8|  5.459s|  6.290s| 2097152|  299595|16.000MB|

SCHEMA I8M16P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|
|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.001s|  0.000s|
|  Expand|  0.000s|  0.000s|  0.001s|  0.010s|
|    Init|  0.000s|  0.000s|  0.006s|  0.049s|
|    Walk|  0.000s|  0.000s|  0.003s|  0.021s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      11| 0.002MB|
|       4|  0.001s|  0.002s|     512|      75| 0.016MB|
|       5|  0.008s|  0.010s|    4096|     587| 0.125MB|
|       6|  0.063s|  0.077s|   32768|    3363| 1.000MB|
|*direct*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      11| 0.002MB|
|       4|  0.001s|  0.001s|     512|      75| 0.016MB|
|       5|  0.007s|  0.009s|    4096|     587| 0.125MB|
|       6|  0.060s|  0.067s|   32768|    3623| 1.000MB|
| *octet*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|       2| 0.002MB|
|       4|  0.000s|  0.001s|     512|       2| 0.016MB|
|       5|  0.003s|  0.003s|    4096|       2| 0.125MB|
|       6|  0.023s|  0.030s|   32768|       2| 1.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       3|  0.000s|  0.001s|      64|      11| 0.000MB|
|       4|  0.001s|  0.001s|     512|      75| 0.002MB|
|       5|  0.007s|  0.008s|    4096|     587| 0.016MB|
|       6|  0.059s|  0.067s|   32768|    3623| 0.125MB|
