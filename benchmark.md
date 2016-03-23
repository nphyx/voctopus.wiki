
Benchmarks
==========
This page includes some benchmarks run against the current version of Voctopus.
They're useful for comparing the performance and memory use characteristics of
different schemas, and as a way to measure the impact of code changes. A brief
description of each test suite follows.

Init Tests
----------
These tests cover the time it takes to initialize a new Voctopus, and how long
it takes to expand it to full size.

R/W Tests
---------
These tests measure how long reads and writes take using different interfaces. The
octree is expanded to full size so that expansions won't interrupt r/w.

* *Object*: how long it takes to read/write using the getVoxel and setVoxel methods
* *Direct*: time to write using the direct getter/setter methods (Voc.set[field])

Memory Tests
------------
These tests measure r/w speeds without expansion, and how much memory is consumed
by Voctopus' on-demand expansion. The direct-write interfaces are used here.



SCHEMA RGBM
===========

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.002s|  0.000s|  0.000s|  0.000s|  0.001s|
|  Expand|  0.002s|  0.006s|  0.041s|  0.317s|  2.525s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.003s|  0.008s|     512|      74| 0.063MB|
|       5|  0.014s|  0.017s|    4096|     586| 0.500MB|
|       6|  0.088s|  0.101s|   32768|    4682| 4.000MB|
|       7|  0.713s|  0.777s|  262144|   37450|32.000MB|
|       8|  5.956s|  6.224s| 2097152|  299594|56.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.002s|  0.002s|     512|      74| 0.063MB|
|       5|  0.010s|  0.010s|    4096|     586| 0.500MB|
|       6|  0.078s|  0.085s|   32768|    4682| 4.000MB|
|       7|  0.630s|  0.699s|  262144|   37450|32.000MB|
|       8|  5.218s|  5.655s| 2097152|  299594|56.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.002s|  0.002s|     512|      74| 0.008MB|
|       5|  0.009s|  0.011s|    4096|     586| 0.063MB|
|       6|  0.077s|  0.084s|   32768|    4682| 0.500MB|
|       7|  0.635s|  0.686s|  262144|   37450| 4.000MB|
|       8|  5.264s|  5.674s| 2097152|  299594|32.000MB|

SCHEMA I8M24P
=============

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.000s|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.002s|  0.021s|  0.157s|  1.257s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.001s|  0.003s|     512|      74| 0.031MB|
|       5|  0.010s|  0.014s|    4096|     586| 0.250MB|
|       6|  0.083s|  0.091s|   32768|    4682| 2.000MB|
|       7|  0.701s|  0.751s|  262144|   37450|16.000MB|
|       8|  5.810s|  6.169s| 2097152|  299594|28.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      74| 0.031MB|
|       5|  0.010s|  0.011s|    4096|     586| 0.250MB|
|       6|  0.080s|  0.087s|   32768|    4682| 2.000MB|
|       7|  0.659s|  0.726s|  262144|   37450|16.000MB|
|       8|  5.505s|  5.959s| 2097152|  299594|28.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.002s|     512|      74| 0.004MB|
|       5|  0.010s|  0.011s|    4096|     586| 0.031MB|
|       6|  0.083s|  0.094s|   32768|    4682| 0.250MB|
|       7|  0.697s|  0.785s|  262144|   37450| 2.000MB|
|       8|  5.830s|  6.296s| 2097152|  299594|16.000MB|

SCHEMA I8M16P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|
|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.000s|  0.002s|  0.010s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      10| 0.002MB|
|       4|  0.001s|  0.002s|     512|      74| 0.016MB|
|       5|  0.011s|  0.010s|    4096|     586| 0.125MB|
|       6|  0.091s|  0.087s|   32768|    3612| 1.000MB|
|*direct*|        |        |        |        |        |
|       3|  0.000s|  0.001s|      64|      10| 0.002MB|
|       4|  0.002s|  0.001s|     512|      74| 0.016MB|
|       5|  0.009s|  0.011s|    4096|     586| 0.125MB|
|       6|  0.078s|  0.083s|   32768|    3907| 1.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       3|  0.000s|  0.000s|      64|      10| 0.000MB|
|       4|  0.002s|  0.001s|     512|      74| 0.002MB|
|       5|  0.009s|  0.010s|    4096|     586| 0.016MB|
|       6|  0.076s|  0.083s|   32768|    3907| 0.125MB|
