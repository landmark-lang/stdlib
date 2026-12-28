
# Landmark standard library

The default hosted prelude in [std.lmk](std.lmk) extends [core.lmk](core.lmk). Set `"prelude": "core"` in `config.json` to import only the core modules automatically. See [Standard library foundations](FOUNDATIONS.md) for numeric operations, collections, parsers, cryptography, host services, tests and the remaining implementation sequence.

## Building and testing packages

Run `lmc fmt` to format package sources and tests, then `lmc test --sanitize` to run the [package tests](../compiler/docs/native-build.md#run-package-tests). Use `lmc fmt --check` in automation. The standard library itself can be formatted with `lmc fmt std` from the SDK root.

See [owned collections](FOUNDATIONS.md#owning-resources-in-a-collection) for transferring resource boxes, [coordinating tasks](FOUNDATIONS.md#coordinating-tasks) for shared access across waits, and [paths and child processes](FOUNDATIONS.md#paths-and-child-processes) for bounded capture or [streaming child I/O](FOUNDATIONS.md#streaming-subprocess-output).

## Writing API documentation

Place Markdown in consecutive `///` lines or a `/** … */` block immediately above the declaration and any attributes. Add `@param name description` and `@returns description` for signature help. Keep implementation notes in ordinary comments. See [Environment](lmk/env.lmk) for examples.

Document each overload where it is declared. Mention units, bounds, failure behavior and whether the caller receives a copy or a shared view when these affect how to use the API. The language server's SDK test checks that public declarations have documentation in the editor index.

## Unicode strings

Landmark strings store UTF-8. The default iterator and `forEach` produce integer Unicode scalar values. Combining marks count separately. For example, `"A🌊"` contains two scalars and five bytes. Use `bytes(ctx)` for a byte array or `forEachByte` for a byte callback.

```landmark
fn main() {
    let text = "A🌊";
    let mut cursor = text.cursor();
    let first = cursor.next().unwrap();
    let wave = cursor.next().unwrap();
    let args = string::formatArgs(__local, [text, first, wave, true]);
    Console::printLine("{0} = {1}, {2} (valid: {3})".format(__local, args));
}
```

- `cursor()` borrows the current bytes. `cursor(ctx)` snapshots the bytes and decodes one scalar at a time. `next()` returns `Option[int]`. The lower-level `read()` returns -1 at EOF. Both advance the same cursor. `iter()` materializes a bidirectional snapshot. `codePoints(ctx)` returns an `Array[int]`.
- `view()` validates UTF-8 once and returns an optional borrowed `StringView`. Slice a view by byte offsets at scalar boundaries. [Borrowed text](FOUNDATIONS.md#working-with-borrowed-text) covers lifetimes and copying.
- `first()`, `last()` and `codePointAt(index)` return `None` when there is no scalar at that position. `length()`, `indexOf(pattern)` and `slice(ctx, start, end)` count scalars from zero. The end is exclusive, bounds are clipped, and a missing search result is -1.
- `isEmpty()`, `contains(pattern)`, `startsWith(prefix)` and `endsWith(suffix)` use exact comparisons. No case folding or Unicode normalization is performed.
- `replace(ctx, needle, replacement)` changes the first occurrence. `replaceAll` changes non-overlapping occurrences. An empty needle leaves the string unchanged. `split(ctx, separator)` keeps empty fields and treats an empty separator as no split. Use `separator.join(ctx, fields)` to combine fields.
- Decoding substitutes U+FFFD for a malformed UTF-8 prefix. `correct()` rewrites a mutable string with the repaired encoding. Keep incomplete byte sequences across I/O reads until the message is complete.

### Formatting values

Use `format` for messages with a known structure, such as `"{0} at byte {1}".format(__local, [reason, offset])`. Use `join` for a sequence of fields with a common separator and `StringBuilder` for fragments produced incrementally while parsing or decoding.

`"{1} {0} {1}".format(__local, [42, "hello"])` produces `"hello 42 hello"`. Indexes are zero-based. Double braces `{{` and `}}` escape literal braces. Missing or malformed indexes remain in the template, and braces in argument values are never interpreted again.

A mixed array literal passed to `format` or `string::formatArgs` uses the compiler's `#stringify` method attribute. Each element is evaluated once in source order and converted with `as string` before constructing the array. Built-in conversions cover strings, numbers and booleans. Implement `Into[string]` for user types. A value without a conversion produces a compile error. Existing homogeneous arrays also work directly. To save mixed arguments for multiple calls, use `string::formatArgs(ctx, [...])`. Ordinary array literals remain homogeneous.

## Completing a task from a callback

Use `TaskCompleter[T]::new(ctx)` when another part of your program decides when a value is ready. Keep the completer in the callback and give callers the ordinary `Task[T]` returned by `task()`. Creating a completer allocates the result in `ctx` and schedules no work. `Completer[T]` is a shorter spelling.

```landmark
fn main() {
    let answer = TaskCompleter[int]::new(__local);
    let task = answer.task();
    let producer = spawn(__local, fn() {
        answer.complete(42);
    });
    Console::printLine((await task) as string);
    await producer;
}
```

The first call to `complete(value)`, `completeError(error)` or `cancel()` returns `true` and wakes all waiters. Later attempts return `false`. Copies of the completer share this decision. Use `isCompleted()` to check for any terminal state. For a signal without a payload, call `complete()` on a `TaskCompleter[Unit]`.

Pass any `RuntimeError` to `completeError`. The producer continues, and consumers can use `try(await task)`, `task.catch(ctx, handler)` or `await task.outcome(ctx)`. Cancelling the shared task directly, through a token or through a timeout also settles the completer. Cancelling a separate task that is waiting on it only interrupts that waiter.

Complete on the event loop that created the task. Each await receives a copy of the result, so use `Ref[T]` for values that implement `Droppable`. An unobserved completer can be discarded. If a waiter is still waiting when the event loop drains, the runtime reports unfinished work.

## Task-based I/O in Landmark

The standard library imports these classes automatically. Creating an operation schedules a task on the current loop. Use `await` to suspend the caller. Use `await operation.outcome(__local)` when the caller should handle a failure or cancellation itself.

### TCP

```landmark
fn echoOnce(listener: TcpListener) {
    let connection = await listener.accept(__local);
    defer connection.close();
    let data = await connection.read(__local, 4096);
    if data != "" {
        await connection.write(__local, data);
    }
}

fn main() {
    let listener = await TcpListener::listen(__local, "127.0.0.1", 0, 16);
    defer listener.close();
    let server = spawn(__local, fn() { echoOnce(listener); });
    let client = await TcpConnection::connect(__local, "127.0.0.1", listener.localPort());
    defer client.close();
    await client.write(__local, "x");
    Console::printLine(await client.read(__local, 1));
    await server;
}
```

Each accepted connection has its own stream. Copies of a connection share one handle, so closing any copy closes it for all copies. Closing a listener leaves accepted connections usable. Port zero requests an available local port. Use a numeric IPv4 or IPv6 address or resolve a hostname first.

A stream read returns up to the requested number of bytes. An empty result means EOF. Reads can split writes and UTF-8 sequences. Frame application messages explicitly. Only one read or accept can be pending on a given handle. A second request fails with `EBUSY`. A read and a write may overlap. Await `shutdown(ctx)` to finish the writable side before closing. Socket and pipe `close()` initiate an idempotent close on the owner loop.

### Files

```landmark
fn firstChunk(ctx: Context, path: string): Task[string] {
    return spawn(ctx, fn(): string {
        let file = await File::open(__local, path);
        defer await file.close(__local);
        return await file.read(__local, 4096);
    });
}
```

`File::open` reads an existing file. `openReadWrite` updates an existing file. `create` creates or truncates a file and `append` creates or appends. File operations serialize per object. `readAt` and `writeAt` use byte offsets. Append mode rejects positioned writes. The write task handles short writes. Await `sync(ctx)` for a filesystem flush and `close(ctx)` to wait for descriptor release.

`FileSystem` supports metadata, directory listing, directory creation and removal, copying, renaming and unlinking. `watch(ctx, path)` returns one native change event. `poll(ctx, path, interval)` waits for a metadata change using a positive interval in milliseconds. Schedule another task for the next event.

### Other primitives

| Object | Operations |
| --- | --- |
| `UdpSocket` | Bind, send to an address, connect to a peer, send, receive and close. Each `Datagram` retains the sender address, port, data and truncation flag. Empty datagrams are valid. |
| `PipeListener`, `PipeConnection` | Listen, accept and connect using a local pipe name. Connections support read, write, shutdown and close. |
| `Dns` | Resolve one address, resolve all addresses or perform a reverse lookup. |
| `Console` | Read standard input and write standard output or error. The original synchronous printing methods remain available. |
| `Terminal` | Open interactive input exclusively, toggle raw mode, read and close. Close restores normal mode. |
| `Signal` | Wait for one OS signal by number. Cancel the task to unsubscribe. |

## Failure, cancellation and ownership

```landmark
fn inspect(ctx: Context, path: string): string {
    let outcome = await firstChunk(ctx, path).outcome(ctx);
    return match outcome {
        Completed(data) => data,
        Cancelled => "cancelled",
        Failed(err) => err.code(),
    };
}
```

A plain wait propagates failure or cancellation through the caller's defers. Cancelling a waiter leaves the operation running. Retain and cancel the operation handle itself when you own it. A cancellation request is cooperative. A submitted write or worker operation may have effects and can take time to finish. Wait for its outcome before assuming native work has stopped.

The runtime copies returned values to application storage and releases temporary request buffers after completion. Task results remain available while their owning lifetime is retained. Close resources promptly, including when leaving a scope through cancellation.
