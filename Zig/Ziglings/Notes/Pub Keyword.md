Zig functions are private by default, except for the main function, which should be public:

```Zig

const std = @import("std");

pub fn main() void {
	std.debug.print("Hellow World\n", .{});
}

```
