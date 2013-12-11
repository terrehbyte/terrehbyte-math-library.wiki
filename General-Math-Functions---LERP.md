## Description
This function returns a float containing the "Dot Product" of two Vector2 objects: the instance calling said function and the instance provided as the argument.

## Usage

Source:
```
#include <iostream>

void main()
{
	// Create two values to interpolate from
	float fBeginning = 0;
	float fEnding = 10;
	
	// Call LERP w/ an interpolation value of 0.5 (meaning half way)
	float fMiddle = LERP(fBeginning, fEnding, 0.5);
	cout << fMiddle;
}
```

Output:
```
5
```