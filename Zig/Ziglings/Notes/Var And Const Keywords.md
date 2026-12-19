To declare a variable in Zig, you have two choices, either a `const` or a `var`, and they are pretty clear:

```Zig

const std = @import("std")

pub fn main() void {
	const a: u8 = 10;
	var b: i8 = a - 12;
	
	b = b - 10;
	
	std.debug.print("{} {}\n", .{ a, b });
}

```

You'll get an error if you declare a `var` without chaning (mutating it's value), and the message would say that you should use a `const` instead.
You will also get and error if a variable is not used.

You can declare a `const`without a type, and it'd be a `comptime int`, inferred, but you can't do that to a `var`, because the compiler must know the type of the it, that is because it is actually still a `comptime int`, but it points to an area in memory, so it needs to know the type to determine the size of the memory chunk:

```Zig

const v1 = 5; // Ok
var v2 = 5 // Error!
var v3: u8 = 5 // Ok

```
