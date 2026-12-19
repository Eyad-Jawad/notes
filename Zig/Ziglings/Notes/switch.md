The switch is a chain of if elses, and the syntax is:

```Zig

switch (x) {
	1 => {...},
	2 => {...},
	else {...},
}

```

You can also use the switch to return a value:

```Zig

const x = switch (someVal) {
	1 => 2,
	2 => 3,
	else => 0,
}; // <- there's a semicolon

```

You could have a labled switch and achive a loop that has better performance (really):

```Zig

pub fn main() void {
    foo: switch (@as(u8, 1)) {
        1 => continue :foo 2,
        2 => continue :foo 3,
        3 => return,
        else => {},
    }
    std.debug.print("This statement cannot be reached\n", .{});
}

```