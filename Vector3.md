## Description
Vector3 is a class intended for use in denoting points and vectors in 3D space.

## Members

### Data Types

Member | Description
-------|------------
m_fX | Float representing X-coordinate
m_fY | Float representing Y-coordinate
m_fZ | Float representing Z-coordinate
--

### Member Functions

Function | Description
---------|-------------
Vector3() | Constructor
~Vector() | Deconstructor
GetEulerAngle | Returns the angle formed by the projection of two Vector3 instances
GetDotProduct | Returns a float containing the Dot Product of two Vector3 instances
GetCrossProduct | Returns a float containing the Cross Product of two Vector3 instances
GetNormal | Returns a Vector3 containing a normalized vector
GetMagnitude | Returns a float containing the magnitude of a vector
Lerp | Returns a linearly interpolated Vector3 given its parameters
--

### Operators

Operator | Description
---------|-------------
+ , += | Returns a Vector3 with the sum of two Vector3
+ , += | Returns a Vector3 with the sum of a scalar added to all data members
- , -= | Returns a Vector3 with the difference of two Vector3
- , -= | Returns a Vector3 with the difference of a scalar subtracting all data members
* , *= | Returns a Vector3 with the product of a scalar multiplied against all data members
/ , /= | Returns a Vector3 with the divisor of a scalar dividing against all data members
=      | Assigns and returns the Vector3 with another Vector3
==     | Returns a bool indicating whether or not two Vector3 are the alike
--