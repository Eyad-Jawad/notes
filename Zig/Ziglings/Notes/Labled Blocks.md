You can lable blocks in Zig, and have them return a value:

```Zig

const val = someLabel: {
	while (true) {
		var someValue func1() + func2();
		break :someLabel var;
	}
	unreachable;
};

```

If you don't use [[unreachable]] use `else`.
You can use this to break from loops at a specific level.
You can even use them with `continue`:

```Zig

while_loop: while (true) {
	continue :while_loop;
}

```

