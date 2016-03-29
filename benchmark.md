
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

|   Depth|       3|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.001s|  0.000s|  0.000s|  0.001s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.001s|  0.006s|  0.038s|  0.303s|  2.519s|
|    Init|  0.001s|  0.001s|  0.008s|  0.039s|  0.297s|  2.491s|
|    Walk|  0.001s|  0.000s|  0.004s|  0.015s|  0.125s|  1.012s|

R/W Tests
---------

|    Type|    Read|   Write|     R/s|     W/s|  Voxels|  Octets|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  object|  4.342s|  4.291s|  482992|  488733| 2097152|  299594|
|  direct|  3.191s|  3.852s|  657208|  544432| 2097152|  299594|
|   octet|  6.681s|  1.443s|  313898| 1453328| 2097152|  299594|

Memory Tests
------------

|   Depth|    Dims|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|-------:|
|       5|      32|  0.013s|  0.004s|    4096|     586| 0.063MB|
|       6|      64|  0.101s|  0.022s|   32768|    4682| 0.500MB|
|       7|     128|  0.858s|  0.282s|  262144|   37450| 4.000MB|
|       8|     256|  7.050s|  1.458s| 2097152|  299594|32.000MB|

SCHEMA I32M32P
==============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.000s|  0.000s|  0.001s|  0.000s|
|  Expand|  0.001s|  0.000s|  0.005s|  0.039s|  0.346s|  2.595s|
|    Init|  0.000s|  0.000s|  0.004s|  0.036s|  0.305s|  2.618s|
|    Walk|  0.000s|  0.001s|  0.004s|  0.030s|  0.179s|  1.548s|

R/W Tests
---------

|    Type|    Read|   Write|     R/s|     W/s|  Voxels|  Octets|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  object|  4.871s|  4.241s|  430538|  494495| 2097152|  299594|
|  direct|  3.361s|  3.944s|  623967|  531732| 2097152|  299594|
|   octet|  4.369s|  1.150s|  480007| 1823610| 2097152|  299594|

Memory Tests
------------

|   Depth|    Dims|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|-------:|
|       5|      32|  0.008s|  0.003s|    4096|     586| 0.063MB|
|       6|      64|  0.064s|  0.017s|   32768|    4682| 0.500MB|
|       7|     128|  0.535s|  0.142s|  262144|   37450| 4.000MB|
|       8|     256|  4.425s|  1.175s| 2097152|  299594|32.000MB|

SCHEMA I8M24P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.000s|  0.000s|  0.001s|  0.000s|
|  Expand|  0.001s|  0.000s|  0.003s|  0.019s|  0.155s|  1.225s|
|    Init|  0.001s|  0.001s|  0.006s|  0.048s|  0.422s|  3.618s|
|    Walk|  0.000s|  0.000s|  0.004s|  0.018s|  0.147s|  1.181s|

R/W Tests
---------

|    Type|    Read|   Write|     R/s|     W/s|  Voxels|  Octets|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  object|  5.113s|  5.058s|  410161|  414621| 2097152|  299594|
|  direct|  4.037s|  4.869s|  519483|  430715| 2097152|  299594|
|   octet|  4.994s|  1.273s|  419934| 1647409| 2097152|  299594|

Memory Tests
------------

|   Depth|    Dims|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|-------:|
|       5|      32|  0.009s|  0.002s|    4096|     586| 0.031MB|
|       6|      64|  0.070s|  0.019s|   32768|    4682| 0.250MB|
|       7|     128|  0.600s|  0.153s|  262144|   37450| 2.000MB|
|       8|     256|  4.989s|  1.269s| 2097152|  299594|16.000MB|

SCHEMA I16M16P
==============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|
|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.000s|  0.001s|
|  Expand|  0.000s|  0.000s|  0.003s|  0.019s|
|    Init|  0.001s|  0.000s|  0.005s|  0.041s|
|    Walk|  0.000s|  0.001s|  0.003s|  0.027s|

R/W Tests
---------

|    Type|    Read|   Write|     R/s|     W/s|  Voxels|  Octets|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  object|  0.089s|  0.063s|  368180|  520127|   32768|    4679|
|  direct|  0.047s|  0.059s|  697191|  555390|   32768|    4679|
|   octet|  0.063s|  0.018s|  520127| 1820444|   32768|    4803|

Memory Tests
------------

|   Depth|    Dims|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|-------:|
|       5|      32|  0.008s|  0.002s|    4096|     586| 0.031MB|
|       6|      64|  0.067s|  0.017s|   32768|    4803| 0.250MB|

SCHEMA I8M16P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|
|-------:|-------:|-------:|-------:|-------:|
|  Create|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.000s|  0.000s|  0.002s|  0.010s|
|    Init|  0.000s|  0.001s|  0.004s|  0.041s|
|    Walk|  0.000s|  0.000s|  0.005s|  0.022s|

R/W Tests
---------

|    Type|    Read|   Write|     R/s|     W/s|  Voxels|  Octets|
|-------:|-------:|-------:|-------:|-------:|-------:|-------:|
|  object|  0.077s|  0.061s|  425558|  537180|   32768|    3367|
|  direct|  0.048s|  0.056s|  682667|  585143|   32768|    3588|
|   octet|  0.062s|  0.015s|  528516| 2184533|   32768|    3316|

Memory Tests
------------

|   Depth|    Dims|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|-------:|
|       5|      32|  0.007s|  0.002s|    4096|     586| 0.016MB|
|       6|      64|  0.062s|  0.016s|   32768|    3316| 0.125MB|
