An error union is a way to express the fact that a return value of a function or a variable itself can either be of a valid type or an error, and uses this syntax: `error_type!success_type`

```Zig

const MyErrors = error{ErrOne};

var x: MyErrors!i32 = 10;

x = MyErrors.ErrOne;

```

Types can also be inferred in case of an error set by simply not writing them:

```Zig

fn func() !void {
	// ...
}

```