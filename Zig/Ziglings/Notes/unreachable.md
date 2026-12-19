I quote: Zig has an "unreachable" statement. Use it when you want to tell the compiler that a branch of code should never be executed and that the mere act of reaching it is an error.

```Zig

if (true) {
	...
} else {
	unreachable;
}

```