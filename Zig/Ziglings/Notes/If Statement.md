Zig has the usual if statement stuff, with one more thing that it only accepts booleans, you can't do `if (2)`.

```Zig

const std = @import("std")

pub fn main() void {
	const a = 3;
	
	if (a != 3) {
		std.debug.print("It's not 3\n", .{});
	} else if (a < 3) {
		std.debug.print("It's less than 3\n", .{});
	} else if (a > 3) {
		std.debug.print("It's more than 3\n", .{});
	} else if (a == 3){
		std.debug.print("It's 3\n", .{});
	} else {
		std.debug.print("No Idea bro\n", .{});
	}
}

```

You can also have the "ternary" if statment (I'm not sure if it's called this as well in Zig):

```Zig

const is_ok = true;

const statemnt = if (is_ok) "He is ok." else "He is not ok.";

```