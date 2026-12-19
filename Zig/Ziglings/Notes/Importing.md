In Zig, you'd use the keyword `import("foo")` alongside the symbol `@`:

```Zig

const std = @import("std")

```

For you info, they must be `const` because they are used/evaluated at compile time.

And imports are simply structs, so are their elements, until the lowest thing being public functions, you can assign functions to variables makig aliases:

```Zig

const std = @import("std");

const print = std.debug.print;

```