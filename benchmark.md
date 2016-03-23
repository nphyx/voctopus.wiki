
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
by Voctopus' on-demand expansion. The object (getVoxel, setVoxel) interfaces are
used.




SCHEMA RGBM
===========

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|
|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.001s|  0.001s|  0.000s|  0.000s|
|  Expand|  0.002s|  0.006s|  0.039s|  0.310s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.003s|  0.004s|     512|      74| 0.063MB|
|       5|  0.011s|  0.014s|    4096|     586| 0.500MB|
|       6|  0.086s|  0.099s|   32768|    4682| 4.000MB|
|       7|  0.560s|  0.565s|  262144|   37450|32.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.002s|  0.002s|     512|      74| 0.063MB|
|       5|  0.009s|  0.011s|    4096|     586| 0.500MB|
|       6|  0.077s|  0.084s|   32768|    4682| 4.000MB|
|       7|  0.639s|  0.687s|  262144|   37450|32.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.002s|  0.002s|     512|      74| 0.008MB|
|       5|  0.009s|  0.011s|    4096|     586| 0.063MB|
|       6|  0.077s|  0.084s|   32768|    4682| 0.500MB|
|       7|  0.630s|  0.687s|  262144|   37450| 4.000MB|

SCHEMA I8M24P
=============

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|
|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.000s|  0.001s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.002s|  0.020s|  0.157s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.001s|  0.003s|     512|      74| 0.031MB|
|       5|  0.010s|  0.015s|    4096|     586| 0.250MB|
|       6|  0.089s|  0.097s|   32768|    4682| 2.000MB|
|       7|  0.749s|  0.802s|  262144|   37450|16.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      74| 0.031MB|
|       5|  0.009s|  0.011s|    4096|     586| 0.250MB|
|       6|  0.082s|  0.095s|   32768|    4682| 2.000MB|
|       7|  0.777s|  0.771s|  262144|   37450|16.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.002s|  0.002s|     512|      74| 0.004MB|
|       5|  0.009s|  0.011s|    4096|     586| 0.031MB|
|       6|  0.085s|  0.090s|   32768|    4682| 0.250MB|
|       7|  0.713s|  0.762s|  262144|   37450| 2.000MB|

SCHEMA I8M16P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|
|-------:|-------:|-------:|-------:|
|    Init|  0.000s|  0.000s|  0.001s|
|  Expand|  0.000s|  0.000s|  0.003s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       3|  0.000s|  0.001s|      64|      10| 0.002MB|
|       4|  0.003s|  0.002s|     512|      74| 0.016MB|
|       5|  0.019s|  0.021s|    4096|     586| 0.125MB|
|*direct*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|      10| 0.002MB|
|       4|  0.003s|  0.002s|     512|      74| 0.016MB|
|       5|  0.009s|  0.012s|    4096|     586| 0.125MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       3|  0.000s|  0.001s|      64|      10| 0.000MB|
|       4|  0.001s|  0.001s|     512|      74| 0.002MB|
|       5|  0.010s|  0.010s|    4096|     586| 0.016MB|
