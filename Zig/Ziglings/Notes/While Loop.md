A while loop follows the same boolean rules as mentioned [[If Statement|here]].

```Zig

var a: i16 = 10;

while (a < 20) {
	a += 1;
}

```

And a while loop can do something interesting, it can do a continue expression which runs at the end of each loop or when `continue` is invoked:

```Zig

var a: i16 = 10

while (a < 20) : (a += 2) {
	if (a == 18) continue;
	std.debug.print("a = {}\n", .{ a });
}

```

There's also a `break` statement:

```Zig

var a:m i16 = 10

while (a < 20) : (a + 3) {
	if (a == 9) break;
	std.debug.print("a = {}\n", .{ a });
}

```