You use the math library when importing the standard library, and it contains many functions, like:

```Zig

const std = @import("std");

// pow(return_type, base, power)
const res: i64 = pow(i64, 88, 9); 

```