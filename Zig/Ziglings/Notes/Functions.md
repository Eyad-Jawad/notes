To define a function in Zig you'd write:

```Zig

fn func_name(params: type) return_type {
	// do something
	return xyz;
}

```

Know that arguments are always passed as constants to functions, so doing this will raise and error:

```Zig

fn func(arg: u8) void {
	arg = 10; // error!
}

```
