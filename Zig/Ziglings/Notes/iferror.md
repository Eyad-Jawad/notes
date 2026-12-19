If error is a way to handle errors, where you check if something is an error:

```Zig

const MyErrors = error{
	ErrOne,
	ErrTwo,
};

const n: MyErrors!u8 = canFail(3);

if (n) |value| {
	std.debug.print("{}\n", .{ value });
} else |err| {
	// do work...
}

```

You can go a step futher and use a [[switch]] with it:

```Zig

.
.
.

else |err| switch (err) {
	MyErrors.ErrOne => someFunc(),
	MyError.ErrTwo => anotherFunc(),
}

```

We could add `else => { unreachable; },`  to indicate that there are only two states, but the compiler knows that it is [[unreachable]] so it'll raise an error.
