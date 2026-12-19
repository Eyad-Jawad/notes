There are two ways to print output in Zig, one is to print to the stderr:

```Zig

const std = @import("std");

pub fn main() void {
	std.debug.print("Noice\n", .{});
}

```

But this is unconventional, the more standard way is to write to stdout:

```Zig

const std = @import("std");

pub fn main(init: std.process.Init) !void {
	// Instance for input/output operations.
	const io = init.io;
	
	// We get a Writer for Standard Out...
	var stdout_writer = std.Io.File.stdout().writer(io, &.{});
	
	// ...and extract its interface so we can print() to it.
	const stdout = &stdout_writer.interface;
	
	// Unlike std.debug.print(), the Standard Out writer can fail
	// with an error. We don't care _what_ the error is, we want
	// to be able to pass it up as a return value of main(); !void is used.
	// as well as try...
	try stdout.print("Hello world!\n", .{});
}

```

There are format specifiers as well, take this for example:

```Zig

// check out this cool format string:
//
// {x:0>6}
//  ^
//  x type ('x' is lower-case hexadecimal)
//   : separator (needed for format syntax)
//    0 padding character (default is ' ')
//     > alignment ('>' aligns right)
//      6 width (use padding to force width)

const red = 0xff0000;

std.debug.print("{x:0>6}", .{ red });

```

You can make a string by doing this as well:

```Zig

var line: *const [4]u8 = undefined;
line = "Eyad";

std.debug.print("{s}", .{ line });

```

And if, for some reason, this array is an [[Error Unions|error union]] as well, there's a different way to print it:

```Zig

var line: Err!*const [4]u8 = undefined;
line = "Eyad";

std.debug.print("{!s}", .{ line }); // Notice it's {!s}

```

You also can [[Arrays#Slices|slice]] a string, but know that a string is an array of `const u8`, so don't forget the const:

```Zig

const line = "Eyad";
const slice: []cosnt u8 = line[0..2];

```

If you want to format a [[Numerical Types#Floating Types|float]] you can use `{d:.3}` or even the scientific notation `{e:.3}`.


There isn't an official documentation for formatting strings in `Zig`, but you can see the comments in `https://ziglang.org/documentation/master/std/#std.Io.Writer.print`:

```Zig

pub fn print(w: *Writer, comptime fmt: []const u8, args: anytype) Error!void

Renders `fmt` string with `args`, calling `w` with slices of bytes.

The format string must be comptime-known and may contain placeholders following this format:
{[argument][specifier]:[fill][alignment][width].[precision]}

Above, each word including its surrounding [ and ] is a parameter to be replaced with:

- **argument** is either the numeric index or the field name of the argument that should be inserted.
    - When using a field name, the field name (an identifier) must be enclosed in square brackets, e.g. `{[score]...}` as opposed to the numeric index form which can be written e.g. `{2...}`.
- **specifier** is a type-dependent formatting option that determines how a type should formatted (see below).
- **fill** is a single byte which is used to pad formatted numbers.
- **alignment** is one of the three bytes '<', '^', or '>' to make numbers left, center, or right-aligned, respectively.
    - Not all specifiers support alignment.
    - Alignment is not Unicode-aware; appropriate only when used with raw bytes or ASCII.
- **width** is the total size of the field in bytes, only applicable to number formatting.
- **precision** specifies how many decimals a formatted number should have.

Most of the parameters are optional and may be omitted. The separators (':' and '.') may be omitted when all parameters afterwards are omitted.

The **fill** parameter is an exception. If a non-zero **fill** character is required at the same time as **width** is specified, **alignment** is required, otherwise the digit following ':' is interpreted as **width**.

**specifier** supports:

- "x" and "X": numeric value in hexadecimal notation, or string in hexadecimal bytes
- "s":
    - for pointer-to-many and C pointers of u8, print as a C-string using zero-termination
    - for slices of u8, print the entire slice as a string without zero-termination
- "t":
    - for enums and tagged unions: prints the tag name
    - for error sets: prints the error name
- "b64": string as standard base64
- "e": floating point value in scientific notation
- "d": numeric value in decimal notation
- "b": integer value in binary notation
- "o": integer value in octal notation
- "c": integer as an ASCII character. Integer type must have 8 bits at max.
- "u": integer as an UTF-8 sequence. Integer type must have 21 bits at max.
- "B": bytes in SI units (decimal)
- "Bi": bytes in IEC units (binary)
- "?": optional value as either the unwrapped value, or `null`; may be followed by a format specifier for the underlying value.
- "!": error union value as either the unwrapped value, or the formatted error value; may be followed by a format specifier for the underlying value.
- "*": the address of the value instead of the value itself.
- "any": a value of any type using its default format.
- "f": delegates to the `format` method of the type, passing `*Writer` and expecting `Error!void` returned.
- "q": prints as a double-quote escaped string. Inside the double-quoted string, everything is passed through unmodified, except for the following transformations:
    - escaped: '\n', '\r', '\t', '\', '"'
    - hex-encoded: ASCII control characters, invalid UTF-8 sequences, non-ASCII line endings (U+0085, U+2028, U+2029), byte order marks (U+FEFF).
- "qf": delegates to the `format` method of the type, while double-quote escaping.

Literal curly braces can be escaped in the format string via doubling, e.g. "{{" or "}}".

```

Examples:

```Zig

print("Catch-0x{x:0>4}.", .{twenty_two});
print("{s:*^20}\n", .{"Hello!"});

```

```Bash

Catch-0x0016.
*******Hello!*******

```

