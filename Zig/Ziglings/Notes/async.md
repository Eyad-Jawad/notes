Zig 0.16 replaced them with a unified I/O interface: std.Io.
This interface uses a VTable pattern - a struct of function pointers -
to abstract over different concurrency backends:

* Threaded  - thread-pool based I/O
* Evented   - chooses the best event-loop backend for your OS:
  * Uring    on Linux (io_uring)
  * Kqueue   on BSD/macOS
  * Dispatch on macOS (Grand Central Dispatch)

This is how to use it in main:

```Zig

pub fn main(init: std.process.Init) !void {
    const io = init.io;
    // ... use io ...
}

```

This is how to do it:

```Zig

var future = io.async(someFunction, .{ arg1, arg2 });
const result = future.await(io);

 IMPORTANT: Every Future MUST be either .await()ed or .cancel()ed. Failing to do so leaks resources! A safe pattern is:

     var future = io.async(myFn, .{});
     defer _ = future.cancel(io);  // safety net
     // ... later, if we want the result:
     const result = future.await(io);
     // (await after cancel is fine - it just returns the result)

```

Both `.await()` and `.cancel()` block until the task finishes and return the result. The difference is that `.cancel()` also requests the task to stop at its next cancellation point. Calling either one more than once is safe - subsequent calls just return a copy of the result.

There's also `group`, which calls a group of async functions that have a return type of `error{Canceled}!void`:

```Zig

//A Group is an unordered set of tasks that can
// only be awaited or canceled as a whole:

var group: std.Io.Group = .init;
group.async(io, myTask, .{arg1});
group.async(io, myTask, .{arg2});
try group.await(io);  // blocks until ALL tasks finish

```

`group.cancel()` requests cancellation on ALL members, then blocks until they all finish.

```Zig

 A "cancellation point" is any Io function that can return
 error.Canceled - most commonly io.sleep():

 fn myTask(io: std.Io) u32 {
	 io.sleep(...) catch |err| switch (err) {
		 error.Canceled => return 0,  // error handle
	 };
	 return 42;
 }

```

`io.async(func, args)` starts the task immediately, `future.await(io)` blocks to get the result, or just gets the result if the task was executed, `future.cancel(io)` does the same as `await`, but it cancels at the next cancelation point instead of going through with the function, or just returns the result if it's already finished (check out exercise 89).

You could also introduce a race case where you'd act on the first things to return a value:

```Zig

 const Race = std.Io.Select(union(enum) {
	 fast: u32,
	 slow: u32,
 });

 var buffer: [2]Race.Union = undefined;
 var sel = Race.init(io, &buffer);

 sel.async(.fast, fastFn, .{io});
 sel.async(.slow, slowFn, .{io});

 const winner = try sel.await();  // returns first completed
 switch (winner) {
	 .fast => |val| ...,
	 .slow => |val| ...,
 }
 sel.cancelDiscard();  // cancel remaining, discard results

```

You could cancel each one individually afterwards, or just cancel them all if you don't need the result.

You can lock data inside tasks to prevent race conditions:

```Zig

 var mutex: std.Io.Mutex = .init;

 // In a task:
 try mutex.lock(io);       // blocks until lock is acquired
 defer mutex.unlock(io);
 // ... critical section: safe to modify shared data ...

```

`mutex.lock()` is a cancellation point, it can return an error, there's `tryLock()` which returns immediately

```Zig

 Tasks often need to communicate! Io provides Queue for this -
 a bounded, thread-safe channel for passing data between tasks:

     var backing: [16]u32 = undefined;
     var queue: std.Io.Queue(u32) = .init(&backing);

     // Producer task:
     try queue.putOne(io, value);    // blocks if queue is full

     // Consumer task:
     const val = try queue.getOne(io);  // blocks if queue is empty

 When the producer is done, it calls queue.close(io) to signal
 that no more data is coming. After that, getOne() will return
 error.Closed once the queue is drained.
  
```

A better variant than `io.async()`, they say, is `io.concurrent()`:

```

   io.async():
     * The function MAY run on a separate unit of concurrency,
       or it may run immediately on the caller (synchronously).
     * Never fails - if no concurrency is available, it just
       runs the function right away.
     * More portable, works with all Io backends.

   io.concurrent():
     * GUARANTEES a separate unit of concurrency.
     * Can fail with error.ConcurrencyUnavailable if resources
       are exhausted or the backend doesn't support it.
     * Use when you NEED the task to run independently of the
       caller.

```

This is how to handle its error:

```Zig

var future = try io.concurrent(myFn, .{args});
defer _ = future.cancel(io);
const result = future.await(io);

```

Sometimes, you don't want a function to cancel at all, for it is too critical, or even a block of code, so you do:

```Zig

     const old = io.swapCancelProtection(.blocked);
     defer _ = io.swapCancelProtection(old);

     // In this block, NO Io function will return error.Canceled.
     // The cancel request is held until protection is restored.

 There are two states:
   .unblocked - normal: cancellation points can fire (default)
   .blocked   - protected: error.Canceled is never returned

 There's also io.checkCancel() - a pure cancellation point
 that does nothing except return error.Canceled if a cancel
 request is pending. Useful in long CPU-bound loops.

 And io.recancel() - re-arms a consumed cancel request so
 the NEXT cancellation point will fire again.

 Fix this program so the critical section completes even
 when the task is canceled.
 
```


Things that weren't covered:

```

Condition  - wait for a condition to become true
RwLock     - multiple readers OR one writer
Semaphore  - limit concurrent access to a resource
Futex      - low-level wait/wake on a memory address
Batch      - submit multiple I/O operations at once

```