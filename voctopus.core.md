# core

* [Description &amp; Usage](#description)
* [Functions](#functions)

 - [setOctet](#setOctet)

 - [walk](#walk)

 - [init](#init)

 - [get](#get)

 - [set](#set)

 - [getVoxel](#getVoxel)

 - [setVoxel](#setVoxel)

 - [allocateOctets](#allocateOctets)

 - [expand](#expand)

 - [initializeOctet](#initializeOctet)

# Description
Voctopus Core
=============

This contains the core Voctopus object.

Quick definition of terms:
1 octant = one voxel at a given depth
1 octet = 8 octants, or one tree node


**Members:**

+ octantSize
+ startSize


#Functions
***
## setOctet
### setOctet(index, data)  &#x21e8; `undefined`

Sets the data for each element in an octet. Pointers are managed automatically.
This can be a big performance boost when you have multiple voxels to write to the
same octet, since it avoids redundant traversal.

**Example**:
```js
```javascript
let voc = new Voctopus(6);
let data = array[
	 {}, // members may be empty, but must be present so the indexes are correct
	 {r:210,g:12,b:14,m:2}, // can use all properties
	 {r:7},   // or
	 {g:82},  // any
	 {b:36},  // combination
	 {r:255}, // thereof
	 {},
	 {}
];
// in this example, walk to the second-lowest depth to find the pointer
voc.init([0,0,1]);
let index = voc.walk([0,0,1]).p;
voc.set.octet(index, data); // and done!
```
```


**Parameters**

| name | type | description |
|------|------|-------------|
| **index** | `int` | Sets the data for each element in an octet. Pointers are managed automatically.
This can be a big performance boost when you have multiple voxels to write to the
same octet, since it avoids redundant traversal. |
| **data** | `array` | 8-element array of objects containing voxel properties |

**Returns**: `undefined`

***
## walk
### walk(v, depth, startPointer)  &#x21e8; `ArrayBuffer`

Walks the octree from the root to the supplied position vector, building an
array of indices of each octet as it goes, then returns the array. Optionally
initializes octets when init = true.



**Parameters**

| name | type | description |
|------|------|-------------|
| **v** | `vector` | coordinate vector of the target voxel |
| **depth** | `int` | maximum depth to walk to (default this.depth) |
| **startPointer** | `int` | start pointer (defaults to start of root octet) |

**Returns**: `ArrayBuffer`indexes of octant at each branch

***
## init
### init(v, depth, init)  &#x21e8; `int`

Initializes a voxel at the supplied vector and branch depth, walking down the
tree and allocating voxels at each level until it hits the end.



**Parameters**

| name | type | description |
|------|------|-------------|
| **v** | `vector` | coordinate vector of the target voxel |
| **depth** | `int` | depth to walk to (default this.depth) |
| **init** | `bool` | if true, initializes new octants as it walks (default false) |

**Returns**: `int`index

***
## get
### get(index)  &#x21e8; `undefined`

Gets the properties of an octant at the specified index.



**Parameters**

| name | type | description |
|------|------|-------------|
| **index** | `int` | Gets the properties of an octant at the specified index. |

**Returns**: `undefined`

***
## set
### set(index, props)  &#x21e8; `undefined`

Sets the properties of an octant at the specified index.



**Parameters**

| name | type | description |
|------|------|-------------|
| **index** | `int` | Sets the properties of an octant at the specified index. |
| **props** | `object` | a property object, members corresponding to the schema |

**Returns**: `undefined`

***
## getVoxel
### getVoxel(v)  &#x21e8; `undefined`

Gets the properties of an octant at a given coordinate vector.



**Parameters**

| name | type | description |
|------|------|-------------|
| **v** | `vector` | [x,y,z] position |

**Returns**: `undefined`

***
## setVoxel
### setVoxel(v, props)  &#x21e8; `undefined`

Sets the properties of an octant at a given coordinate vector..



**Parameters**

| name | type | description |
|------|------|-------------|
| **v** | `vector` | [x,y,z] position |
| **props** | `object` | a property object, members corresponding to the schema |

**Returns**: `undefined`

***
## allocateOctets
### allocateOctets(count)  &#x21e8; `array`

Returns the next available unused octet position, calling Voctopus#expand
if it needs to create more space.



**Parameters**

| name | type | description |
|------|------|-------------|
| **count** | `int` | number of octets to allocate (default 1) |

**Returns**: `array`array of new pointers

***
## expand
### expand()  &#x21e8; `bool``bool`

Prunes redundant octets (those which are empty or have identical values). Freed
octets are added to the freedOctets array.





**Returns**: `bool`true on success or nothing to be done, false on failure

Voctopus.prototype.prune = function() {
	var d = 0, cursor = this.octantSize, nextOctet = 0, pointer = this.schema.find((el) => el.label === "p");
	function checkOctet() {
			
	}
}

/**
Expands the internal storage buffer. This is a VERY EXPENSIVE OPERATION and
should be avoided until neccessary.
**Returns**: `bool`true if the voctopus was expanded, otherwise false

***
## initializeOctet
### initializeOctet(o)  &#x21e8; `undefined`

Initializes the values of an entire octet to 0.



**Parameters**

| name | type | description |
|------|------|-------------|
| **o** | `int` | byteOffset for start of octet |

**Returns**: `undefined`









