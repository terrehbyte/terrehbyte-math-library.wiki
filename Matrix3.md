## Description
Matrix3 is a class containing a 3x3 matrix intended for use in transforming 2D points in 2D space.

## Members

### Data Types

Member | Description
-------|------------
m_afArray[3][3] | A 2D array containing space for all elements of the 3x3 matrix
--

### Member Functions

Function | Description
---------|-------------
Matrix3() | Constructor
~Matrix3() | Deconstructor
Transpose | Returns a Matrix3 containing the transpose
VectorTransform | Returns a vector that is transformed by the current matrix
MakeIdentityMatrix | Assigns and returns the values of the identity matrix
Scale | Applies the transformation matrix to the returned vector using the scaling formula
MakeXRotationMatrix | Returns a X-rotation matrix that can transform points using given angle in radians
MakeYRotationMatrix | Returns a Y-rotation matrix that can transform points using given angle in radians
MakeZRotationMatrix | Returns a Z-rotation matrix that can transform points using given angle in radians
--

### Operators

Operator | Description
---------|-------------
+ , += | Returns a Matrix3 with the sum of two Matrix3
+ , += | Returns a Matrix3 with the sum of a scalar added to all data members
- , -= | Returns a Matrix3 with the difference of two Matrix3
- , -= | Returns a Matrix3 with the difference of a scalar subtracting all data members
* , *= | Returns a Matrix3 with the product of two matrices being concatenated
* , *= | Returns a Matrix3 with the product of a scalar multiplied against all data members
/ , /= | Returns a Matrix3 with the divisor of a scalar dividing against all data members
=      | Assigns and returns the Matrix3 with another Matrix3
==     | Returns a bool indicating whether or not two Matrix3 are the alike
--