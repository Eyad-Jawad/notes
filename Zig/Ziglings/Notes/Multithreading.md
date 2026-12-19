```Zig

{
	const handle = std.Thread.spawn(.{}, func, args);
	defer handle.join(); // waits for the thread to finisha and cleans
} // we put the curly braces so defer knows when to make sure everything is done

```
ع