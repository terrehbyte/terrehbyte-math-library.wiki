## Description
Matrix4 is a class containing a 4x4 matrix intended for use in transforming 2D points in 2D space.

## Members

### Data Types

Member | Description
-------|------------
m_afArray[4][4] | A 2D array of floats for all elements of the 4x4 matrix
--

### Member Functions

Function | Description
---------|-------------
Matrix4() | Constructor
~Matrix4() | Deconstructor
Transpose | Returns a Matrix4 containing the transpose
PointTransform | Returns a Matrix4 containing a point transformed by the matrix
VectorTransform | Returns a Matrix4 containing a Vector transformed by the matrix
MakeIdentityMatrix | Assigns and returns the values of the identity matrix
MakeOGLOrthoProjMatrix | Assigns and returns the values of OpenGL's Orthographic Projection matrix
MakeOrthoProjMatrix | Assigns and returns the values of Scratch a Pixel's Orthographic Projection matrix
Scale | Applies the transformation matrix to the returned vector using the scaling formula
MakeXRotationMatrix | Returns a X-rotation matrix that can transform points using given angle in radians
MakeYRotationMatrix | Returns a Y-rotation matrix that can transform points using given angle in radians
MakeZRotationMatrix | Returns a Z-rotation matrix that can transform points using given angle in radians
--

### Operators

Operator | Description
---------|-------------
+ , += | Returns a Matrix4 with the sum of two Matrix4
+ , += | Returns a Matrix4 with the sum of a scalar added to all data members
- , -= | Returns a Matrix4 with the difference of two Matrix4
- , -= | Returns a Matrix4 with the difference of a scalar subtracting all data members
* , *= | Returns a Matrix4 with the product of two matrices being concatenated
* , *= | Returns a Matrix4 with the product of a scalar multiplied against all data members
/ , /= | Returns a Matrix4 with the divisor of a scalar dividing against all data members
=      | Assigns and returns the Matrix4 with another Matrix4
==     | Returns a bool indicating whether or not two Matrix4 are the alike
>      | Returns a bool indicating whether all left-term elements are greater than all right-term elements
<      | Returns a bool indicating whether all left-term elements are less than all right-term elements
>=      | Returns a bool indicating whether all left-term elements are greater and/or equal to than all right-term elements
< =     | Returns a bool indicating whether all left-term elements are less than and/or equal to all right-term elements
--