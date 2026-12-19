The keyword defer in Zig is used to run a function at the end of the scope/block, you call a function somewhere and it'll run at the end of the block:

```Zig

{
	defer func():
	
	// some code...
	
	// func() will be ran exactly here
}

```

This feature is used to manager resources like files and sorts, and it is useful because if an error happens and a block exits early, the resource cleanup will be ran anyway. Although you literally use it on anything, even print or math code.

When there are multiple defers in one block, they are executed in reverse order:

```Zig

var x: u8 = 10;

{
	defer x = x + 10;
	defer x = x / 10;
}

std.debug.print("x: {}", .{ x }); // x: 11

```

If the cleanup you want to run is only in case the block fails and exits early, there's a more suited word for that; errdefer:

```Zig

{
	errderfer std.debug.print("Failed\n", .{});
	
	try canFail();
}
```