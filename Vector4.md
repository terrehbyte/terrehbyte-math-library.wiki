## Description
Vector4 is a class intended for use in denoting points and vectors in 2D or 3D space, but for use with transformation matrices.

## Members

### Data Types

Member | Description
-------|------------
m_fW | Float representing W-coordinate
m_fX | Float representing X-coordinate
m_fY | Float representing Y-coordinate
n_fZ | Float representing Z-coordinate
--

### Member Functions

Function | Description
---------|-------------
Vector4() | Constructor
~Vector() | Deconstructor
GetNormal | Returns a Vector4 containing a normalized vector
GetMagnitude | Returns a float containing the magnitude of a vector
ConstructFromHex | Assigns the given color values as W, X, Y, Z as Red, Green, Blue, and Alpha respectively
--

### Operators

Operator | Description
---------|-------------
+ , += | Returns a Vector4 with the sum of two Vector4
+ , += | Returns a Vector4 with the sum of a scalar added to all data members
- , -= | Returns a Vector4 with the difference of two Vector4
- , -= | Returns a Vector4 with the difference of a scalar subtracting all data members
* , *= | Returns a Vector4 with the product of a scalar multiplied against all data members
/ , /= | Returns a Vector4 with the divisor of a scalar dividing against all data members
=      | Assigns and returns the Vector4 with another Vector4
==     | Returns a bool indicating whether or not two Vector4 are the alike
--