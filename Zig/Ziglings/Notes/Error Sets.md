You can define and error set in Zig and use it as an enum to "catch" errors using the keyword `error`:

```Zig

const std = @import("std");

const MyErrors = error{
	ErrOne,
	ErrTwo,
};

fn what_error(val: u8) MyErrors {
	if (val == 0) return MyErrors.ErrOne;
	return MyErrors.ErrTwo;
}

pub fn main() void {
	std.debug.print("{}", .{ what_error(10) });
}

```