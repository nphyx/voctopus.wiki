
Benchmarks
==========
This page includes some benchmarks run against the current version of Voctopus.
They're useful for comparing the performance and memory use characteristics of
different schemas, and as a way to measure the impact of code changes. A brief
description of each test suite follows.

Init Tests
----------
These tests cover the time it takes to instantiate a new Voctopus, how long
it takes to expand it to full size, the time to initialize each voxel in the tree,
and the time to walk to each voxel in the tree.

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
by Voctopus' on-demand expansion. The direct-write interfaces are used here.



SCHEMA RGBM
===========

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|
|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.001s|  0.001s|  0.000s|  0.000s|
|  Expand|  0.002s|  0.007s|  0.039s|  0.306s|
|    Init|  0.004s|  0.010s|  0.073s|  0.602s|
|    Walk|  0.001s|  0.006s|  0.038s|  0.255s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.002s|  0.003s|     512|      73| 0.063MB|
|       5|  0.010s|  0.015s|    4096|     585| 0.500MB|
|       6|  0.074s|  0.111s|   32768|    4681| 4.000MB|
|       7|  0.622s|  0.905s|  262144|   37449|32.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      73| 0.063MB|
|       5|  0.009s|  0.012s|    4096|     585| 0.500MB|
|       6|  0.068s|  0.095s|   32768|    4681| 4.000MB|
|       7|  0.566s|  0.785s|  262144|   37449|32.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      -1| 0.063MB|
|       5|  0.003s|  0.007s|    4096|      -1| 0.500MB|
|       6|  0.025s|  0.040s|   32768|      -1| 4.000MB|
|       7|  0.199s|  0.333s|  262144|      -1|32.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.002s|     512|      73| 0.008MB|
|       5|  0.009s|  0.013s|    4096|     585| 0.063MB|
|       6|  0.078s|  0.107s|   32768|    4681| 0.500MB|
|       7|  0.651s|  0.892s|  262144|   37449| 4.000MB|
