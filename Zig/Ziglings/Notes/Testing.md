Testing is built into the language, and, usually put the tests of the file inside the file itself in `Zig`.

This is the `expect`:

```Zig

test "description" {
	try testing.expect(foo(param1, param2) == expected);
	try testing.expectEqual(foo(param1, param2), expected);
	
	try testing.expect(canRaise(param1, param2) catch unreachable, expected);

	try testing.expectError(canRaise(param1, param2), error.error);
};

```

You can run the tests doing:

```Bash

zig test xyz.zig 

```
