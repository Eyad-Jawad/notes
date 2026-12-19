If you have an integer, or an array of integers, you can print them as `UTF-8` formatted strings using this:

```Zig

const std = @import("std")

pub fn main() void {
	const a: u8 = 'a';
	std.debug.print("char: {c}\n", .{ a });
	
	const b = [_]u8{ 'E', 'y', 'a', 'd' };
	std.debug.print("string: {s}\b", .{ b });
}

```

As you can see, `{}` is normally empty when passing an argument to print.
In this case, we write `{c}` to tell the function to print the argument as a `UTF-8` formatted character, and pass `{s}` to tell the function to print the argument as a `UTF-8` formatted string.
You can substitute `{c}` for `{u}`, for some reason.