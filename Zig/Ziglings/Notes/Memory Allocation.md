This is how a typical memory allocation would look like in `Zig`:

```Zig

const std = @import("std");

// memory allocation can fail, so the return type is !void
pub fn main() !void {
	var arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
	defer arena.deinit();

	const allocator = arena.allocator();

	const ptr = try allocator.create(i32);

	std.debug.print("ptr={*}\n", .{ptr});

	const slice_ptr = try allocator.alloc(f64, 5);
	std.debug.print("slice_ptr={*}\n", .{slice_ptr});
}

```

The `Zig` documentation recommends using an arena allocator for simple program.
