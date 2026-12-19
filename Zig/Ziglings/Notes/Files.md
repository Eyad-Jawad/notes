You can open directories and files this way:

```Zig

pub fn main(init: std.process.Init) !void {
	const io = init.io;
	
	const cwd: std.Io.Dir
	
	cwd.createDir(io, "output", .default_dir) catch |e| switch (e) {
		error.PathAlreadyExists => {},
		else => return e,
	};
	
	const file: std.Io.File = try output_dir.createFile(io, "zigling.txt", .{});
	defer file.close(io);
	
	var file_writer = file.writer(io, &.{});
	const writer = &file_writer.interface;
	
	const byte_written = try writer.write("It's zigling time!");
	std.debug.print("Successfully wrote {d} bytes.\n", .{byte_written});
}

```

```Zig
// ... try output_dir.createFile(io, "zigling.txt", .{});
//                                                   ^^^
// we passed this anonymous struct to the function call
//
// this is the struct `CreateFlag` with default fields
// {
//     read: bool = false,
//     truncate: bool = true,
//     exclusive: bool = false,
//     lock: Lock = .none,
//     lock_nonblocking: bool = false,
//     mode: Mode = default_mode
// }

```

To know more:
`https://ziglang.org/documentation/master/std/#std.Io.Dir`