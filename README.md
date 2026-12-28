# Programming in Landmark

A Landmark program starts in `main`. Functions describe work, classes group data with methods, and enums describe the different forms a value can take. The examples below use the standard library to turn those language features into working programs.

- [Your first program](#your-first-program)
- [Bindings, types and control flow](#bindings-types-and-control-flow)
- [Functions and closures](#functions-and-closures)
- [Modules and imports](#modules-and-imports)
- [Enums and pattern matching](#enums-and-pattern-matching)
- [Optional values and errors](#optional-values-and-errors)
- [Classes and methods](#classes-and-methods)
- [Generics, bases and operators](#generics-bases-and-operators)
- [Arrays, slices and collections](#arrays-slices-and-collections)
- [Unicode strings](#unicode-strings)
- [Lifetimes and references](#lifetimes-and-references)
- [Compile-time evaluation](#compile-time-evaluation)
- [Tasks and shared state](#tasks-and-shared-state)
- [Files and networking](#files-and-networking)
- [Failure, cancellation and ownership](#failure-cancellation-and-ownership)
- [Calling C](#calling-c)
- [Writing tests](#writing-tests)

## Your first program

With `lmc` on your command path, create and run a small application.

```sh
lmc new hello
cd hello
lmc build --debug
./build/debug/hello
```

The program prints `Hello, Landmark!`. The package name in `config.json` gives the executable its name. The source of the program is `src/main.lmk`.

The generated `main` takes an `Environment` argument. A program that doesn't need its command-line arguments can use `fn main()`. Replace the contents of `src/main.lmk` with this program to see how Landmark represents text.

```landmark
fn main() {
    let text = "A🌊";
    let first = text.first().unwrap();
    let last = text.last().unwrap();
    let message = "{0} = {1}, {2} (valid: {3})";
    Console::printLine(message.format(__local, [text, first, last, text.isValidUtf8()]));
}
```

Build and run again. The output is

```text
A🌊 = 65, 127754 (valid: true)
```

`let` gives a value a name. The dot in `text.first()` calls a method on a value. The double colon in `Console::printLine` selects a function on a type. The two numbers are the Unicode code points for `A` and `🌊`.

The string is known to contain text, so both calls to `unwrap()` have a value to return. For input that might be empty, [handle the missing value](#optional-values-and-errors). The first argument to `format`, `__local`, tells Landmark where to allocate the new string. [Lifetimes and references](#lifetimes-and-references) explains how long that storage lives.

## Bindings, types and control flow

A binding declared with `let` cannot be reassigned. Use `let mut` for a binding that changes. Landmark infers a type from an initializer, or you can write it after the name.

```landmark
fn main() {
    let distances = [4, 0, 7, 3];
    let mut total: int = 0;
    let mut i = 0;
    while i < distances.size() {
        let km = distances[i];
        i += 1;
        if km == 0 {
            continue;
        }
        total += km;
    }
    if total >= 10 {
        Console::printLine("Long route");
    } else {
        Console::printLine("Short route");
    }
}
```

This prints `Long route`. The loop reads four entries and adds three of them. `continue` starts the next iteration, so the index advances before the test for zero. `break` leaves the loop immediately. Both `if` and `while` take a `boolean` condition.

| Type | Values and operations |
| --- | --- |
| `boolean` | `true`, `false`, negation with `!`, short-circuiting `&&` and `\|\|` |
| `int`, `uint` | Signed and unsigned 64-bit integers |
| `byte` | An unsigned integer from 0 through 255 |
| `int16`, `int32`, `int64`, `int128` | Signed integers of the stated widths, with corresponding `uint` forms |
| `float32`, `float64` | Floating-point values such as `2.5` |
| `string` | UTF-8 text in double quotes |

Use `as` for an explicit conversion. For example, `total as string` produces decimal text. Converting between integer types checks that the value fits. `int::min()` and `int::max()` give the endpoints of the signed integer range.

An explicitly typed declaration can omit its initializer. For example, `let mut count: int;` starts at zero and `let enabled: boolean;` starts at `false`.

`//` starts a line comment. A `/* … */` comment can span lines. Consecutive `///` lines or a `/** … */` block immediately above a declaration describe that declaration.

## Functions and closures

A function declares each parameter's type. The type after the closing parenthesis is the result. A function such as `main` that returns no value omits it.

```landmark
fn twice(value: int): int {
    return value * 2;
}

fn apply(value: int, transform: fn(int) => int): int {
    return transform(value);
}

fn main() {
    let distance = apply(6, twice);
    let extra = 3;
    let adjusted = apply(distance, fn(km: int): int {
        return km + extra;
    });
    Console::printLine(adjusted as string);
}
```

Both `twice` and the anonymous function fit `fn(int) => int`. The first call produces `12`. The second function captures `extra` from its surrounding scope, so the program prints `15`. A closure captures a snapshot of its bindings. A captured reference still points to the same underlying value.

A tuple groups values by position. `tuple(15, "km")` has type `tuple(int, string)`. For a binding named `reading`, `reading.$0` is the distance and `reading.$1` is the unit. A type alias such as `type Reading = tuple(int, string);` gives that combination a name.

## Modules and imports

A source file defines a namespace. Imports bring other namespaces into scope. In a package with two files, put the distance calculation in `src/route.lmk`.

```landmark
fn roundTrip(km: int): int {
    return km * 2;
}
```

Then call it from `src/main.lmk`.

```landmark
import "self:route";
import "std:parse/number";

fn main(env: mut Environment) {
    let args = env.arguments(__local);
    if args.size() < 2 {
        Console::printLine("Supply a distance in kilometres");
        return;
    }
    let km = parseInt(args[1]);
    if km.isSome() {
        Console::printLine("Round trip: {0} km".format(__local, [roundTrip(km.unwrap())]));
    } else {
        Console::printLine("Expected a whole number");
    }
}
```

After rebuilding with `lmc build --debug`, running `./build/debug/hello 12` prints `Round trip: 24 km`. The executable occupies `args[0]`, so the first user argument is `args[1]`.

`self:route` selects a module under this package's `src` directory. `std:parse/number` selects a standard library module. A relative import such as `import "./route";` starts in the importing file's directory.

The **prelude** supplies names available without an import. The default prelude includes `Option`, `Result`, `Array`, `List`, `Console`, `File` and `Task`. With `"prelude": "core"` in `config.json`, the automatic imports cover core types and operations. Other modules can still be imported explicitly.

## Enums and pattern matching

An enum describes alternatives. Each variant can carry different data. A `match` expression chooses an arm and produces a value.

```landmark
enum Journey {
    Walking(int),
    Train(string, int),
    Cancelled,
}

fn minutes(trip: Journey): int {
    return match trip {
        Walking(duration) => duration,
        Train(_, duration) => duration,
        Cancelled => 0,
    };
}

fn main() {
    let trip = Journey::Train("Blue line", 18);
    Console::printLine(minutes(trip) as string);
}
```

`Train` carries a line name and a duration. The pattern `Train(_, duration)` ignores the name and binds the second field. Each variant has an arm, and all three arms produce an `int`. The program prints `18`.

## Optional values and errors

`Option[T]` describes a value that may be absent. `Some(value)` carries a `T` and `None` represents absence. A zero-initialized option is `None`.

```landmark
import "std:parse/number";

fn describe(text: string): string {
    return match parseInt(text) {
        Some(km) => "{0} km".format(__local, [km]),
        None => "Unknown distance",
    };
}

fn main() {
    Console::printLine(describe("0"));
    Console::printLine(describe("nearby"));
}
```

The output distinguishes `0 km` from `Unknown distance`. When a default is meaningful, `parseInt(text).unwrapOr(0)` supplies one. `unwrap()` on `None` panics. `map` transforms a present value, and `andThen` chains an operation that returns another option.

### Raising and handling errors

Use `Result[T, E]` when a failure carries information. Its variants are `Okay(value)` and `Err(problem)`. A function can return a result explicitly, or it can `raise` a value that implements `RuntimeError`. The `try` expression turns a raised failure into a result.

```landmark
fn fare(stops: int): int {
    if stops < 0 {
        raise(Error::new("Stops cannot be negative", "INVALID_STOPS"));
    }
    return stops * 50;
}

fn main() {
    let result = try(fare(-1));
    let message = match result {
        Okay(amount) => "Fare: {0}".format(__local, [amount]),
        Err(problem) => problem.message(),
    };
    Console::printLine(message);
}
```

This prints `Stops cannot be negative`. An `Error` exposes `code()`, `message()` and `stackTrace()`. An unhandled failure propagates through the caller. `defer` registers an action that runs when the scope exits, including during error propagation. Multiple deferred actions run in reverse order.

A `panic` terminates the program. `try` handles raised errors. It cannot recover from a panic or a runtime trap.

## Classes and methods

A class groups fields and methods. A method that reads the receiver takes `this`. One that changes it takes `mut this` and needs a mutable receiver. A function without a receiver is called on the type.

```landmark
class Odometer {
    exclusive distance: int;

    public fn new(start: int): Self {
        return Self { distance: start };
    }

    public fn travel(mut this, km: int) {
        this.distance += km;
    }

    public fn reading(this): int {
        return this.distance;
    }
}

fn main() {
    let mut meter = Odometer::new(10);
    meter.travel(4);
    Console::printLine(meter.reading() as string);
}
```

`Self` stands for `Odometer` inside the class. The constructor builds a value with a field initializer. The caller can read the distance through `reading()`, which returns `14` after the trip.

| Declaration | Where it can be used |
| --- | --- |
| `public` | Wherever the declaring type or function is visible |
| `internal` | Within the declaring namespace |
| `exclusive` | Within the owning type and its implementations in the declaring namespace |
| `classified` | Within the owning type's methods, including extensions in other namespaces |

A `final` field can be initialized during construction and cannot be reassigned. An `impl Odometer { … }` block can add methods separately from the class declaration. For a `final class`, those additional methods must be in the declaring namespace.

## Generics, bases and operators

A type parameter stands for a concrete type chosen at the call site. For example, `fn identity[type T](value: T): T { return value; }` accepts both `identity[int](7)` and `identity[string]("train")`. The type can also be inferred from the argument.

A `base` declares a contract. `impl … for …` supplies the methods that satisfy it. The following base gives `+` a meaning for a distance and an integer.

```landmark
base Increment {
    #operator("+")
    public fn plus(this, amount: int): Self;
}

class Distance {
    public km: int;
}

impl Increment for Distance {
    fn plus(this, amount: int): Self {
        return Distance { km: this.km + amount };
    }
}

impl Into[string] for Distance {
    fn into(this): string {
        return "{0} km".format(__local, [this.km]);
    }
}

fn main() {
    let start = Distance { km: 10 };
    let finish = start + 4;
    Console::printLine("Arrival at {0}".format(__local, [finish]));
}
```

The program prints `Arrival at 14 km`. The `plus` implementation inherits `#operator("+")` from the matching base method. The attribute appears once. An unrelated overload with the same name does not inherit it. The `Into[string]` implementation supplies `finish as string`, which `format` uses for the argument.

A constraint such as `[type T == Ord]` requires a type that implements `Ord`. The exclusion `[type T != ReferenceType]` rules out implementations of that base.

| Expression | Contract or attribute |
| --- | --- |
| `-value` | `Negatable.negate` with `#operator("-")` |
| `a + b`, `a - b`, `a * b`, `a / b`, `a % b` | `Evaluatable[T]` declares `add`, `subtract`, `multiply`, `divide` and `remainder` |
| `a < b`, `a > b`, `a == b` | `Comparable` declares `lesser`, `greater` and `equals` |
| `a += b` and related assignments | `Assignable[T]` declares methods with a mutable receiver |
| `a[key]`, `a[key] = value` | `IndexedCollection[K, V]` declares `get` and `set` with `#operator("[]")` and `#operator("[]=")` |
| `value as T` | `Into[T].into` with `#operator("as")` |

## Arrays, slices and collections

An `Array[T]` has a fixed size and zero-based indices. An array literal contains elements of one type. `Array[int]::ofSize(__local, 4)` creates four zeroes. Copying an array shares its storage.

A `Slice[T]` gives a view of a range. The start index is inclusive and the end index is exclusive.

```landmark
fn main() {
    let stops = [3, 5, 7, 9];
    let mut middle = stops.slice(1, 3);
    middle[0] = 6;
    Console::printLine("{0} stops, second stop {1}".format(__local, [stops.size(), stops[1]]));
}
```

The program prints `4 stops, second stop 6`. The binding `stops` still refers to the same array. The write through `middle` changed one element in that shared storage. Access outside an array or slice's bounds traps.

A `List[T]` grows as you add elements. `let mut names: List[string];` starts empty. `names.add("Central")` appends a name, and `names.pop()` removes the last one as an `Option[string]`. A view from `names.view()` keeps the original storage if the list grows into a larger allocation. `names.toArray(ctx)` takes a snapshot.

### Transforming a sequence

```landmark
import "std:collection/stream";

fn main() {
    let legs = [3, 0, 5, 7];
    let returns = legs.stream(__local).filter(fn(km: int): boolean {
        return km > 0;
    }).map(fn(km: int): int {
        return km * 2;
    });
    let total = returns.fold(0, fn(sum: int, km: int): int {
        return sum + km;
    });
    Console::printLine(total as string);
}
```

`filter` skips the zero and `map` doubles each remaining distance. Both are lazy. `fold` pulls the results and adds them to an initial value of zero, producing `30`. Copies of a stream share its current position.

### Looking up values by key

```landmark
import "std:collection/dictionary";

fn main() {
    let mut minutes = HashMap[string, int]::new(__local);
    minutes.insert("Central", 12);
    minutes.insert("Market", 8);
    let time = minutes.get("Market").unwrapOr(0);
    Console::printLine("{0} minutes".format(__local, [time]));
}
```

`get` returns an option. `insert` returns the previous value when it replaces an entry, and `remove` returns the value it took out. Copies of the map share one table.

| Import | Collection | Operation |
| --- | --- | --- |
| `std:collection/dictionary` | `HashSet[T]` | Keep distinct values and test membership |
| `std:collection/ordered` | `BTreeMap[K, V]`, `BTreeSet[K]` | Traverse sorted keys or find the first key at or above a bound with `lowerBound` |
| `std:collection/deque` | `VecDeque[T]` | Push and pop at either end |

## Unicode strings

The string `"A🌊"` has two Unicode scalar values and five UTF-8 bytes. `length()` counts scalars and `byteLength()` counts bytes. A visible character can contain multiple scalars, for example a letter followed by a combining accent.

```landmark
fn main() {
    let text = "A🌊";
    let mut cursor = text.cursor();
    let mut point = cursor.next();
    while point.isSome() {
        Console::printLine(point.unwrap() as string);
        point = cursor.next();
    }
    let view = text.view().unwrap();
    let wave = view.slice(1, 5).unwrap();
    Console::printLine(wave.toString(__local));
}
```

The cursor produces `65`, then `127754`, then `None`. The final line prints `🌊`. Byte offsets 1 and 5 are both scalar boundaries. `view.slice(1, 3)` returns `None` because byte 3 lies inside the wave's encoding.

| Operation | Units and result |
| --- | --- |
| `cursor()`, `cursor(ctx)` | Borrow the current text or take a snapshot in `ctx`. Each `next()` returns an `Option[int]`. |
| `forEach`, `codePoints(ctx)` | Visit scalar values or collect them in an `Array[int]`. |
| `forEachByte`, `bytes(ctx)` | Visit encoded bytes or collect them in an `Array[byte]`. |
| `first()`, `last()`, `codePointAt(i)` | Return an optional scalar. A missing position yields `None`. |
| `indexOf(pattern)`, `slice(ctx, start, end)` | Search by scalar position or copy a range with clipped bounds. A failed search returns `-1`. |
| `view()`, `copyBytes(ctx, start, end)` | Validate and borrow a `StringView`, or copy a byte range that may split a scalar. |

`string::fromUtf8(ctx, bytes)` returns `None` for malformed UTF-8. A decoding cursor substitutes U+FFFD and records the error in `hasErrors()`. On a mutable string, `correct()` rewrites malformed sequences with replacement characters.

### Formatting and splitting text

```landmark
fn main() {
    let stops = "Hill,Market,Central".split(__local, ",");
    let route = " → ".join(__local, stops);
    let summary = "{0} ({1} stops)".format(__local, [route, stops.size()]);
    Console::printLine(summary);
}
```

This prints `Hill → Market → Central (3 stops)`. `split` preserves empty fields. `replace` changes the first occurrence of a pattern and `replaceAll` changes every non-overlapping occurrence.

`format` numbers arguments from zero. `"{1} {0} {1}".format(__local, [42, "hello"])` produces `"hello 42 hello"`. Double braces `{{` and `}}` produce literal braces. Missing or malformed placeholders stay in the text.

A mixed argument list passed directly to `format` or `string::formatArgs` converts each element to a string once, in source order. A user type participates through [`Into[string]`](#generics-bases-and-operators). `string::formatArgs(__local, [42, true, "ready"])` saves the converted values for reuse in multiple templates.

## Lifetimes and references

A `Context` identifies an arena that owns storage. Functions that allocate take a context so the caller can choose the lifetime of the result. For example, in `copy(ctx, 42)`, `ctx` selects the arena that owns the integer.

| Context | Storage lifetime |
| --- | --- |
| `__local` | The current function's local arena |
| `__object` | The receiver's arena, available inside an instance method |
| `__static` | The lifetime of the program |
| `lifetime trip;` | A named arena introduced in the current scope. Pass `trip` wherever a `Context` is expected. |

Landmark reference-counts whole arenas. Leaving a scope releases its claim on an arena. A returned value, another arena or an unfinished task can keep the storage alive. A small reference can therefore retain the other allocations in the same arena.

```landmark
fn advance(km: Ref[int]) {
    let before = km.deref().unwrap();
    km.set(before + 1);
}

fn main() {
    let mut distance = 9;
    advance(ref distance);
    lifetime trip;
    let saved = copy(trip, distance);
    advance(saved);
    Console::printLine("{0} and {1}".format(__local, [distance, saved.deref().unwrap()]));
    delete(saved);
}
```

The program prints `10 and 11`. `ref distance` borrows the original binding, so the first call changes `distance`. `copy(trip, distance)` creates a separate owned box. The second call changes only the box.

A `Ref[T]` has the C representation `T*`. A default `Ref[T]` holds a zero address. `isNull()` checks that address, and `isValid()` checks whether it still points to live managed storage. `deref()` returns an `Option[T]` for a copyable pointee. Both an empty reference and a deleted allocation produce `None`. Ordinary optional values use [`Option[T]`](#optional-values-and-errors).

`move(ctx, box)` transfers an unlocked owned value to a new arena and returns a new reference. `delete(box)` releases an owned value. Both invalidate aliases to the old allocation. Borrowed references cannot be moved or deleted.

### Resource ownership

A type can implement `Droppable` to release a resource when its owning binding leaves scope. Landmark calls `drop(this)` once for that owner. Returning a named owner or moving it into a new binding transfers the cleanup obligation. Deferred actions and automatic cleanup run in reverse registration order.

Shared arrays hold copyable elements. The `std:collection/owned` module provides `OwnedDeque[T]`, `OwnedHashMap[K, V]` and `OwnedBTreeMap[K, V]` for uniquely owned boxes. Inserting a box transfers ownership to the collection. Removing one transfers it back. Replacing a map entry returns the displaced box. The collection releases the entries it still owns when cleared or dropped.

## Compile-time evaluation

`comptime(expression)` evaluates an expression during compilation. A `comptime fn` runs at compile time. A parameter marked `comptime` requires a known argument, even when the other arguments arrive at runtime.

```landmark
comptime fn minutes(hours: int): int {
    return hours * 60;
}

fn blocks(comptime size: int, duration: int): int {
    if comptime(size <= 0) {
        panic("Block size must be positive");
    }
    return duration / size;
}

fn main() {
    let hour = comptime(minutes(1));
    Console::printLine(blocks(15, hour) as string);
}
```

Landmark evaluates `minutes(1)` and selects the branch for a block size of `15`. The program prints `4`. A `comptime { … }` block can run a sequence of statements, including loops. A `comptime let mut` binding can change during that evaluation.

Compile-time code follows Landmark's type, visibility, and mutation rules. It can compute values from known inputs. It cannot wait on tasks, perform host I/O, call unsafe foreign functions or pass a live compile-time pointer into a running program.

## Tasks and shared state

A `Task[T]` represents an operation that can produce a `T`. An ordinary function can return a task, and any calling function can use `await`. There is no `async` modifier. Waiting suspends the current task while other work on the event loop can run.

```landmark
fn arrival(ctx: Context, minutes: int): Task[string] {
    return spawn(
        ctx,
        fn(): string {
            await sleep(__local, 10);
            return "Due in {0} minutes".format(__local, [minutes]);
        }
    );
}

fn main() {
    let announcement = arrival(__local, 5);
    Console::printLine("Checking arrivals");
    Console::printLine(await announcement);
}
```

`spawn` schedules the closure and returns a handle. `sleep` takes a delay in milliseconds and returns a `Task[Unit]`. `Unit` means the operation completes without a payload. The program prints `Checking arrivals` followed by `Due in 5 minutes`.

Copies of a task observe the same operation. Awaiting a completed task again reads its result without restarting the work. `task.then(ctx, transform)` creates a task that transforms a successful result. `task.catch(ctx, handler)` can supply a replacement after a failure.

### Completing a task from a callback

When a callback decides when a value is ready, give it a `TaskCompleter[T]`. Consumers receive the `Task[T]` from `task()`.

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

Creating a completer schedules no work. The first call to `complete(value)`, `completeError(error)` or `cancel()` returns `true` and wakes all waiters. Later attempts return `false`. Copies share this decision. A `TaskCompleter[Unit]` accepts `complete()` without an argument.

The producer and consumers share one event loop. Every await receives a copy of the result. A resource with a destructor can be shared through a `Ref[T]`. If the loop runs out of work while a consumer is still waiting for a result, the program reports unfinished work.

### Channels and locks

A channel passes values between tasks. Its capacity limits the number of unread messages.

```landmark
import "std:async/channel";

fn main() {
    let stops = Channel[string]::new(__local, 1);
    let producer = spawn(
        __local,
        fn() {
            defer stops.close();
            stops.send("Hill");
            stops.send("Market");
        }
    );
    let mut item = stops.receive();
    while item.isSome() {
        Console::printLine(item.unwrap());
        item = stops.receive();
    }
    await producer;
}
```

The second send waits until the first message leaves the single slot. Closing the channel wakes waiting tasks and leaves queued messages available. After the last message, `receive()` returns `None`. `trySend` and `tryReceive` return immediately if the operation cannot proceed.

`Mutex::new(ctx)` provides `withLock` for exclusive access to shared state. Import `std:async/sync` for `RwLock`, which admits several `withRead` callbacks together or one `withWrite` callback alone. These callbacks keep their access across `await` and release it on return, failure or cancellation.

`TaskGroup[T]::new(ctx, limit)` bounds the number of active jobs. `all(ctx)` collects their results in submission order. `race(ctx)` selects the first completion and cancels the other jobs. For CPU work, `parallel(ctx, work, input)` runs a named, isolated calculation on a worker. Workers exchange scalar values or synchronized handles such as `AtomicInt` and `IntChannel`.

## Files and networking

File and socket operations return tasks. A `Reader` returns up to the requested number of bytes. An empty stream read means end of file. A `Writer` reports the number of bytes it accepted. A chunk may end inside a UTF-8 sequence, so byte counts and character counts can differ.

### TCP

This program runs a client and a server on the same machine. Port zero lets the operating system choose a free port.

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
    let server = spawn(__local, fn() {
        echoOnce(listener);
    });
    let client = await TcpConnection::connect(__local, "127.0.0.1", listener.localPort());
    defer client.close();
    await client.write(__local, "x");
    Console::printLine(await client.read(__local, 1));
    await server;
}
```

The client sends one byte and prints the echoed `x`. Each accepted connection has a separate stream. Copies of a connection share its handle, so closing one copy closes them all. Closing the listener leaves accepted connections usable.

TCP preserves byte order. A single write can arrive across several reads. A read and a write may overlap. A second pending read on a stream or a second pending accept on a listener fails with `EBUSY`. `await connection.shutdown(ctx)` finishes the writable side while leaving the readable side open.

### Files

The following function opens a file and returns its first chunk. The [error handling example](#failure-cancellation-and-ownership) below calls it. Both functions belong in the same program.

```landmark
fn firstChunk(ctx: Context, path: string): Task[string] {
    return spawn(
        ctx,
        fn(): string {
            let file = await File::open(__local, path);
            defer await file.close(__local);
            return await file.read(__local, 4096);
        }
    );
}
```

`defer await` waits for the file to close when the closure exits, even if reading fails. Operations on one file object run in sequence.

| Operation | Effect |
| --- | --- |
| `File::open(ctx, path)` | Open an existing file for reading |
| `File::openReadWrite(ctx, path)` | Open an existing file for reading and writing |
| `File::create(ctx, path)` | Create a file or truncate an existing one |
| `File::append(ctx, path)` | Open or create a file for appending |
| `readAt`, `writeAt` | Use a byte offset. Append mode rejects positioned writes. |
| `sync(ctx)`, `close(ctx)` | Flush changes to the filesystem or release the descriptor |

`FileSystem` provides metadata, directory listing, copying, renaming and removal. `watch(ctx, path)` returns one change event. `poll(ctx, path, interval)` waits for a metadata change, checking at a positive interval in milliseconds.

### Other I/O operations

- `UdpSocket` sends and receives datagrams. Each received `Datagram` contains the sender address, port, data and truncation flag. An empty datagram is a valid message.
- `Dns` resolves hostnames and performs reverse lookups. `PipeListener` and `PipeConnection` provide local streams.
- `Console::read`, `Console::write` and `Console::writeError` operate on the standard streams. `Terminal` controls interactive input and restores normal mode on close. `Signal` waits for one operating system signal.
- `Environment::variable(ctx, name)` returns `None` for a missing variable and `Some("")` for an empty one. `setVariable(name, value)` and `unsetVariable(name)` change the current process environment.
- Import `std:io/path` for `Path::parse(text)`. Its `join`, `parent`, `fileName` and `extension` methods work on path spelling without accessing the filesystem.
- Import `std:io/process` for `Process::run(ctx, program, args)`. It returns a task with the exit status and up to 8 MiB each of stdout and stderr. `Process::start(ctx, program, args)` returns a child with separate `stdin()`, `stdout()` and `stderr()` streams. Closing stdin delivers EOF. Both output streams need draining while the child runs, since a full pipe can block the child before it exits.

## Failure, cancellation and ownership

An ordinary `await` propagates a task's failure or cancellation. To handle all three outcomes explicitly, await `task.outcome(ctx)` and match the result.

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

Add this entry point alongside `inspect` and [`firstChunk`](#files).

```landmark
fn main() {
    Console::printLine(inspect(__local, "input.txt"));
}
```

If `input.txt` contains `text`, the program prints `text`. If the file is missing, it prints the error code. The `Cancelled` arm handles cancellation separately from failure.

`task.cancel()` requests cooperative cancellation. A request can arrive after a write has already changed a file. Awaiting `task.outcome(ctx)` observes the result after cleanup. Cancelling a task that is waiting on another task interrupts the waiter and leaves the underlying operation running.

`task.timeout(ctx, 500)` gives the operation 500 milliseconds. If the timer wins, it requests cancellation, waits for cleanup and raises `ETIMEDOUT`. To cancel several tasks together, create a `CancellationSource::new(ctx)`, bind each task with `task.withCancellation(source.token())` and call `source.cancel()`.

## Calling C

A C function has a top-level `unsafe foreign fn` declaration. Calls belong inside an `unsafe` block or an `unsafe fn`. The following program in `src/main.lmk` calls the C library's `strlen` on a string literal.

```landmark
#header("string.h")
#symbol("strlen")
#cSize("return")
unsafe foreign fn cLength(text: string): uint;

fn main() {
    unsafe {
        let bytes = cLength("A🌊");
        Console::printLine(bytes as string);
    }
}
```

`#header` names the C header, `#symbol` gives the C function name, and `#cSize("return")` maps the `uint` result to C's `size_t`. The program prints `5` because `strlen` counts bytes before the terminating zero.

The string argument is a temporary NUL-terminated copy valid only for the call. Embedded NULs trap. An `Array[byte]` argument passes a pointer and a length, so it can carry embedded zeroes. A scalar `Ref[T]` argument passes a `T*` and an empty reference passes `NULL`.

Unsafe code is responsible for native ownership, pointer validity, synchronization and release. C code must leave borrowed Landmark storage under Landmark's control. Each native resource uses the release operation specified by its C API. A nested closure needs its own unsafe scope to call a foreign function.

## Writing tests

A `#test` function takes no arguments and returns no value. It can call ordinary functions, use `await` and check a condition with `expect`. This example uses the [`roundTrip` function](#modules-and-imports) in `src/route.lmk`.

```landmark
import "self:route";
import "std:test";

#test
fn roundTripIncludesTheReturnLeg() {
    expect(roundTrip(12) == 24, "The return leg adds another 12 km");
}

#test
fn zeroDistance() {
    expect(roundTrip(0) == 0, "A zero-length trip has no return distance");
}
```

Save the test file as `tests/route_test.lmk`. Running `lmc test` from the package directory reports `2 tests passed`. A failed expectation raises an error, and the test runner reports the failing case and continues with the remaining cases.
