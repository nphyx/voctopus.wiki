# Global

* [Description &amp; Usage](#description)
* [Functions](#functions)

 - [getUint24](#getUint24)

 - [sump8](#sump8)

 - [Voctopus](#Voctopus)

 - [traverse](#traverse)

 - [walk](#walk)

 - [getEmptyOctet](#getEmptyOctet)

 - [allocateOctet](#allocateOctet)

 - [prune](#prune)

 - [expand](#expand)

 - [initializeOctet](#initializeOctet)

 - [octantOffset](#octantOffset)

# Description





#Functions
***
## getUint24
### getUint24()  &#x21e8; 

Provide a 24 bit int implementation for DataViews. Note this
causes two reads/writes per call, meaning it's going to be
around half as fast as the native implementations.






***
## sump8
### sump8()  &#x21e8; 

Sum of powers of 8 up to n. Used in various calculations.






***
## Voctopus
### Voctopus()  &#x21e8; 

Quick definition of terms:
1 octant = one voxel at a given depth
1 octet = 8 octants, or one tree node

TODO: Deal with endianness in buffer






***
## traverse
### traverse()  &#x21e8; 

Traverses the octree from the root to the supplied position vector, returning
the buffer index of the leaf octant. Optionally initializes new octets when
init = true.






***
## walk
### walk()  &#x21e8; 

Walks the octree from the root to the supplied position vector, building an
array of indices of each octet as it goes, then returns the array. Optionally
initializes octets when init = true.






***
## getEmptyOctet
### getEmptyOctet()  &#x21e8; 

Returns the next available unused octet position, calling Voctopus#allocateOctet
if a previously freed octet is available, which may in turn trigger an expansion
via Voctopus#expand (side effect warning).






***
## allocateOctet
### allocateOctet()  &#x21e8; 

Allocates an octet, returning its address and incrementing the nextOctet pointer.






***
## prune
### prune()  &#x21e8; 

Prunes redundant octets (those which are empty or have identical values). Freed
octets are added to the freedOctets array.






***
## expand
### expand(this.depth)  &#x21e8; 

Expands the internal storage buffer. This is a VERY EXPENSIVE OPERATION and
should be avoided until neccessary. Could result in out of memory errors.
TODO: verify data integrity in test



**Parameters**

| name | type | description |
|------|------|-------------|
| **this.depth** | `int` | max depth of tree |

**Returns**: true if the voctopus was expanded, otherwise false

***
## initializeOctet
### initializeOctet(o)  &#x21e8; 

Initializes the values of an entire octet to 0.



**Parameters**

| name | type | description |
|------|------|-------------|
| **o** | `int` | byteOffset for start of octet |


***
## octantOffset
### octantOffset(v, d)  &#x21e8; 

Returns the identity (0-7) of the suboctant at depth d, position v



**Parameters**

| name | type | description |
|------|------|-------------|
| **v** |  | global coordinate of voxel |
| **d** |  | depth to check |










