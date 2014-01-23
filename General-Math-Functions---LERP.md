## Description
This function takes in three values that serve as the beginning point, ending point, and interpolation value respectively.

## Usage

Source:
```
#include <iostream>
#include "TerrehbyteMath.h"

void main()
{
	// Create two values to interpolate from
	float fBeginning = 0;
	float fEnding = 10;
	
	// Call LERP w/ an interpolation value of 0.5 (meaning half way)
	float fMiddle = tbyte::LERP(fBeginning, fEnding, 0.5);
	std::cout << fMiddle;
}
```

Output:
```
5
```