You can catch an error and set a default value using the keyword `catch default_value`:

```Zig

var result: bool = a_function_that_can_fail(10) catch false;

```

You can also catch specific errors:

```Zig

var result: u8 = func(12) catch |err| {
	if (err == MyErrors.ErrOne) {
		return 1;
	} 
	if (err == MyErrors.ErrTwo) {
		return 2;
	}
	
	return 3;
};

```

Or better yet set a handlers for each one:

```Zig

var result = interface(12);

fn interface(val: u8) u8 {
	return catch_err_one(val) catch |err| {
		if (err == MyErrors.ErrTwo) {
			return 2;
		}
	};
}

fn catch_err_one(val: u8) {
	return func(val) catch |err| {
		if (err == MyErrors.ErrOne) {
			return 1;
		}
		
		return err;
	};
}

```

Sometimes you don't want to write anything special to an error, just return 0:

```Zig

var res = func(2) catch |err| return err;

```

There's a shorter expression which does exactly the above:

```Zig

var res = try func(2);

```

If you don't catch some errors, an error will be raised and won't be handled, just because something can be an [[Error Unions|error union]] does not mean it will be handled by itself, if a function return the failing side of the return type, and error will be raised.
