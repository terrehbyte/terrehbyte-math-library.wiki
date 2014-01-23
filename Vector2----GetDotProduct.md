## Description
This function returns a float containing the "Dot Product" of two Vector2 objects: the instance calling said function and the instance provided as the argument.

## Usage

```
#include <iostream>
#include "TerrehbyteMath.h"

void main()
{
	// Create one of two Vector2 & populate
	tbyte::Vector2 MyTestVector2;
	MyTestVector2.fX = 55;
	MyTestVector2.fY = 65;

	// Create the other Vector2 & populate	
	tbyte::Vector2 MyOtherTestVector;
	MyOtherTestVector2.fX = 65;
	MyOtherTestVector2.fY = 45;
	
	// Call GetDotProduct
	MyTestVector2.GetDotProduct(MyOtherTestVector);
}
```

Output:
```
6500
```