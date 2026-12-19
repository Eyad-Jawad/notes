You can use the keyword `comptime` with [[Var And Const Keywords|variables]] or about any other thing to tell the compiler to do this in compile time, you can drop writing the types if it is a `var`, because the compiler would understand that this value will change throughout runtime, but it that change can be handled in compile time.

You can also use the `comptime` keyword to communicate intent, as to say that this value must be known at compile time, this parameter must be known at compile, or etc.

You can put `comptime` before a function paramter to enforce that the parameter must be known at compile time

You could also expect errors and solve them at compile time, EX:

```Zig

if (x == 0) @compileError("X cannot be 0");

```

`comptime` is required when passing types, for they must be known at compile time, like `u8`.

Take a look at this function:

```Zig

fn makeSequence(comptime T: type, comptime size: usize) [size]T {
	var sequence: [size]T = undefined;
	var i: usize = 0;
	
	while (i < size) : (i += 1) {
		sequence[i] = @as(T, @intCast(i)) + 1;
	}
	
	return sequence;
}

```

This function takes a `comptime` size, as `templates` in C++ (and generics in Rust, I'd imagine)

You could also pass a parameter to a function that accepts `anytype` and it'll accept, as the name suggests, `anytype` of variable.

Then we can use builtins such as `@TypeOf()`, `@typeInfo()`, `@typeName()`, `@hasDecl()`, and `@hasField()` to determine more about the type that has been passed in. All of this logic will be performed entirely at compile time.

This is how to use `@hasDecl`;

```Zig

const has_increment = @hasDecl(Foo, "increment");

```

So you must first get the type of the `anytype` using `@TypeOf`, then pass it to `@hasDecl`.

Normal `for` loop can't be used with `comptime` stuff, but you can use `inline for`:

```Zig

inline for (.{ u8, u16, u32, u64 }) |T| {
    print("{} ", .{@typeInfo(T).int.bits});
}

```

Check these lines out:

```Zig

const field_names = @typeInfo(Narcissus).@"struct".field_names;
const field_types = @typeInfo(Narcissus).@"struct".field_types;

inline for (field_types, field_names) |field_type, field_name| {
	if (field_type != void) {
		print(" {s}", .{field_name});
	}
}

```

There's also `inline while`:

```Zig

const foo = [3]*const [5]u8{ "~{s}~", "<{s}>", "d{s}b" };
comptime var i = 0;

inline while ( i < foo.len ) : (i += 1) {
    print(foo[i] ++ "\n", .{foo[i]});
}

```


```Zig

As a matter of fact, you can put 'comptime' in front of any expression to force it to be run at compile time.

Execute a function:
comptime llama();

Get a value:
bar = comptime baz();

Execute a whole block:
comptime {
	bar = baz + biff();
	llama(bar);
}

Get a value from a block:
var llama = comptime bar: {
	const baz = biff() + bonk();
	break :bar baz;
}    

```

You can use that to do `comptime assert` to catch mistakes at compile time, as well, but this would require that the checked things are known at compile time, and are `comptime`.