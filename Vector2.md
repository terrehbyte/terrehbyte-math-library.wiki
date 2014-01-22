## Description
Vector2 is a class intended for use in denoting points and vectors in 2D space.

## Members

### Data Types

Member | Description
-------|------------
m_fX | Float representing X-coordinate
m_fY | Float representing Y-coordinate
--

### Member Functions

Function | Description
---------|-------------
Vector2() | Constructor
~Vector() | Deconstructor
GetEulerAngle | Returns the angle formed by the projection of two Vectors
[GetDotProduct](https://github.com/terrehbyte/terrehbyte-math-library/wiki/Vector2----GetDotProduct) | Returns a float containing the Dot Product of two Vector2 instances
GetNormal | Returns a Vector2 containing a normalized vector
GetMagnitude | Returns a flaot containing the magnitude of a vector
Lerp | Returns a linearly interpolated Vector2 given its parameters
--

### Operators

Operator | Description
---------|-------------
+ , += | Returns a Vector2 with the sum of two Vector2
+ , += | Returns a Vector2 with the sum of a scalar added to all data members
- , -= | Returns a Vector2 with the difference of two Vector2
- , -= | Returns a Vector2 with the difference of a scalar subtracting all data members
* , *= | Returns a Vector2 with the product of a scalar multiplied against all data members
/ , /= | Returns a Vector2 with the divisor of a scalar dividing against all data members
=      | Assigns and returns the Vector2 with another Vector2
==     | Returns a bool indicating whether or not two Vector2 are the alike
--


