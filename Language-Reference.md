# Entry Point
Your program starts from top level, not main function.

# Variable Declaration
'Type name' is first, and you can write variable name after that.   
e.g.)
```
int32 i; 	// i is int64.
int32 i1, i2;	// multiple declaration with ','.
int32 i3, int64 i4;

int32 x, y = 1, 2;	// you can initialize variables using multiple expression.
```

# Type
## Primitives
* sbyte
* byte
* int16
* uint16
* int32
* uint32
* int64
* uint64

## Integer Promotion Rule
Operation with only unsigned integers are promoted to uint64.  
Operation with include signed integer are promoted to int64.
