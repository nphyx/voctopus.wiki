
Benchmarks
==========
This page includes some benchmarks run against the current version of Voctopus.
They're useful for comparing the performance and memory use characteristics of
different schemas, and as a way to measure the impact of code changes. A brief
description of each test suite follows.

Init Tests
----------
These tests cover the time it takes to initialize a new Voctopus, how long
it takes to expand it to full size, and the total time to traverse the octree
to each voxel.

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

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.002s|  0.000s|  0.000s|  0.001s|  0.000s|
|  Expand|  0.002s|  0.007s|  0.040s|  0.317s|  2.543s|
|Traverse|  0.007s|  0.009s|  0.060s|  0.479s|  3.855s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.003s|  0.003s|     512|      73| 0.063MB|
|       5|  0.011s|  0.013s|    4096|     585| 0.500MB|
|       6|  0.085s|  0.099s|   32768|    4681| 4.000MB|
|       7|  0.707s|  0.780s|  262144|   37449|32.000MB|
|       8|  5.739s|  6.334s| 2097152|  299593|56.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      73| 0.063MB|
|       5|  0.009s|  0.010s|    4096|     585| 0.500MB|
|       6|  0.078s|  0.083s|   32768|    4681| 4.000MB|
|       7|  0.602s|  0.676s|  262144|   37449|32.000MB|
|       8|  4.927s|  5.449s| 2097152|  299593|56.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.000s|  0.003s|     512|      73| 0.063MB|
|       5|  0.005s|  0.008s|    4096|     585| 0.500MB|
|       6|  0.034s|  0.045s|   32768|    4681| 4.000MB|
|       7|  0.271s|  0.354s|  262144|   37449|32.000MB|
|       8|  2.192s|  2.798s| 2097152|  299593|56.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.001s|  0.002s|     512|      73| 0.008MB|
|       5|  0.010s|  0.010s|    4096|     585| 0.063MB|
|       6|  0.073s|  0.083s|   32768|    4681| 0.500MB|
|       7|  0.600s|  0.666s|  262144|   37449| 4.000MB|
|       8|  4.917s|  5.519s| 2097152|  299593|32.000MB|

SCHEMA I8M24P
=============

Initialization Tests
--------------------

|   Depth|       4|       5|       6|       7|       8|
|-------:|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.000s|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.001s|  0.003s|  0.020s|  0.164s|  1.233s|
|Traverse|  0.001s|  0.009s|  0.069s|  0.581s|  4.940s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      73| 0.031MB|
|       5|  0.011s|  0.012s|    4096|     585| 0.250MB|
|       6|  0.091s|  0.097s|   32768|    4681| 2.000MB|
|       7|  0.742s|  0.811s|  262144|   37449|16.000MB|
|       8|  6.203s|  6.734s| 2097152|  299593|28.000MB|
|*direct*|        |        |        |        |        |
|       4|  0.001s|  0.002s|     512|      73| 0.031MB|
|       5|  0.010s|  0.010s|    4096|     585| 0.250MB|
|       6|  0.081s|  0.093s|   32768|    4681| 2.000MB|
|       7|  0.681s|  0.767s|  262144|   37449|16.000MB|
|       8|  5.597s|  6.249s| 2097152|  299593|28.000MB|
| *octet*|        |        |        |        |        |
|       4|  0.000s|  0.002s|     512|      73| 0.031MB|
|       5|  0.004s|  0.005s|    4096|     585| 0.250MB|
|       6|  0.029s|  0.036s|   32768|    4681| 2.000MB|
|       7|  0.219s|  0.298s|  262144|   37449|16.000MB|
|       8|  1.850s|  2.437s| 2097152|  299593|28.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       4|  0.002s|  0.001s|     512|      73| 0.004MB|
|       5|  0.009s|  0.011s|    4096|     585| 0.031MB|
|       6|  0.081s|  0.090s|   32768|    4681| 0.250MB|
|       7|  0.672s|  0.759s|  262144|   37449| 2.000MB|
|       8|  5.628s|  6.307s| 2097152|  299593|16.000MB|

SCHEMA I8M16P
=============

Initialization Tests
--------------------

|   Depth|       3|       4|       5|       6|
|-------:|-------:|-------:|-------:|-------:|
|    Init|  0.000s|  0.000s|  0.000s|  0.000s|
|  Expand|  0.000s|  0.000s|  0.002s|  0.011s|
|Traverse|  0.000s|  0.001s|  0.008s|  0.061s|

R/W Tests
---------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|*object*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|       9| 0.002MB|
|       4|  0.001s|  0.001s|     512|      73| 0.016MB|
|       5|  0.011s|  0.014s|    4096|     585| 0.125MB|
|       6|  0.080s|  0.090s|   32768|    3611| 1.000MB|
|*direct*|        |        |        |        |        |
|       3|  0.000s|  0.000s|      64|       9| 0.002MB|
|       4|  0.001s|  0.002s|     512|      73| 0.016MB|
|       5|  0.009s|  0.010s|    4096|     585| 0.125MB|
|       6|  0.074s|  0.085s|   32768|    3906| 1.000MB|
| *octet*|        |        |        |        |        |
|       3|  0.000s|  0.001s|      64|       9| 0.002MB|
|       4|  0.000s|  0.001s|     512|      73| 0.016MB|
|       5|  0.004s|  0.005s|    4096|     585| 0.125MB|
|       6|  0.027s|  0.034s|   32768|    3977| 1.000MB|

Memory Tests
------------

|   Depth|    Read|   Write|  Voxels|  Octets|  Memory|
|:------:|-------:|-------:|-------:|-------:|-------:|
|       3|  0.000s|  0.000s|      64|       9| 0.000MB|
|       4|  0.001s|  0.001s|     512|      73| 0.002MB|
|       5|  0.009s|  0.011s|    4096|     585| 0.016MB|
|       6|  0.074s|  0.082s|   32768|    3906| 0.125MB|
