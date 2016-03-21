# voctopus&#x2F;util

* [Description &amp; Usage](#description)
* [Functions](#functions)

 - [getUint24](#getUint24)

 - [setUint24](#setUint24)

 - [sump8](#sump8)

 - [maxOctreeSize](#maxOctreeSize)

 - [npot](#npot)

 - [loop3D](#loop3D)

# Description
This module contains an assortment of functions used internally in Voctopus.




#Functions
***
## getUint24
### getUint24()  &#x21e8; 

Provide a 24 bit int implementation for DataViews. Note this
causes two reads/writes per call, meaning it's going to be
around half as fast as the native implementations.






***
## setUint24
### setUint24()  &#x21e8; 

Setter for Uint24.






***
## sump8
### sump8(n)  &#x21e8; `int`

Sum of powers of 8 up to n. Used in various calculations.



**Parameters**

| name | type | description |
|------|------|-------------|
| **n** | `int` | highest power of 8 |

**Returns**: `int`

***
## maxOctreeSize
### maxOctreeSize(depth, size)  &#x21e8; `int`

Figures out the maximum size of a voctopus octree.



**Parameters**

| name | type | description |
|------|------|-------------|
| **depth** | `int` | octree depth |
| **size** | `int` | size of a single octant in the tree |

**Returns**: `int`

***
## npot
### npot(n)  &#x21e8; `int`

Find the nearest power of two greater than a number.



**Parameters**

| name | type | description |
|------|------|-------------|
| **n** | `int` | number to test against |

**Returns**: `int`

***
## loop3D
### loop3D(size, cbs)  &#x21e8; `undefined`

Used to loop through every voxel in an octree and run callbacks. Used for
Voctopus testing. Three nested loops of X, Y, and Z axis, supporting a callback
for each iteration of each loop as supplied in the cbs parameter.



**Parameters**

| name | type | description |
|------|------|-------------|
| **size** | `int` | size of a volume |
| **cbs** | `Object` | callback object {x:f(vector),y:f(vector),z:f(vector)} |

**Returns**: `undefined`









