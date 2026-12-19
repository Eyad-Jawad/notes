You can use a for loop in Zig to loop on an array:

```Zig

const string = [_]u8{ 'E', 'y', 'a', 'd' };

for (string) |character| {
	std.debug.print("{c}", .{ character });
}

```

`(s)` is the iterable, and `c` is the element of it.

You can also capture the index and somehow the language will increment it accordingly:

```Zig

const string = [_]u8{ 'E', 'y', 'a', 'd' };

for (string, 0..) |character, i| {
	const new_character = character + i;
	std.debug.print("{c}", .{ new_character });
}

```

So to imitate a normal for loop you'd do:

```Zig

for (0..100) |i| {
	// do work...
}

```

You can also use loops as a value for variables by using `break x` as `return x`, but for loops, but as is, it won't work, you need a default value in case a loop doesn't exit from a `break` and ends normally, herein we can use the `else y` as a fallback from the [[If Statement]]:

```Zig

const val: u8 = while (someValue < 10) : (someValue += 1) {
	if (someCondition) {
		break 3;
	}
} else 2;

```

Likewise is a for loop.

