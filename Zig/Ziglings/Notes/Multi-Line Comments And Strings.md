You can't have multi-line code in Zig, because the compiler doesn't parse context while compiling, so mutli-line comments look like this:

```Zig

// comment 
// new line

```

As for multi-line strings, you'll also use double slashes:

```Zig

const something = 
	\\First Line
	\\Second Line
	\\Notice that the slashes and words aren't
	\\Separated by a space
	\\And notice the place of the semicolon
;

```
