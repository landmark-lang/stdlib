# Programming in Landmark

A Landmark program starts in `main`. Functions describe work, classes group data with methods, and enums describe the different forms a value can take. The examples below use the standard library to turn those language features into working programs.

- [Your first program](#your-first-program)
- [Bindings, types and control flow](#bindings-types-and-control-flow)
- [Functions and closures](#functions-and-closures)
- [Modules and imports](#modules-and-imports)
  - [Installing packages](#installing-packages)
- [Enums and pattern matching](#enums-and-pattern-matching)
- [Optional values and errors](#optional-values-and-errors)
  - [Raising and handling errors](#raising-and-handling-errors)
- [Classes and methods](#classes-and-methods)
- [Generics, bases and operators](#generics-bases-and-operators)
- [Arrays, slices and collections](#arrays-slices-and-collections)
  - [Using a stack](#using-a-stack)
  - [Transforming a sequence](#transforming-a-sequence)
  - [Collecting a sequence](#collecting-a-sequence)
  - [Looking up values by key](#looking-up-values-by-key)
  - [Traversing a graph](#traversing-a-graph)
- [Arbitrary-precision numbers](#arbitrary-precision-numbers)
- [SIMD vectors](#simd-vectors)
- [Unicode strings](#unicode-strings)
  - [Formatting and splitting text](#formatting-and-splitting-text)
- [Parsing numbers and documents](#parsing-numbers-and-documents)
  - [Reading JSON](#reading-json)
  - [Reading XML and HTML](#reading-xml-and-html)
- [Regular expressions](#regular-expressions)
- [Lifetimes and references](#lifetimes-and-references)
  - [Resource ownership](#resource-ownership)
- [Compile-time evaluation](#compile-time-evaluation)
  - [Selecting a build target](#selecting-a-build-target)
- [Tasks and shared state](#tasks-and-shared-state)
  - [Choosing how to share state](#choosing-how-to-share-state)
  - [Completing a task from a callback](#completing-a-task-from-a-callback)
  - [Delivering named events](#delivering-named-events)
  - [Channels and locks](#channels-and-locks)
  - [Protecting data with a lock](#protecting-data-with-a-lock)
  - [Semaphores, barriers and task groups](#semaphores-barriers-and-task-groups)
  - [Atomic flags and one-time initialization](#atomic-flags-and-one-time-initialization)
  - [Sharing snapshots across event loops](#sharing-snapshots-across-event-loops)
  - [OS threads and shared channels](#os-threads-and-shared-channels)
- [Timers and the event loop](#timers-and-the-event-loop)
  - [UTC instants](#utc-instants)
- [Files and networking](#files-and-networking)
  - [TCP](#tcp)
  - [Sharing ports across event loops](#sharing-ports-across-event-loops)
  - [HTTP workers](#http-workers)
  - [Requests, routes and responses](#requests-routes-and-responses)
  - [How the server reaches a route](#how-the-server-reaches-a-route)
  - [Middleware and catch-all routes](#middleware-and-catch-all-routes)
  - [Serving HTTP/1.1 and HTTP/2 together](#serving-http11-and-http2-together)
  - [UDP workers](#udp-workers)
  - [TLS streams](#tls-streams)
  - [Files](#files)
  - [Sockets and local pipes](#sockets-and-local-pipes)
  - [Other I/O operations](#other-io-operations)
  - [Host and process information](#host-and-process-information)
- [Compression and decompression](#compression-and-decompression)
- [Randomness, encoding and cryptography](#randomness-encoding-and-cryptography)
  - [Random streams](#random-streams)
  - [UUIDs](#uuids)
  - [Authenticated messages](#authenticated-messages)
  - [Signing, hashing and passwords](#signing-hashing-and-passwords)
  - [Choosing an algorithm](#choosing-an-algorithm)
  - [Hashing a message in parts](#hashing-a-message-in-parts)
  - [Encapsulating a shared key](#encapsulating-a-shared-key)
  - [Signing with a context](#signing-with-a-context)
  - [Public-key boxes](#public-key-boxes)
  - [Ordered encrypted streams](#ordered-encrypted-streams)
- [Failure, cancellation and ownership](#failure-cancellation-and-ownership)
- [Calling C](#calling-c)
  - [Inline assembly](#inline-assembly)
  - [Target-specific dependencies](#target-specific-dependencies)
  - [Native handles and shared libraries](#native-handles-and-shared-libraries)
- [Writing tests](#writing-tests)

## Your first program

After installing the compiler, run `lmc doctor` to download missing standard library and runtime sources, configure your shell and check the C toolchain. Reopen your terminal to load the new settings. Use `lmc doctor --check` for an offline check and `lmc doctor --update` to update the installed SDK.

With `lmc` on your command path, create and run a small application.

```sh
lmc new hello
cd hello
lmc build --debug
./build/debug/hello
```

The program prints `Hello, Landmark!`. The package name in `config.json` gives the executable its name. The source of the program is `src/main.lmk`.

`lmc new` includes a `.gitignore` for both applications and libraries. It excludes generated files in `build/` and `dist/`, local `.env` files and editor backups. You can commit `config.json`, `lmk.lock` and a sample `.env.example` alongside your source.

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

A named function declares each parameter's type. The type after the closing parenthesis is the result. A function such as `main` that returns no value omits it.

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
    let adjusted = apply(distance, fn(km) => km + extra);
    Console::printLine(adjusted as string);
}
```

Both `twice` and the anonymous function fit `fn(int) => int`. The first call produces `12`. The second function captures `extra` from its surrounding scope, so the program prints `15`. A closure captures a snapshot of its bindings. A captured reference still points to the same underlying value.

An anonymous function can use an expression after `=>` or a block with `return`. Here `apply` supplies the type of `km`. A binding such as `let twice: fn(int) => int = fn(n) => n * 2;` supplies the same information. A local function can also take its parameter types from a direct call in the same block, as in `let add = fn(x, y) => x + y;` followed by `let sum = add(2, 3);`. Give a parameter a type when the surrounding code leaves it ambiguous.

For a generic callback, the input type can come from another argument, even one later in the argument list. The callback result can determine a separate type parameter.

```landmark
fn transform[type T, type U](work: fn(T) => U, value: T): U {
    return work(value);
}

fn main() {
    let size = transform(fn(word) => word.byteLength(), "train");
    Console::printLine(size as string);
}
```

Here `T` is `string` and `U` is `int`. You can mix explicit and inferred parameter types. All reachable value returns must agree when the result has no declared or contextual type. A function returning a value must return on every reachable path.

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

### Installing packages

A Landmark library has a `config.json` and a `src` directory. The library's name supplies the prefix in an import. For a local example, create a library and an application next to each other.

```sh
lmc new --lib arithmetic
lmc new calculator
cd calculator
lmc add ../arithmetic
```

The generated library defines `add` in `src/lib.lmk`. In the application, use the package name and the module path relative to `src`.

```landmark
import "arithmetic:lib" as arithmetic;

fn main() {
    Console::printLine(arithmetic::add(20, 22) as string);
}
```

Run `lmc build --debug` and then `./build/debug/calculator` to print `42`. A path dependency reads the original directory. After changing the library, run `lmc get` to record the new contents. To install an immutable local copy instead, use `lmc get ../arithmetic` in a project that has yet to declare this dependency.

#### Adding a Git dependency

A Git server can host a package directly. Supply the repository with a version, a range or a Git selector. Each line below is a separate way to add the same example package. Replace the example host and namespace with your own.

```sh
lmc add forge.example/team/arithmetic
lmc add forge.example/team/arithmetic@v1.2.3
lmc add 'forge.example/team/arithmetic@^1.2'
lmc add --git=ssh://git@forge.example/team/arithmetic.git --branch=main
lmc add --git=forge.example/team/arithmetic --tag=release-2026
lmc add --git=forge.example/team/arithmetic --rev="$COMMIT"
```

The short host form uses HTTPS. SSH and HTTPS use the Git credentials configured on your machine. Keep authentication tokens out of the repository address. `--rev` takes a full commit ID. To use a local Git repository, pass its directory to `--git`. Add `--dev` for a development dependency.

Without a selector, Landmark chooses the highest stable SemVer release tagged `1.2.3` or `v1.2.3`. If there is no stable release, it uses the default branch's current commit. A version requirement restricts the search to matching releases. A complete version is exact. For example, `^1.2` accepts `1.9.0` and excludes `2.0.0`. A release tag must agree with the version in the selected manifest.

A dependency can also be declared directly in `config.json`. Run `lmc get` after editing the manifest.

```json
{
  "name": "calculator",
  "type": "app",
  "version": "0.1.0",
  "dependencies": [
    {
      "name": "arithmetic",
      "git": "https://forge.example/team/arithmetic",
      "version": "^1.2"
    }
  ]
}
```

Use at most one of `branch`, `tag` and `rev` on a Git declaration. A separate `version` constraint checks the selected package. A local declaration uses `"path": "../arithmetic"` relative to its own manifest. A package fetched from Git cannot request local files as dependencies.

Both package authors and consumers can omit `versionCode`. An explicit code, including zero, requires the matching code in the selected package. For installed releases it selects the numeric directory directly. Without it, Landmark searches installed versions for the highest match. Each importing package has its own selection, so two dependencies can use different releases of the same library.

#### Restoring and updating

`lmc get` records the resolved graph in `lmk.lock`. Each Git entry pins the repository fingerprint and full commit. Every package has a SHA-256 digest covering `config.json`, the paths under `src` and their contents. A moved tag or branch leaves an existing pin unchanged. The lock checks the selected bytes. Choosing a trusted publisher for the first installation remains important.

| Command | Effect |
| --- | --- |
| `lmc get --locked` | Restore missing packages using the existing selections and reject any change to the lock. |
| `lmc get --locked --offline` | Verify the graph from local files without contacting a Git server. |
| `lmc update arithmetic` | Reconsider matching releases or the branch tip for this name. |
| `lmc update` | Refresh the graph within the declared constraints. |
| `lmc remove arithmetic` | Remove the project declaration and its unused lock entries. Other projects retain their cached files. |

Use `config.json` and `lmk.lock` together when sharing an application. A build verifies the locked graph locally. Git packages are cached by name, source fingerprint and commit under `$LMK_HOME/lib`. Set `LMK_LIB` to choose another cache.

For a shared Git namespace, set `LMK_REGISTRY` to a repository prefix such as `https://forge.example/team`. Then `lmc add arithmetic@1.2.3` selects `arithmetic.git` under that prefix. Use `--registry=PREFIX` for a single command. A name-only manifest declaration without a code can also use that prefix if it has no matching installed release. Restoring such a dependency into an empty cache needs the same prefix. For a filesystem mirror, `lmc get --from=/opt/packages` reads directories such as `arithmetic/v1.2.3` or `arithmetic/7` for a release with code 7.

#### Publishing a library

Commit the library's `config.json` and `src` at the root of a Git repository. Run `lmc publish` there to create a local release tag from the manifest version. For example, version `1.2.3` produces `v1.2.3`. Landmark rejects private packages, uncommitted package contents and attempts to replace a different release at the same tag.

To publish to a server, set the manifest's `repo` to the destination and run `lmc publish --push`. This pushes the release tag and the Git history it references. Consumers install only the manifest and regular files under `src`. Keep private data out of the repository history.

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

A match evaluates the subject once. Cover every variant or finish with a catch-all. Use `_` to ignore the remaining values. Use a lowercase name to bind the whole enum value when another operation needs it.

```landmark
fn distance(value: Option[int]): int {
    return match value {
        Some(n) => n,
        _ => 0,
    };
}

fn describe(value: Option[int]): string {
    return match value {
        None => "unknown",
        available => available.unwrap() as string,
    };
}

fn main() {
    let trip = Option[int]::Some(18);
    Console::printLine(describe(trip));
}
```

In `Some(n)`, the binding `n` has type `int`. In the second match, `available` has type `Option[int]`. Each binding is immutable and lives only inside its arm. A declared variant name takes precedence over a binding. An unknown uppercase constructor is an error. The compiler rejects duplicate variants, missing cases and arms after a catch-all. The same pattern rules apply during `comptime` evaluation.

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

`Self` stands for `Odometer` inside the class and its implementations. A method can call `Self::new(10)` to invoke the static constructor. Inside a generic type such as `Box[T]`, `Self` retains the type arguments, so `Option[Self]` means `Option[Box[T]]`. Use `this` to read the current instance. The constructor builds a value with a field initializer. The caller can read the distance through `reading()`, which returns `14` after the trip.

| Declaration | Where it can be used |
| --- | --- |
| `public` | Wherever the declaring type or function is visible |
| `__library__` | Within the declaring package, including its other namespaces and tests |
| `internal` | Within the declaring namespace |
| `exclusive` | Within the owning type and its implementations in the declaring namespace |
| `classified` | Within the owning type's methods, including extensions in other namespaces |

Use `__library__` for helpers shared by several modules of one package. For example, a module in `src/session.lmk` can declare a public type with a package-only method.

```landmark
class Session {
    __library__ public fn reset(this) {
        // Clear connection state here.
    }
}

__library__ fn newSession(): Session {
    return Session {};
}
```

A sibling module can import `"self:session"` and call `newSession().reset()`. A different package can name `Session` but cannot call either helper, even through an import alias or during `comptime`. The same rule applies to `std`. All standard library modules share one boundary. Importing a standard module from your application leaves you outside it.

A declaration takes one namespace modifier. Use `internal` for a single namespace or `__library__` for the entire package. Member restrictions such as `exclusive` still apply. Marking an `impl` block with `__library__` restricts every method in it.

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

### Using a stack

`Stack[T]` returns the most recently pushed value first. Both `peek()` and `pop()` return `None` on an empty stack. Only `pop()` removes the value.

```landmark
import "std:collection/stack";

fn main() {
    let mut pages = Stack[string]::new(__local, 8, 2);
    pages.push("Home");
    pages.push("Settings");
    Console::printLine(pages.peek().unwrap());
    let printed = pages.stream(__local).forEach(fn(page: string) {
        Console::printLine(page);
    });
    printed.unwrap();
    pages.pop();
    pages.compact();
    Console::printLine(pages.peek().unwrap());
}
```

The stream prints `Settings` followed by `Home` without removing either page. Its range is fixed when you create it. A later push can overwrite an unread slot if you pop an item first. If the action raises an error, `forEach` returns that error and leaves the remaining items unread.

The example reserves eight slots in `__local`. When full, the stack multiplies its capacity by two and adds four slots. Use `new(ctx)` to start without reserving space, or `new()` to grow in the enclosing object's lifetime. `compact()` copies the live items into an exact-sized array. The old storage remains in its original arena until that lifetime ends.

### Transforming a sequence

```landmark
import "std:collection/stream";

fn main() {
    let legs = [3, 0, 5, 7];
    let returns = legs.stream(__local).filter(fn(km) => km > 0).map(fn(km) => km * 2);
    let total = returns.fold(0, fn(sum, km) => sum + km);
    Console::printLine(total as string);
}
```

`filter` skips the zero and `map` doubles each remaining distance. Both are lazy. `fold` pulls the results and adds them to an initial value of zero, producing `30`. Copies of a stream share its current position.

### Collecting a sequence

A collector pulls the remaining items from a finite stream in one pass. Start a fresh stream for each result because copies share a cursor. Pass the lifetime that should hold the collection.

```landmark
import "std:collection/stream";
import "std:collection/dictionary";

fn main() {
    let words = ["ant", "to", "tea", "ant"];
    let list = words.stream(__local).toList(__local);
    let lengths = words.stream(__local).map(fn(w) => w.byteLength()).toArray(__local);
    let unique = words.stream(__local).toSet(__local);
    let byLength = words.stream(__local).toMap(__local, fn(w) => w.byteLength());
    let sizes = words.stream(__local).toMap(__local, fn(w) => w, fn(w) => w.byteLength());
    Console::printLine("{0} {1} {2} {3} {4}".format(__local, [
        list.size(), lengths[1], unique.size(), byLength[3], sizes["tea"]
    ]));
}
```

This prints `4 2 3 ant 3`. Both the growable list and the fixed-length array keep duplicates in encounter order. The set keeps three distinct words. The first map stores each word under its byte length, so the final `"ant"` replaces `"tea"` at key `3`. The second map computes both the key and the value. Set elements and map keys must implement `HashKey`. If a selector raises an error, the current item has been consumed and the rest remain unread.

For a stream of `tuple(K, V)` pairs, use `let table = collectMap(__local, pairs);` to infer both types. You can also specify the destination with `let table: HashMap[string, int] = pairs.toMap(__local);`. Both keep the last value for each key.

You can collect from the destination side with `List[int]::from(numbers)`, `Array[int]::from(numbers)`, `HashSet[int]::from(numbers)`, or `HashMap[string, int]::from(pairs)`. A stream of Unicode scalar integers also supports `codes.toString(__local)` and `string::from(codes)` to build UTF-8 text.

### Looking up values by key

```landmark
import "std:collection/dictionary";

fn main() {
    let mut minutes = HashMap[string, int]::new(__local);
    minutes.insert("Central", 12);
    minutes.insert("Market", 8);
    let time = minutes.tryGet("Market").unwrapOr(0);
    Console::printLine("{0} minutes".format(__local, [time]));
}
```

`tryGet` returns an option. `get` and `minutes[key]` require an existing key. `insert` returns the previous value when it replaces an entry, and `remove` returns the value it took out. Copies of the map share one table.

| Import | Collection | Operation |
| --- | --- | --- |
| `std:collection/dictionary` | `HashSet[T]` | Keep distinct values and test membership |
| `std:collection/ordered` | `BTreeMap[K, V]`, `BTreeSet[K]` | Traverse sorted keys or find the first key at or above a bound with `lowerBound` |
| `std:collection/deque` | `VecDeque[T]` | Push and pop at either end |

### Traversing a graph

A `Graph[T]` uses a hashable value to identify each vertex. A breadth-first traversal visits vertices in order of increasing distance measured in edges.

```landmark
import "std:collection/graph";

fn main() {
    let mut network = Graph[string]::new(__local);
    network.addEdge("Hill", "Market");
    network.addEdge("Market", "Central");
    let mut stops = network.bfs("Hill");
    let mut stop = stops.next();
    while stop.isSome() {
        Console::printLine(stop.unwrap());
        stop = stops.next();
    }
}
```

This prints `Hill`, `Market` and `Central` on separate lines. Edges are directed by default, so a traversal starting at Central visits only Central. Pass `false` as the second constructor argument for an undirected graph. Adding an edge creates missing vertices. Use `hasEdge(source, target)` to check whether two vertices are directly connected.

Both `bfs(start)` and the depth-first traversal `dfs(start)` return a [stream](#transforming-a-sequence). A missing starting vertex raises a `GraphException`. Use `hasVertex(start)` to check a name supplied by a user.

When edges represent travel time, a route with more stops can still be faster. Use `shortestPath` to minimize the sum of the weights.

```landmark
import "std:collection/graph";

fn main() {
    let mut network = Graph[string]::new(__local);
    network.addEdge("Hill", "Central", 15.0);
    network.addEdge("Hill", "Market", 4.0);
    network.addEdge("Market", "Central", 6.0);
    let route = network.shortestPath("Hill", "Central");
    if route.isSome() {
        let stops = route.unwrap().path();
        Console::printLine(stops[1]);
    }
}
```

This prints `Market`. The path includes both endpoints and `route.unwrap().totalCost()` is `10.0`. Omitting a weight gives an edge a cost of one. For two existing vertices, an unreachable goal gives `None`. A missing endpoint or a negative edge reachable from the start raises a `GraphException`.

## Arbitrary-precision numbers

Use `BigInteger` for signed whole numbers that can exceed the range of `int`. Use `BigDecimal` for decimal quantities such as prices. Parse decimal text directly to keep its fractional digits. Both parsers return `None` for invalid text. The following program uses known literals so it can unwrap the results.

```landmark
import "std:math/big_integer";
import "std:math/big_decimal";

fn main() {
    let counter = BigInteger::parse(__local, "18446744073709551615").unwrap();
    let next = counter + BigInteger::fromInt(__local, 1);
    Console::printLine(next as string);

    let total = BigDecimal::parse(__local, "10.00").unwrap();
    let people = BigDecimal::fromInt(__local, 3);
    let share = total.divideTo(__local, people, 2, DecimalRounding::HalfEven);
    Console::printLine(share as string);
    Console::printLine((total - share * people) as string);
}
```

This prints `18446744073709551616`, `3.33` and the undistributed `0.01`. Both types support comparison, negation, `+`, `-`, `*`, `/` and `%`. Their default value is zero. Division by zero raises `EDOM`. Use `try(...)` when the divisor comes from input.

- `BigInteger` division truncates toward zero. The remainder has the dividend's sign when nonzero. Call `a.divRem(ctx, b)` to get both `quotient` and `remainder` in one operation. `toInt()` returns `None` on overflow.
- A decimal stores an integer coefficient and a nonnegative scale. `BigDecimal::fromParts(cents, 2)` treats a `BigInteger` as hundredths. `1.20` and `1.2` compare equal and retain their different scales when printed. Parsing accepts scientific notation with exponents from −1,000,000 through 1,000,000. Limit input size and scale when processing untrusted numbers.
- Decimal addition and subtraction preserve the larger scale. Multiplication adds the scales. Decimal `/` uses the larger operand scale or 34 fractional places, whichever is greater, and rounds ties to even.
- Choose a specific scale with `divideTo(ctx, divisor, scale, mode)` or `round(ctx, scale, mode)`. `Exact` raises `INEXACT` if nonzero digits would be lost. `Truncate` rounds toward zero, `AwayFromZero` away from it, `Floor` downward and `Ceiling` upward. The nearest modes `HalfUp`, `HalfDown` and `HalfEven` resolve ties away from zero, toward zero and toward an even final digit respectively.

## SIMD vectors

A SIMD vector holds several numbers called lanes. One expression applies the same operation to every lane. Import `std:math/simd` to use these fixed-size values. A vector owns its 16 bytes and needs no lifetime argument.

| Type | Lanes | Result of `reduceAdd()` |
| --- | --- | --- |
| `U8x16` | 16 unsigned bytes | `int` |
| `I32x4` | 4 signed `int32` values | `int` |
| `F32x4` | 4 `float32` values | `float32` |
| `F64x2` | 2 `float64` values | `float64` |

This program adds the positive entries in an array. Each full block handles four entries. The final loop handles any entries left over.

```landmark
import "std:math/simd";

fn positiveSum(values: Array[int32]): int {
    let zero = I32x4::splat(0 as int32);
    let mut total = 0;
    let mut i = 0;
    while values.size() - i >= I32x4::lanes() {
        let block = I32x4::load(values, i);
        let positive = zero.cmpLt(block);
        total += positive.select(block, zero).reduceAdd();
        i += I32x4::lanes();
    }
    while i < values.size() {
        if values[i] > int32::zero() {
            total += values[i] as int;
        }
        i += 1;
    }
    return total;
}

fn main() {
    let values = [3 as int32, -2 as int32, 4 as int32, 0 as int32, 5 as int32];
    Console::printLine(positiveSum(values) as string);
}
```

The program prints `12`. The mask from `cmpLt` selects lanes zero and two, giving `[3, 0, 4, 0]`. The scalar loop adds the last `5`. The other comparison, `cmpEq`, marks equal lanes. A mask supports `any()`, `all()` and `toBitmask()`. Lane zero occupies the lowest bit, so the example mask gives the integer `5`.

`splat(x)` fills every lane with `x`. `load(values, i)` copies one block starting at element `i`, and `block.store(values, i)` writes one block into the shared array. Both operations accept unaligned starting positions and trap if the entire block does not fit. `block[0]` reads the first lane.

The operators `+`, `-` and `*` act on corresponding lanes. Integer vectors and masks also support bitwise `&`, `|` and `^`. Integer lanes wrap at their own width. Integer reductions widen each lane to `int` before adding. The four-lane floating-point sum adds adjacent pairs first. Both floating-point comparisons return false for a lane containing NaN.

`U8x16::asciiPrefix(bytes, start, end)` counts consecutive ASCII bytes from `start` up to the first non-ASCII byte or the exclusive bound `end`. It accepts a range of any length. The UTF-8 decoder uses the same scan to skip runs of ASCII when validating and counting text.

`simdEnabled()` reports whether the build selected hardware vectors. The same code runs with scalar operations on unsupported targets. To select the scalar implementation explicitly, build with `LMK_NO_SIMD=1 lmc build`.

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

Use a literal or an immutable binding when the template is fixed. Landmark can then parse the template at compile time and fill in the arguments at runtime. For example, `"worker {0} {1}\n".format(__local, [Thread::id(), target])` reads the current worker and target each time it runs. A template read from a file uses the same syntax and is parsed at runtime.

## Parsing numbers and documents

Import `std:parse/number` for `parseInt`, `parseUint` and `parseFloat`. Each function reads a complete token and returns an option. For example, `parseInt("ff", 16)` returns `Some(255)`, while `parseInt("0xff", 16)` returns `None`. Integer bases range from 2 to 36 and default to 10. Neither integer parser trims whitespace. An out-of-range integer returns `None`. Use `parseFloat("1.5e2")` for a finite decimal floating-point value.

### Reading JSON

`Json::parse` returns a [result](#raising-and-handling-errors) for the entire document. Once it succeeds, each field lookup or type conversion returns an option. This lets a program distinguish a syntax error from an unexpected field type.

```landmark
import "std:parse/json";

fn main() {
    let parsed = Json::parse(__local, "{\"stops\":3,\"delay\":null}");
    if parsed.isErr() {
        Console::printLine(parsed.unwrapErr().message());
        return;
    }
    let trip = parsed.unwrap();
    let stops = trip.get("stops").andThen(fn(value) => value.asInt());
    Console::printLine(stops.unwrapOr(0) as string);
}
```

This prints `3`. A missing key gives `None`. The `delay` field exists, so `trip.get("delay").unwrap().isNull()` is true. The JSON literal `null` is a tag on a JSON value. Use `asString()`, `asBoolean()` or `asFloat()` for other scalar types. A number's `text` field preserves its original spelling.

Use `size()` and `at(index)` to read array elements or object members in source order. For duplicate object keys, `get(key)` selects the last occurrence. The parser accepts UTF-8 input with up to 24 nested containers. An [HTTP request](#requests-routes-and-responses) exposes the same result through `request.json(__local)`.

### Reading XML and HTML

`Markup::parseXml` and `Markup::parseHtml` return a document containing events in source order. Each opening element is followed by its attributes. Text and closing elements have their own events.

```landmark
import "std:parse/markup";

fn main() {
    let parsed = Markup::parseXml(__local, "<stop id='7'>Market</stop>");
    if parsed.isErr() {
        Console::printLine(parsed.unwrapErr().message());
        return;
    }
    let document = parsed.unwrap();
    let mut i = 0;
    while i < document.size() {
        let event = document.at(i).unwrap();
        if event.kind == "text" {
            Console::printLine(event.text);
        }
        i += 1;
    }
}
```

This prints `Market`. The four event kinds are `start`, `attribute`, `text` and `end`. Use `event.name` for the local name, `event.namespaceUri` for the resolved namespace and `event.text` for attribute values or text. Both parsers take UTF-8 documents of at most 1 MiB without embedded zero bytes. Malformed XML yields an error. The HTML parser can recover from malformed input and insert implied elements.

## Regular expressions

Use `Regex::compile` from `std:util/regex` to parse a UTF-8 pattern once and reuse the resulting program. The compiled program lives in the context passed to `compile`. For a quick check, `Regex::isValid(pattern)` tests the syntax and limits, and `Regex::matches(pattern, input)` searches once. The latter panics on invalid syntax. For patterns supplied by a user, handle the `Result` from `compile`.

```landmark
import "std:util/regex";

fn main() {
    let parsed = Regex::compile(__local, "([a-z]+)=(\\d+)");
    if parsed.isErr() {
        Console::printLine(parsed.unwrapErr().message());
        return;
    }
    let setting = parsed.unwrap();
    let hits = setting.findAll(__local, "port=443 timeout=30");
    let mut i = 0;
    while i < hits.size() {
        let key = hits[i].group(__local, 1).unwrap();
        let value = hits[i].group(__local, 2).unwrap();
        Console::printLine("{0} is {1}".format(__local, [key, value]));
        i += 1;
    }
}
```

This prints `port is 443` and `timeout is 30`. Landmark string literals escape the backslash, so `"\\d"` passes `\d` to the parser. Use `Regex::escape(ctx, text)` to quote literal text before inserting it into a pattern outside brackets.

| Pattern | Meaning |
| --- | --- |
| `a\|bc`, `(ab)`, `(?:ab)` | Choose alternatives from left to right, capture a group, or group without capturing. |
| `.` | Match one Unicode scalar except line feed. |
| `[α-ω]`, `[^0-9]`, `[[:alpha:]_]` | Match a range, a complemented set, or a named ASCII class combined with literals. |
| `\d`, `\w`, `\s` | Match an ASCII digit, a letter/digit/underscore, or whitespace. Uppercase forms negate these sets. |
| `^`, `$`, `\b`, `\B` | Start, end, ASCII word boundary, or absence of a word boundary. |
| `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}` | Repeat zero or more times, one or more times, optionally, exactly, at least, or within inclusive bounds. Append `?` to prefer fewer repetitions. |
| `\n`, `\r`, `\t`, `\f`, `\v`, `\x41`, `\u03B1` | Escaped controls or a scalar written with two or four hexadecimal digits. |
| `(?ims)` | At the beginning, combine any of `i` for ASCII case folding, `m` for line anchors at LF boundaries, and `s` to let dot match LF. |

Use `isMatch(input)` for a substring search and `fullMatch(input)` to validate the entire string. `find(ctx, input)` returns `Option[RegexMatch]`. For `a|abc` on `abc`, `find` chooses `a` and `fullMatch` succeeds through `abc`. A search visits each instruction at most once per input boundary. When a repeated alternative can match empty text, the engine skips paths that revisit an instruction at that boundary and continues with the remaining alternatives.

A match retains the input. `start()` and `end()` are UTF-8 byte offsets suitable for `input.copyBytes(ctx, start, end)`, with the end excluded. `text(ctx)` copies the match. Group zero is the same text. Groups 1 through `groupCount()` are numbered by opening parenthesis. `group(ctx, number)` returns `None` for an absent or unknown group and `Some("")` for a participating empty group. Repeated groups report their last capture.

`findAll` returns non-overlapping matches. After an empty match it advances one scalar, visiting the end of the input once. `split(ctx, input)` keeps empty fields. `replaceAll(ctx, input, replacement)` inserts the replacement literally, including dollar signs.

Invalid patterns return `EREGEX`. Limits are 65,536 pattern bytes, 32 capturing groups, 1,000 per explicit repetition bound and 8,192 instructions before compaction. Backreferences, lookaround, named captures and Unicode property escapes are unsupported.

## Lifetimes and references

A `Context` identifies an arena that owns storage. Functions that allocate take a context so the caller can choose the lifetime of the result. For example, in `copy(ctx, 42)`, `ctx` selects the arena that owns the integer.

| Context | Storage lifetime |
| --- | --- |
| `__local` | The current function's local arena |
| `__object` | The receiver's arena, available inside an instance method |
| `__static` | Until the owning event loop finishes global cleanup |
| `lifetime trip;` | A named arena introduced in the current scope. Pass `trip` wherever a `Context` is expected. |

Landmark reference-counts whole arenas. Leaving a scope releases its claim on an arena. A returned value, another arena or an unfinished task can keep the storage alive. A small reference can therefore retain the other allocations in the same arena.

Use `trip.allocatedBytes()` for the live payload and `trip.capacity()` for the space reserved by the arena. When lifetimes retain one another, they share an ownership group. `trip.groupCapacity()` includes the other arenas in that group. Storage retained by separate groups can outlive it independently.

`Context::activeLifetimes()` and `Context::reservedBytes()` describe live managed lifetimes on the current event loop. `Context::peakReservedBytes()` reports the highest total so far. These totals exclude static storage, cached blocks and native I/O buffers. `Context::dependencyCount()` counts ownership links between groups.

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

A method can declare `comptime this` to use its receiver in compile-time expressions. The receiver must be known and the method cannot mutate it. When otherwise equivalent overloads accept `this` and `comptime this`, Landmark prefers the latter for known values. A runtime value uses the ordinary overload.

Compile-time code follows Landmark's type, visibility, and mutation rules. It can compute values from known inputs. It cannot wait on tasks, perform host I/O, call unsafe foreign functions or pass a live compile-time pointer into a running program.

### Selecting a build target

`Target::os()` and `Target::arch()` return lowercase strings for the program being built. `Target::freestanding()` returns a boolean. All three are available in the core and hosted preludes. Use `if comptime(...)` to send only the selected branch to the C compiler, even with optimizations disabled.

```landmark
fn main() {
    if comptime(Target::os() == "linux" && Target::arch() == "aarch64") {
        Console::printLine("Linux on ARM64");
    } else {
        Console::printLine(Target::arch());
    }
}
```

A hosted build reads the predefined macros of the compiler selected by `CC`, which defaults to `cc`. Common operating system names include `macos`, `linux`, `windows`, `android` and `freebsd`. Architecture names include `aarch64`, `x86_64`, `x86`, `arm`, `riscv32` and `riscv64`. The architecture identifies an instruction set family. Check optional CPU extensions separately before using them. A build with `--freestanding=aarch64-linux` always reports `linux`, `aarch64` and `true`.

Imports are resolved before function bodies. To choose which package or native files provide a platform implementation, use [target-specific dependencies](#target-specific-dependencies) in `config.json`.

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

### Choosing how to share state

| What needs to happen? | Within one event loop | Across dedicated threads |
| --- | --- | --- |
| Pass work to another consumer | [`Channel[T]`](#channels-and-locks) | [`IntChannel`](#os-threads-and-shared-channels) for integers |
| Update a shared value | [`Mutex[T]` or `RwLock[T]`](#protecting-data-with-a-lock) | [`AtomicRef[T]`](#sharing-snapshots-across-event-loops) for replacement snapshots, `AtomicInt` for counters or `AtomicBool` for flags |
| Initialize a value once | [`OnceCell[T]`](#atomic-flags-and-one-time-initialization) | [`OnceLock[T]`](#sharing-snapshots-across-event-loops) |

Keep ordinary references, lock guards and task handles on their owning loop. To give another thread a read-only copy of supported data, create a `SharedRef[T]` snapshot.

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

### Delivering named events

An `EventSource[Payload, Message]` sends a value of type `Message` to callbacks on the calling task. The message implements `Event[Payload]` and supplies its payload, name and timestamp.

```landmark
import "std:async/event";

class Reading {
    public degrees: int;
    public at: int;
}

impl Event[int] for Reading {
    public fn data(this): int {
        return this.degrees;
    }

    public fn name(this): string {
        return "temperature";
    }

    public fn timestamp(this): int {
        return this.at;
    }
}

fn main() {
    let mut sensor = EventSource[int, Reading]::new(__local);
    sensor.once("temperature", fn(value: Reading): boolean {
        Console::printLine("First reading at {0}".format(__local, [value.timestamp()]));
        return true;
    });
    sensor.subscribe("temperature", fn(value: Reading): boolean {
        Console::printLine("{0} degrees".format(__local, [value.data()]));
        return true;
    });
    let first = Reading { degrees: 20, at: 10 };
    sensor.notify(first);
    sensor.notify(Reading { degrees: 21, at: 15 });
}
```

This prints `First reading at 10`, `20 degrees` and `21 degrees`. Supply the name when registering a callback. Each notification takes only the event and reads `event.name()` once. Here, `Reading.name()` returns `"temperature"`, so only callbacks registered for that exact name receive the reading.

One-shot callbacks run newest first, then persistent callbacks run in registration order. The source removes the one-shot batch before invoking it. A callback can register another listener for the next notification, even if that notification happens inside the callback.

Use `notifyConsumers(event)` to deliver only one-shot callbacks or `notifyListeners(event)` to deliver only persistent ones. Each returns the number of callbacks that finished normally. Both `true` and `false` count. A raised error skips that callback's count and delivery continues. An unknown name delivers nothing. Keep the source on one event loop and serialize access from separate tasks.

### Channels and locks

A channel passes values between tasks on one event loop. Its capacity limits the number of unread messages.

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

### Protecting data with a lock

The hosted prelude includes `Mutex[T]` from `std:async/group`. A `Mutex[T]` stores one value and gives one task at a time an exclusive guard. Import `std:async/sync` for `RwLock[T]`, which allows multiple readers or one writer. Copies of either lock share the same protected value. Use them within a single event loop.

```landmark
import "std:async/sync";

fn main() {
    let counter = Mutex[int]::new(__local, 0);
    counter.withLock(fn(guard) {
        guard.set(guard.get() + 1);
    });

    let label = RwLock[string]::new(__local, "pending");
    let writer = label.write();
    writer.set("ready");
    writer.release();

    let name = label.withRead(fn(reader) => reader.get());
    let current = match counter.tryAcquire() {
        Some(guard) => guard.get(),
        None => -1,
    };
    Console::printLine("{0} {1}".format(__local, [name, current]));
}
```

This prints `ready 1`. Each constructor takes a lifetime and an initial value. Use `Unit::default()` as the initial value for a `Mutex[Unit]` when only the order of operations matters.

| Access | Wait for a guard | Try immediately | Guard operations |
| --- | --- | --- | --- |
| Exclusive mutex | `acquire()` | `tryAcquire()` | `get()`, `set(value)`, `release()` |
| Shared read | `read()` | `tryRead()` | `get()`, `release()` |
| Exclusive write | `write()` | `tryWrite()` | `get()`, `set(value)`, `release()` |

Each try method returns `Some(guard)` on success or `None` if it would have to wait. A queued writer takes priority over later readers. Binding a successful option keeps the guard until the binding leaves scope or you release it. A temporary such as `lock.tryRead().isSome()` releases its guard after the check.

The callbacks passed to `withLock`, `withRead` and `withWrite` borrow a guard. Keep it in the callback and on its acquiring task. A named guard stays active across `await` and releases automatically on scope exit, including errors and cancellation. Use `release()` to end access early. Release a read guard before requesting a write. Reacquiring the same lock while holding it can trap or deadlock.

Use a copyable payload. `get()` returns a shallow copy. To update a record, edit a mutable local copy and write it back with `set`. Any references inside the record still alias their original targets. Updates are immediate and survive subsequent errors.

### Semaphores, barriers and task groups

The `std:async/sync` module provides `Semaphore::new(ctx, permits)` and `Barrier::new(ctx, participants)`. Use `withPermit` to limit the number of tasks using a resource at once. At a barrier, each call to `wait()` suspends until the round fills. The final arrival receives `true` and the others receive `false`. Cancelling a waiting task withdraws its arrival.

`TaskGroup[T]::new(ctx, limit)` bounds the number of active jobs. `all(ctx)` collects their results in submission order. `race(ctx)` selects the first completion and cancels the other jobs. For CPU work, `parallel(ctx, work, input)` runs a named, isolated calculation on a worker. Workers exchange scalar values or synchronized handles such as `AtomicInt` and `IntChannel`.

### Atomic flags and one-time initialization

Use an `AtomicBool` when several threads need to agree on a flag. Use a `OnceCell[T]` when tasks on the same event loop should share the first successful result of an initialization. Both types are in the hosted prelude and in `std:async/atomic`.

```landmark
fn claimStart(started: AtomicBool): boolean {
    return started.compareExchange(false, true);
}

fn main() {
    let started = AtomicBool::new(__local, false);
    let worker = Thread::start(__local, claimStart, started);
    let claimed = await worker;
    if claimed && started.load() {
        let port = OnceCell[int]::new(__local);
        let first = port.getOrInit(fn() => 8080);
        let second = port.getOrInit(fn() => 9090);
        Console::printLine("{0} {1}".format(__local, [first, second]));
    }
}
```

This prints `8080 8080`. Copies of the flag share one word. A successful `compareExchange(expected, replacement)` returns `true` and writes the replacement in one operation. Use `load()` to read and `store(value)` to write. The operations `swap(value)`, `fetchAnd(value)`, `fetchOr(value)`, `fetchXor(value)` and `fetchNot()` return the value before the update. All flag operations are sequentially consistent. Keep the flag alive until all threads using it have joined. The isolated `parallel` worker API accepts `AtomicInt` for shared flags.

Copies of a cell share a private `Ref[T]`. Use a copyable value type for `T`. Reads return copies, and any references within those copies still alias their targets. Both `isInitialized()` and `get()` return immediately. Until a value is published, they return `false` and `None` respectively. Call `set(value)` to supply a value directly. Only the caller that stores the first value receives `true`.

An initializer passed to `getOrInit` can suspend. Other callers of `getOrInit` or `set` wait for it. If it raises an error or is cancelled before publishing, another caller can retry. Avoid calling either method recursively on the same cell. The cell and its initialization gate belong to one event loop.

### Sharing snapshots across event loops

Use `SharedRef[T]::new(ctx, value)` to publish an immutable snapshot. Copies refer to the same snapshot. Use `AtomicRef[T]` when a writer needs to replace the current snapshot while readers keep using an earlier one. These types and `OnceLock[T]` are in the hosted prelude and in `std:async/shared`.

```landmark
fn updatePort(port: AtomicRef[int]) {
    port.store(SharedRef[int]::new(__local, 8443));
}

fn main() {
    let port = AtomicRef[int]::new(__local, SharedRef[int]::new(__local, 8080));
    let before = port.load(__local);
    await Thread::start(__local, updatePort, port);
    Console::printLine("{0} {1}".format(__local, [before.deref(), port.read()]));
}
```

This prints `8080 8443`. The writer's local arena is gone when the parent reads the new value. The slot keeps the new snapshot alive, and `before` keeps the previous one alive. A call to `load(ctx)` acquires a reference for the chosen lifetime. In a long loop, use a short lifetime per iteration or use `read()` for a fixed-size value.

- Use `swap(ctx, replacement)` to receive the previous snapshot as you publish the new one.
- Use `compareExchange(expected, replacement)` to update only if the slot still holds the snapshot you read. It returns a boolean. The comparison uses the same identity test as `a.same(b)`. Two snapshots created separately from equal values are distinct.
- Use `deref()` for scalars and pointer-free records, tuples and enums. A `parallel` worker can read a scalar with `SharedRef.deref()` or `AtomicRef.read()`.
- Use `deref(ctx)` for strings and arrays of pointer-free elements. Creation copies the original storage, and each reader gets an independent local copy. A record containing a `Ref`, a string or another managed handle cannot be copied into a shared snapshot.

For one-time initialization across dedicated threads, pass a `OnceLock` to each thread that needs the value.

```landmark
fn loadLabel(label: OnceLock[string]): int {
    let snapshot = label.getOrInit(__local, fn() => "ready");
    return snapshot.deref(__local).byteLength();
}

fn main() {
    let label = OnceLock[string]::new(__local);
    let a = Thread::start(__local, loadLabel, label);
    let b = Thread::start(__local, loadLabel, label);
    await a;
    await b;
    Console::printLine(label.get(__local).unwrap().deref(__local));
}
```

Only one initializer runs at a time. While it runs, `isInitialized()` returns false and `get(ctx)` returns `None`. Competing calls to `getOrInit` and `set` wait. A failure or cancellation before publication allows another attempt. A successful `set(snapshot)` returns true and makes the snapshot permanent for this lock. Never initialize a lock recursively from its own callback, which would wait on itself. To send a snapshot back from a child thread, pass the slot or lock as input and read it after joining the thread.

### OS threads and shared channels

Use `Thread::start(ctx, work)` or `Thread::start(ctx, work, input)` to run a named Landmark function on a dedicated OS thread. Each thread owns a libuv event loop. It can run timers, open sockets, start more threads and use `spawn` and `await`. The hosted prelude includes `Thread`, `IntChannel`, `AtomicInt` and `AtomicBool`.

This program distributes four jobs across two threads. Either consumer can take the next job. The two subtotals always add up to 30.

```landmark
fn sumSquares(jobs: IntChannel): int {
    let mut total = 0;
    let mut job = jobs.receive();
    while job.isSome() {
        let n = job.unwrap();
        total += n * n;
        job = jobs.receive();
    }
    return total;
}

fn main() {
    let jobs = IntChannel::new(__local, 2);
    let first = Thread::start(__local, sumSquares, jobs);
    let second = Thread::start(__local, sumSquares, jobs);
    jobs.send(1);
    jobs.send(2);
    jobs.send(3);
    jobs.send(4);
    jobs.close();
    let total = (await first) + (await second);
    Console::printLine(total as string);
}
```

A thread returns a `Task[T]` on its caller's loop. A procedure returns a `Task[Unit]`. Awaiting the task joins the thread after its work and cleanup finish. A raised error reaches the caller through `try(await task)`. Calling `task.cancel()` requests cooperative cancellation of the thread's active tasks. Use `await task.outcome(ctx)` to wait for cleanup without propagating cancellation. Discarding the handle lets the thread keep running.

Pass a named function without captures. Inputs can be scalar values, `AtomicInt`, `AtomicBool`, `IntChannel`, `SharedRef[T]`, `AtomicRef[T]`, `OnceLock[T]`, or copyable records, tuples and enums composed of those types. Results can contain copied scalar values. Ordinary `Ref[T]` values, strings, arrays, sockets and task handles belong to their original loop. Each loop initializes its own globals and owns its own `__static` storage. Start threads from a function after global initialization. Use `Thread::id()` to identify the calling thread. All loops share the process environment and working directory.

| Operation | Behavior |
| --- | --- |
| `IntChannel::new(ctx, capacity)` | Create a bounded FIFO with a positive number of integer slots. |
| `send(n)` | Wait for room or return `false` on closure. |
| `receive()` | Wait for a value or return `None` when closed and drained. |
| `trySend(n)`, `tryReceive()` | Attempt an immediate transfer. A full or closed queue rejects writes. |
| `receiveOr(fallback)` | Take the next value or return a scalar fallback immediately. |
| `size()`, `isClosed()` | Read a snapshot of the buffered count or closure state. |
| `close()` | Wake waiters, reject subsequent sends and let receivers drain queued values. |

Waiting for a slot or a value suspends only the calling task. Cancellation removes a pending waiter. A transfer that has already completed stays committed. Use `Channel[T]` for arbitrary copyable values within one loop. Use `AtomicInt` for an integer counter shared across threads.

`parallel(ctx, work, input)` uses the shared libuv worker pool for isolated calculations. Pool workers can use `trySend` and `receiveOr`. They cannot suspend. The pool defaults to the number of available CPUs minus one, clamped to 4 through 64. Set `UV_THREADPOOL_SIZE` before launching the program to override the default. Dedicated threads are separate from this pool.

## Timers and the event loop

Use `await sleep(__local, 100)` for a single pause of 100 milliseconds. Use a `Timer` to start a countdown now and wait for it later. A periodic timer keeps its schedule while your code processes each tick.

```landmark
fn main() {
    let ticker = Timer::periodic(__local, 5);
    defer ticker.close();
    let first = await ticker.next(__local);
    let second = await ticker.next(__local);
    ticker.stop();
    let once = Timer::once(__local, 1);
    defer once.close();
    let tick = await once.next(__local);
    Console::printLine("Advanced {0}, one-shot {1}".format(__local, [second > first, tick]));
}
```

This prints `Advanced true, one-shot 1`. Tick numbers start at one. If several ticks arrive between calls to `next`, only the latest remains available. A one-shot timer retains its tick until consumed. An active timer with no pending wait lets the program exit.

- `Timer::start(ctx, delay, interval)` accepts a separate first delay. All times are in milliseconds. A zero interval selects a one-shot timer. `Timer::periodic` requires a positive interval.
- `remaining()` returns the time until the deadline or zero if due or inactive. `isActive()` tells you whether another tick is scheduled.
- `setInterval(ms)` changes the repeat interval and preserves the current deadline. `again()` schedules the next tick one positive interval from now. `reset(delay, interval)` starts a new sequence.
- `stop()` discards unread ticks. `close()` releases the timer for all aliases. Both interrupt pending waits, as do `reset` and `again`. Interrupted waits fail with `ECANCELED`. Cancelling just the task returned by `next` leaves the timer running.
- A second simultaneous wait fails with `EBUSY`. A stopped or exhausted timer reports `EOF`. Waiting after close reports `EBADF`. Use [task outcomes](#failure-cancellation-and-ownership) to distinguish these errors from task cancellation.

Import `std:async/loop` to await a single `EventLoop::idle(ctx)`, `prepare(ctx)` or `check(ctx)` notification. These mark the idle phase, the point before polling and the point after polling. The scheduler resumes your task when it can run. Use `EventLoop::now()` for monotonic milliseconds and `EventLoop::metrics(ctx)` for cumulative poll counters where supported.

Use `EventLoop::parkedTasks()` to count suspended tasks and `EventLoop::runnableTasks()` to inspect queued work. A task waiting to resume can appear in both counts. `EventLoop::mappedStackBytes()` includes guard pages and stacks cached for reuse. `EventLoop::cachedStacks()` counts those idle stacks. The amount of physical memory in use can differ from the mapped size.

Landmark checks for cancellation on each loop iteration and periodically returns control to the event loop. `EventLoop::elapsedTurns()` counts scheduler turns that reached their time budget. A long synchronous call can hold the thread past that point. Use `yieldNow()` for an explicit scheduling opportunity.

Each task stack has 256 KiB of usable space by default. Set `LMK_TASK_STACK_KB` before launching a program to choose a size from 64 to 8192 KiB. The runtime rounds up to a page boundary. A smaller size saves space when many shallow tasks wait at once. Deep recursion and native calls need room on the same fixed stack.

Use `EventLoop::activeHandleTypes(ctx)` to see which handles are active. This list includes the scheduler and timers that allow the loop to exit. `backendTimeout()` reports the current poll deadline in milliseconds. A result of `-1` means there is no deadline. Import `std:time` for `monotonicNanoseconds()` to measure elapsed time or `unixNanoseconds()` for wall-clock timestamps.

### UTC instants

`std:util/date` defines `DateTime`, which is also available through the prelude. Use `DateTime::now()` for the current UTC instant. To read a stored timestamp, choose the constructor that matches its unit.

```landmark
import "std:util/date";

fn main() {
    let instant = DateTime::fromMillisecondsSinceEpoch(1500);
    let later = DateTime::fromMicrosecondsSinceEpoch(1500123);
    let elapsed = later.microsecondsSinceEpoch() - instant.microsecondsSinceEpoch();
    Console::printLine("{0} microseconds".format(__local, [elapsed]));
}
```

This prints `123 microseconds`. Negative offsets represent instants before 1970-01-01 UTC. Comparisons use microsecond precision. Calling `millisecondsSinceEpoch()` discards fractional milliseconds toward zero.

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

### Sharing ports across event loops

Create the listener inside a named `Thread::start` entry. Give each worker the same numeric address, nonzero port, backlog and options. Set `reusePort` on every participating listener. For an automatically chosen port, let the first worker bind to zero, then send its `localPort()` to the other workers through an `IntChannel`.

```landmark
let options = TcpListenOptions { reusePort: true };
let listener = await TcpListener::listen(__local, "127.0.0.1", 8080, 128, options);
defer listener.close();
```

The default keeps port sharing disabled. An IPv6 listener can also set `ipv6Only: true`. The boolean overload with one flag still means IPv6-only. With two flags the order is `ipv6Only, reusePort`. Unsupported port sharing reports an I/O error.

The OS selects the receiving listener for each new connection. TCP sessions stay on that worker for their entire lifetime. On macOS, workers in one Landmark process accept from the same kernel queue through independent handles. Closing one listener leaves the others active. No ordering or equal distribution is guaranteed.

#### HTTP workers

Each worker creates the handler and any TLS configuration locally. This example starts three independent event loops. The first worker to exit ends the task group and the other monitors request cancellation of their threads.

```landmark
import "std:net/http";
import "std:net/http/request";
import "std:net/http/response";

fn respond(request: HttpRequest): HttpResponse {
    return HttpResponse::text("worker {0} {1}".format(__local, [Thread::id(), request.target()]));
}

fn worker() {
    let options = TcpListenOptions { reusePort: true };
    let mut server = HttpServer::new("127.0.0.1", 8080, 128, options, respond);
    server.start(64);
}

fn main() {
    let count = 3;
    let group = TaskGroup[Unit]::new(__local, count);
    defer group.close();
    let mut i = 0;
    while i < count {
        group.spawn(__local, fn() {
            let job = Thread::start(__local, worker);
            defer job.cancel();
            await job;
        });
        i += 1;
    }
    await group.race(__local);
}
```

`start()` allows up to 64 simultaneous clients per worker. Use `start(limit)` to choose a different connection limit. Both forms close the connection after one response.

To allow HTTP/1.1 clients to reuse a connection, replace the call to `start` in the example with the following call.

```landmark
server.start(64, 1000);
```

Each worker can now serve 64 connections with up to 1,000 requests each. Both arguments must be positive. One connection holds a slot until it closes, including time spent waiting for another request. The server replies to pipelined requests in order. A client can end the session early with `Connection: close`. HTTP/1.0 requests always receive a closing response.

#### Requests, routes and responses

An HTTP handler is an ordinary function from `HttpRequest` to `HttpResponse`. It can await other tasks. A single handler can process every path, or you can register handlers on an `HttpRouter`. This example exposes a health check and accepts JSON documents.

```landmark
import "std:net/http";
import "std:net/http/router";
import "std:net/http/request";
import "std:net/http/response";

fn health(request: HttpRequest): HttpResponse {
    return HttpResponse::text("ok").withHeader(__local, "Cache-Control", "no-store");
}

fn submit(request: HttpRequest): HttpResponse {
    let headers = request.headers(__local);
    if headers.get("content-type").unwrapOr("") != "application/json" {
        return HttpResponse::empty(415);
    }
    let parsed = request.json(__local);
    if parsed.isErr() {
        return HttpResponse::text(400, "Invalid JSON");
    }
    return HttpResponse::json(202, "{\"accepted\":true}");
}

fn main() {
    let mut routes = HttpRouter::new(__local);
    routes.add("GET", "/health", health);
    routes.add("POST", "/jobs", submit);
    let mut server = HttpServer::new("127.0.0.1", 8080, 128, routes.handler());
    server.setBodyLimit(262144);
    server.start(64, 1000);
}
```

#### How the server reaches a route

1. `routes.add("POST", "/jobs", submit)` creates an internal `HttpRoute` for the method and callback. The path locates its terminal in a compressed byte trie. Several methods can share a terminal. Applications never construct a route object directly.
2. `routes.handler()` captures the current trie, method lists, fallback and middleware in a callable. Pass this callable to `HttpServer::new`. Constructing the server binds the socket. Calling `start` or `startDual` starts accepting connections.
3. The protocol handler parses a request and invokes the callable. The router runs global request middleware and follows the path bytes through the trie. Only an exact terminal supplies a method list. For example, registering `/jobs` does not also match `/jobs/` or `/jobs/42`. Query text is excluded. Escaped slashes remain distinct from literal slashes.
4. The selected route runs its own middleware before the handler. Once the request chain returns an `HttpResponse`, global response middleware can change it before the server writes it using the connection's protocol. HTTP/1.1 processes requests in connection order. Separate HTTP/2 streams may finish in a different order.

Calling `routes.add` after `routes.handler()` changes future snapshots. A running server keeps the handler it received at construction. `routes.dispatch(request)` uses the builder’s current registrations.

Use one listener and router per worker loop. A handler closure can capture resources on its own loop. Multiple requests can enter the same handler while earlier requests await I/O. Keep request-specific state local to each invocation.

Try `curl http://127.0.0.1:8080/health` or `curl -H 'Content-Type: application/json' -d '{}' http://127.0.0.1:8080/jobs`. The example requires that exact media type. The router matches the case-sensitive method and exact path. Query strings do not affect routing. A missing route yields 404. A known path with an unsupported method yields 405 and an Allow field. GET supplies a default HEAD handler. OPTIONS on a known path lists its methods. Explicit HEAD and OPTIONS handlers take precedence.

The server hands each handler a complete `HttpRequest`. Copies of a request share the same message bytes and read-only indexes. Calling `verb()`, `target()` or `body()` reads a stored string descriptor without copying the bytes or parsing the message again.

- `request.verb()`, `request.target()` and `request.version()` expose the method, original target and protocol. `request.path(__local)` keeps escaped slashes intact. For an absolute HTTP URL, the URL authority supplies Host.
- `request.headers(__local)` builds a case-insensitive map on first access. Later calls reuse the index. Use `get(name)` for the first value, `all(__local, name)` for every occurrence in order and `forEach(visit)` to visit all pairs. A missing field returns `None`. An empty field returns `Some("")`. Trailers have a separate map at `request.trailers(__local)`.
- `request.query(__local)` and `request.form(__local)` decode URL-encoded parameters with case-sensitive keys. A plus sign becomes a space. Percent escapes are decoded after splitting the pairs. Use `try(request.form(__local))` to handle malformed escapes or more than 1,024 components. Select this parser for `application/x-www-form-urlencoded`.
- `request.body()` returns the complete body as a byte-preserving string, including embedded zeros. Use `byteLength()` for byte counts, `bytes(__local)` for a byte array and `isValidUtf8()` before treating arbitrary input as text. `request.json(__local)` returns a parse result. The server removes transfer framing and leaves content encodings intact.

The router, middleware and handler share a cached path and separate indexes for headers, trailers, query parameters and form fields. The first successful lookup builds each view for that request, even when it returns an empty map. A decoding error leaves the view unset. Reading the query before the path works in either protocol. Each call to `json(ctx)` parses the body, so keep its result for repeated use.

Use `__local` to read a view during a request. A retained view can keep its request arena alive. To retain only the fields in another lifetime, use `let saved = request.headers(__local).snapshot(ctx);`. This copies the names, values and index while preserving duplicate fields and lookup rules. For a single string, use `value.copyBytes(ctx, 0, value.byteLength())`.

Use `response.status()`, `response.contentType()`, `response.body()` and `response.headers(__local)` to inspect a response before sending it.

Use `HttpResponse::new(status, mediaType, body)` for binary content or a custom type. `text` accepts an optional status before the message. `json` accepts a status and already serialized JSON. `empty` takes just the status. Chain `withHeader(__local, name, value)` calls to add fields, including separate Set-Cookie entries. The server provides Date and message framing. It suppresses payloads for HEAD, 204, 205 and 304. HEAD preserves the representation length when allowed. Invalid response metadata and uncaught handler errors produce an empty 500.

The default body limit is 1 MiB. Call `server.setBodyLimit(bytes)` before starting the server to choose a limit from zero to 8 MiB. The example sets a 256 KiB limit. HTTP/1 accepts a single Content-Length or chunked transfer coding, including chunk extensions and trailers. It accepts `Expect: 100-continue` after checking the headers. The request line and up to 100 fields must fit in 8 KiB within ten seconds. Body reads have a separate thirty-second deadline. A malformed request closes the connection. An oversized body yields 413, an unsupported expectation yields 417 and oversized headers yield 431.

#### Middleware and catch-all routes

Register middleware at three points in the request lifecycle.

1. `routes.before(layer)` runs before path and method lookup. `routes.use(layer)` is an alias. Each layer receives the request and a continuation. Call `next(request)` once to continue or return a response directly to stop.
2. `routes.add(method, path, pipeline, handler)` runs the selected route's pipeline before its handler. The layers receive the same kind of continuation. Only the selected method runs its pipeline. An implicit HEAD uses GET's pipeline. An automatic OPTIONS response skips route middleware.
3. `routes.after(layer)` receives the original request and the current response after all continuations have returned. Return the response with new headers or replace it entirely. The server computes framing from the final result, including the content length and HEAD body suppression.

Each phase runs in registration order. Code following a call to `next` runs as the chain unwinds, before the first `after` callback. Response callbacks run even when a request layer returns early, a catch-all handles a miss, or the router generates a 404, 405 or OPTIONS response. Transport errors, malformed requests and server-generated errors outside the router bypass these callbacks.

```landmark
import "std:net/http";
import "std:net/http/router";
import "std:net/http/middleware";
import "std:net/http/request";
import "std:net/http/response";

fn checkMethod(request: HttpRequest, next: fn(HttpRequest) => HttpResponse): HttpResponse {
    if request.verb() == "TRACE" {
        return HttpResponse::empty(403);
    }
    return next(request);
}

fn identify(request: HttpRequest, response: HttpResponse): HttpResponse {
    return response.withHeader(__local, "X-Service", "catalog");
}

fn requireBody(request: HttpRequest, next: fn(HttpRequest) => HttpResponse): HttpResponse {
    if request.body().byteLength() == 0 {
        return HttpResponse::text(400, "A body is required");
    }
    return next(request);
}

fn submit(request: HttpRequest): HttpResponse {
    return HttpResponse::empty(202);
}

fn fallback(request: HttpRequest): HttpResponse {
    return HttpResponse::text(404, "Unknown endpoint");
}

fn main() {
    let mut routes = HttpRouter::new(__local);
    routes.before(checkMethod);
    routes.after(identify);
    let mut uploads: HttpPipeline;
    uploads.use(__local, requireBody);
    routes.add("POST", "/upload", uploads, submit);
    routes.catchAll(fallback);
    let mut server = HttpServer::new("127.0.0.1", 8080, 128, routes.handler());
    server.start(64, 1000);
}
```

Try these requests from a second terminal while the server is running.

```sh
curl -i -X TRACE http://127.0.0.1:8080/upload
curl -i -d '' http://127.0.0.1:8080/upload
curl -i -d 'hello' http://127.0.0.1:8080/upload
curl -i http://127.0.0.1:8080/upload
```

The responses have status codes `403`, `400`, `202` and `404` respectively. The final GET reaches the catch-all because only POST has an upload handler. All four responses include `X-Service: catalog`.

Only POST /upload checks for a body. Each route captures its pipeline when you call `add`. Adding layers to that pipeline later leaves earlier routes unchanged. Build `routes.handler()` after registering the layers so the server can reuse the composed handler. The handler captures the routes and layers at that point. Later registrations only affect newly built handlers. Use `routes.dispatch(request)` to apply the current configuration directly.

The catch-all receives the original request for an unknown path or an unmatched method on a known path. Explicit routes, automatic HEAD and automatic OPTIONS on known paths take priority. Pass a framework's handler to `catchAll` to delegate these misses. To give a framework every request, pass its handler straight to the server or wrap it in a standalone `HttpPipeline`.

#### Serving HTTP/1.1 and HTTP/2 together

Use `server.startDual(64, 1000)` for both protocols. On a plain TCP port an HTTP/2 client sends its connection preface directly. For example, use `curl --http2-prior-knowledge http://127.0.0.1:8080/health` with an HTTP/2-enabled curl. The server does not perform an HTTP/1 Upgrade exchange. Applications using `startDual` require the libnghttp2 development library version 1.64 or newer. Set `LMK_NGHTTP2` to its absolute installation prefix for a custom installation.

For HTTPS, import `"std:net/tls"` and replace the server construction and start calls in the routing example. The TLS handshake selects the protocol using ALPN. Clients without ALPN use HTTP/1.

```landmark
let tls = TlsOptions {
    certificateFile: "server.pem",
    keyFile: "server.key",
    protocols: ["h2", "http/1.1"]
};
let mut server = HttpServer::new("127.0.0.1", 8443, 128, tls, routes.handler());
server.startDual(64, 1000);
```

HTTP/2 runs up to 16 independent streams per connection on the owning event loop. A handler awaiting I/O lets another stream finish first. A client reset requests cancellation for the affected handler. The request cap applies across streams. Once the cap is reached, GOAWAY stops new requests while admitted streams drain. The decoded header list is limited to 8 KiB including field overhead. The connection permits up to 8 MiB of buffered request content and 8 MiB of pending response content. Exceeding a stream or content limit can reset that stream. Both protocols use complete buffered messages. CONNECT tunnels, WebSocket upgrades and streaming responses are outside this API.

#### UDP workers

Use `bindShared` for unconnected UDP servers. In each thread, receive a packet and reply to its original sender.

```landmark
let socket = await UdpSocket::bindShared(__local, "127.0.0.1", 8080, false);
defer socket.close();
forever {
    lifetime packet;
    let message = await socket.receive(packet, 4096);
    if !message.truncated() {
        await socket.sendTo(packet, message.data(), message.address(), message.port());
    }
}
```

The last argument is `ipv6Only`. Shared workers use `sendTo` because `connect` and `disconnect` would change peer filtering. Both operations raise `ENOTSUP`. On macOS, these workers share a kernel receive queue and socket settings within the process. On systems with independent load-balanced binds, the kernel may consistently route a given flow to one worker.

For separate peer filters, multicast memberships or buffer settings, bind independent UDP sockets with `UdpBindOptions { reusePort: true }`. The OS chooses the recipient and can favor one socket on macOS. The independent `reuseAddress` option requests libuv's address reuse policy. The positional flags are `reuseAddress, ipv6Only, reusePort`. Omitting the final flag preserves the existing two-flag form.

### TLS streams

Import `std:net/tls` to authenticate a peer and encrypt a TCP byte stream. The default `TlsVersion::Automatic` prefers TLS 1.3 and also accepts TLS 1.2. To require a specific version, set `TlsOptions.version` to `TlsVersion::Tls12` or `TlsVersion::Tls13`. Applications that use TLS need OpenSSL 3 headers and libraries at build time. Set `LMK_OPENSSL` to the absolute installation prefix if it is outside the compiler's search paths.

This example uses a local server with a PEM certificate named `local.pem` and its matching unencrypted private key in `local.key`. The certificate has a DNS subject alternative name of `localhost`. The client explicitly trusts this self-signed certificate. Starting the client's task before accepting the socket lets both handshakes make progress.

```landmark
import "std:net/tls";

fn main() {
    let server = TlsConfig::server(__local, "local.pem", "local.key");
    let client = TlsConfig::client(__local, TlsOptions { trustFile: "local.pem" });
    let listener = await TcpListener::listen(__local, "127.0.0.1", 0, 8);
    defer listener.close();

    let connecting = client.connect(__local, "localhost", listener.localPort());
    let socket = await listener.accept(__local);
    let peer = await server.accept(__local, socket);
    defer peer.close();
    let stream = await connecting;
    defer stream.close();

    await stream.write(__local, "x");
    Console::printLine(await peer.read(__local, 1));
    await stream.shutdown(__local);
    let end = await peer.read(__local, 1);
    await peer.shutdown(__local);
    let reply = await stream.read(__local, 1);
}
```

The program prints `x`. Both final reads return empty strings after receiving a TLS `close_notify` alert. A premature TCP end raises `TLS_TRUNCATED`. Use `shutdown(ctx)` to finish writing and `close()` to release the connection immediately. Closing any copy closes all copies.

Use `TlsConfig::client(ctx)` for OpenSSL's default trust paths. A client always checks the certificate chain and the requested DNS name or IP address. A DNS name is also sent as the server name (SNI). To route to a specific IP while verifying a DNS identity, call `client.connect(ctx, "127.0.0.1", port, "localhost")`. To upgrade a connected socket, finish all plaintext operations and call `client.upgrade(ctx, socket, "localhost")`. Once a handshake starts, use the TLS stream for all further I/O.

Configurations load files synchronously once and can serve multiple independent connections. Use `TlsConfig::server(ctx, options)` with `certificateFile` (leaf first), `keyFile` and a `trustFile` of trusted client authorities to require mutual TLS. Supply the client's certificate and key through its own options. A valid client certificate establishes trust in its issuer. Application permissions remain separate.

Set `protocols` on both configurations for application protocol negotiation (ALPN). The server selects its first shared protocol. Disjoint lists fail the handshake. Read `stream.protocol(ctx)` to check the selection before sending application data. An empty string means no protocol was selected. Use `stream.version(ctx)` and `stream.cipher(ctx)` to inspect the negotiated parameters.

`TlsConnection` implements `Reader` and `Writer`. One read and one write can overlap. A second operation in the same direction raises `EBUSY`. Use `try(await connecting.timeout(ctx, 5000))` to bound a handshake to five seconds. A failed certificate check raises `TLS_VERIFY`. Cancelling an active handshake, read or write closes the transport.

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

Use `await Directory::open(ctx, path)` to walk a large directory in batches. Each `await dir.read(ctx, 64)` returns up to 64 names. An empty array marks the end. Finish with `await dir.close(ctx)`. Use `FileSystem::space(ctx, path)` for block and file counts, `realPath` to resolve a path, `lstat` to inspect a link itself and `readLink` to read its target.

`await File::temporary(ctx, "report-XXXXXX")` creates a unique open file. Read its name with `path()`. Closing the file preserves its contents. Call `FileSystem::remove` when the file is no longer needed. `temporaryDirectory` on `FileSystem` uses the same template convention. On an open file, `stat` inspects metadata, `syncData` flushes data and `transferTo` copies a byte range to a second file. Use the returned count to handle short transfers.

### Sockets and local pipes

`connection.setNoDelay(true)` disables TCP write coalescing. `setKeepAlive(true, 30)` requests a keepalive probe after 30 idle seconds. `tryWrite(data)` returns the number of bytes accepted immediately and can raise `EAGAIN`. Resume at that byte offset to avoid sending a prefix twice. Use `await connection.write(ctx, data)` to wait for a full write.

UDP sockets provide `trySendTo` for individual destinations and `trySend` after `connect`. Call `disconnect()` to clear the default destination. Use `setMembership(group, address, source, join)` to join or leave a multicast group. Empty address and source strings select the default interface and all senders.

`PipeConnection::pair(ctx)` returns two duplex endpoints. With `oneWay(ctx)`, read from index zero and write to index one. Use `ipcPair(ctx)` to pass an open TCP connection or pipe between endpoints.

1. Send the handle with a nonempty message using `await channel[0].pass(ctx, connection, "c")`.
2. Read the message on `channel[1]`. Inspect `pendingHandles()` and `pendingIsTcp()` on that endpoint.
3. Receive a TCP connection with `takeTcp(ctx)` or a pipe with `takePipe(ctx, false)`. Both sides now own descriptors for the same stream. Coordinate reads and close both copies.

### Other I/O operations

- `UdpSocket` sends and receives datagrams. Each received `Datagram` contains the sender address, port, data and truncation flag. An empty datagram is a valid message.
- `Dns` resolves hostnames and performs reverse lookups. `PipeListener` and `PipeConnection` provide local streams.
- `Console::read`, `Console::write` and `Console::writeError` operate on the standard streams. `Terminal` controls interactive input and restores normal mode on close. `Signal` waits for one operating system signal.
- `Environment::variable(ctx, name)` returns `None` for a missing variable and `Some("")` for an empty one. `setVariable(name, value)` and `unsetVariable(name)` change the current process environment.
- Import `std:io/path` for `Path::parse(text)`. Its `join`, `parent`, `fileName` and `extension` methods work on path spelling without accessing the filesystem.
- Import `std:io/process` for `Process::run(ctx, program, args)`. It returns a task with the exit status and up to 8 MiB each of stdout and stderr. `Process::start(ctx, program, args)` returns a child with separate `stdin()`, `stdout()` and `stderr()` streams. Closing stdin delivers EOF. Both output streams need draining while the child runs, since a full pipe can block the child before it exits.

### Host and process information

`Environment::variables(ctx)` returns a snapshot of names and values. Use `currentDirectory(ctx)`, `homeDirectory(ctx)`, `temporaryDirectory(ctx)` and `executablePath(ctx)` to find host paths. A change through `setCurrentDirectory` affects all tasks in the process.

Import `std:system` for `System::cpus(ctx)`, `interfaces(ctx)`, `currentUser(ctx)`, memory counters, load averages and OS details. `CurrentThread` queries priority and CPU affinity where supported. A scheduling change affects every task on that thread. A platform may report `ENOSYS` for an unsupported query.

Use `System::os()` to identify the running host. It returns an `OperatingSystem` enum. You can compare variants with `==` and `!=` or handle all variants with `match`.

```landmark
import "std:system";

fn main() {
    let os = System::os();
    if os == OperatingSystem::Unknown {
        Console::printLine(System::name(__local));
    } else {
        Console::printLine(os.name());
    }
}
```

The variants are `Linux`, `Darwin`, `Windows`, `FreeBSD`, `OpenBSD`, `NetBSD`, `DragonFlyBSD`, `SunOS`, `AIX`, `Haiku` and `Unknown`. macOS reports `Darwin`. Hosts reporting the same kernel name share a variant, so a Linux distribution or an Apple platform cannot be identified from this value alone.

`System::name(ctx)` returns the original system name. `OperatingSystem::fromName(name)` classifies that string, and `os.name()` gives the canonical spelling. For example, both `Windows_NT` and `MINGW32_NT-10.0` map to `OperatingSystem::Windows`. Unrecognized names yield `Unknown`. A failed system query raises an error.

Import `std:io/process` to read `Process::id()`, `parentId()` and `usage(ctx)`. Send a signal to a live child with `child.sendSignal(number)` or to a positive process ID with `Signal::send(pid, number)`. Signal zero checks reachability. An open terminal reports its window size with `columns()` and `rows()`.

## Compression and decompression

Import `std:compression` to compress binary data. Choose the same format at both ends of a transfer. Each format has a `compress(ctx, data)` function returning `Array[byte]` and a `decompress(ctx, data, maxBytes)` function returning `Result[Array[byte], Error]`.

| Type | Data format | Integrity check |
| --- | --- | --- |
| `Deflate` | Raw DEFLATE blocks (RFC 1951) | The surrounding protocol supplies any checksum |
| `Zlib` | Zlib header and DEFLATE stream (RFC 1950) | Adler-32 |
| `Gzip` | One or more gzip members (RFC 1952) | CRC-32 and uncompressed size per member |
| `Zstd` | One or more Zstandard frames (RFC 8878) | Content size and low 32 bits of XXH64 when present |

```landmark
import "std:compression";

fn main() {
    let message = "Landmark 🌊 Landmark 🌊 Landmark 🌊";
    let packed = Zstd::compress(__local, message.bytes(__local));
    let result = Zstd::decompress(__local, packed, 4096);
    let text = match result {
        Okay(bytes) => string::fromUtf8(__local, bytes).unwrapOr("Invalid UTF-8"),
        Err(problem) => problem.message(),
    };
    Console::printLine(text);
}
```

The example allows at most 4096 bytes of output. Choose a limit appropriate to the message you are expecting. For concatenated gzip members or Zstandard frames, the limit applies to their combined output. A negative limit or a stream that would exceed the limit returns an error with code `COMPRESSION_LIMIT`. A limit of zero accepts only an empty decoded message.

Invalid headers, truncated blocks, bad checksums and trailing garbage return `COMPRESSION_DATA`. These functions process complete buffers and allocate the returned bytes in `ctx`. Compressed bytes can contain zeroes and invalid UTF-8. Decode them before interpreting them as text.

`Zstd::compress` writes a single frame with its content size and checksum. It uses back-references within each 128 KiB block and predefined entropy tables. A repeated byte can occupy a single run. Blocks that would grow are stored uncompressed. `Zstd::decompress` also accepts frames with unknown output sizes, Huffman-compressed literals and custom or reused sequence tables. Skippable metadata frames contribute no output. Use dictionary-free input. A nonzero dictionary ID returns `COMPRESSION_DICTIONARY`.

`Deflate`, `Zlib` and `Gzip` accept stored blocks and both fixed and dynamic Huffman trees. Their encoders choose between stored blocks and fixed Huffman codes. Zlib streams that require a preset dictionary are unsupported.

## Randomness, encoding and cryptography

Import `std:crypto/random` for OS randomness. `randomBelow(upper)` samples uniformly from zero up to an exclusive positive bound. `randomBytes(ctx, count)` and `await randomBytesAsync(ctx, count)` accept up to 1,048,576 bytes. `randomToken(ctx, 32)` encodes 32 fresh bytes as an unpadded URL-safe token. The minimum token input is 16 bytes. Treat bearer tokens as secrets.

`std:encoding/hex` provides `encodeHex` and `decodeHex`. In `std:encoding/base64`, `encodeBase64` and `decodeBase64` use canonical padded Base64. `encodeBase64Url` and `decodeBase64Url` use the URL-safe alphabet without padding. All take a context followed by the input. Decoders return an optional byte array and reject malformed input. Encoding offers no confidentiality.

Use `std:crypto/digest` for `sha256(ctx, data)` and `hmacSha256(ctx, key, data)`. Use `std:crypto/kdf` to derive separate keys from high-entropy material. Distinct purpose labels give separate outputs. `hkdfSha256(ctx, salt, material, info, length)` combines `hkdfExtract` and `hkdfExpand` and produces up to 8,160 bytes. For passwords use the password API below.

### Random streams

Choose `Random::secure()` to draw directly from the operating system. `Random::new(ctx)` draws a fresh seed once and buffers a ChaCha20 stream. Use `Random::new(ctx, seed)` with an integer or `Random::seeded(ctx, key)` with exactly 32 bytes to reproduce an experiment. A seeded generator, its copies and its streams share a cursor. Consume them one at a time on the same event loop.

```landmark
import "std:crypto/random";

fn main() {
    let random = Random::new(__local, 42);
    let rolls = random.ints(__local, 6, 6).map[int](fn(n: int): int {
        return n + 1;
    });
    let total = rolls.fold[int](0, fn(sum: int, roll: int): int {
        return sum + roll;
    });
    Console::printLine("Six dice total {0}".format(__local, [total]));
}
```

Here the first `6` requests six draws and the second sets the exclusive upper bound. The stream draws only as `fold` consumes it. `nextInt(upper)` and `nextLong(upper)` sample uniformly from zero up to a positive bound. Without a bound they return 31 and 63 nonnegative bits respectively. `nextUint()` uses all 64 bits. `nextFloat()` and `nextDouble()` return values in `[0, 1)`. Use `nextBool()` for a coin flip.

`nextByte()` reads one byte. `nextBytes(ctx, count)` returns a new array and `fill(array)` writes into existing storage. Both accept up to 1,048,576 bytes per call. The lazy counterparts are `bytes`, `bools`, `ints`, `uints`, `longs`, `floats` and `doubles`. Each takes a context and a count. `ints` and `longs` also accept an optional upper bound.

### UUIDs

Import `std:uuid` to create, parse and compare immutable 128-bit identifiers. Choose `Uuid::v4()` for a random identifier, `Uuid::v5(namespace, name)` for a repeatable name, `Uuid::v6()` for a reordered Gregorian timestamp or `Uuid::v7()` for a Unix millisecond timestamp.

```landmark
import "std:uuid";

fn main() {
    let id = Uuid::v5(namespaceDns, "www.example.com");
    let mut sites = HashMap[Uuid, string]::new(__local);
    sites.insert(id, "Example");
    let key = Uuid::parse("2ED6657DE927568B95E12665A8AEA6A2");
    Console::printLine("{0} {1}".format(__local, [sites.tryGet(key).unwrap(), id]));
}
```

This prints `Example 2ed6657d-e927-568b-95e1-2665a8aea6a2`. The predefined namespaces are `namespaceDns`, `namespaceUrl`, `namespaceOid` and `namespaceX500`. Version 5 hashes the namespace bytes followed by the exact UTF-8 name. Normalize names consistently before generating an identifier if different spellings should identify the same resource.

`Uuid::tryParse(text)` returns `Option[Uuid]` and accepts 32 hexadecimal digits or the canonical 8-4-4-4-12 grouping in either case. `Uuid::parse(text)` raises `UUID_INVALID_FORMAT` on failure. `id.toString(ctx)` includes hyphens and `id.toHex(ctx)` omits them. Both use lowercase. `Uuid::fromBytes(data)` reads exactly 16 bytes in network order or raises `UUID_INVALID_BYTES`. Each call to `id.bytes(ctx)` returns an independent copy. Values sort by their bytes, from `nilUuid` through `max`.

Use `id.version()` and `id.isRfcVariant()` to inspect the bit layout. `id.timestamp()` returns an optional [UTC instant](#utc-instants) of type `Option[DateTime]`. Versions 6 and 7 carry a timestamp. Other versions return `None`. Version 6 discards fractions of a microsecond during conversion. Each time-based generator preserves order on its own event loop, even during clock rollback. If the version 7 counter fills, its logical timestamp advances by a millisecond. Independent threads and processes have separate clocks.

### Authenticated messages

The following program uses `std:crypto/sodium`. This is a Landmark module. It requires no libsodium installation.

```landmark
import "std:crypto/sodium";

fn main() {
    let key = SecretKey::generate(__local);
    defer key.destroy();
    let purpose = "invoice-v1".bytes(__local);
    let data = "paid".bytes(__local);
    let packet = key.seal(__local, data, purpose);
    let opened = key.open(__local, packet, purpose);
    if opened.isSome() {
        Console::printLine(string::fromUtf8(__local, opened.unwrap()).unwrap());
    }
}
```

`SecretKey::fromBytes(ctx, key)` copies an existing 32-byte key. Each `seal` uses XChaCha20-Poly1305 with a fresh 24-byte nonce. Send the returned nonce, ciphertext and 16-byte tag together as one packet. The receiver supplies the same associated data separately. It is authenticated and remains visible to anyone who can read it. `open` returns `None` on authentication failure. Applications that must reject replays need to track message identifiers.

Use `defer key.destroy()` for symmetric and signing keys. Destruction wipes the stored key or seed and disables copies of the handle. `wipe(bytes)` zeros a caller-owned array in place, including aliases. Other copies, strings and temporary buffers have separate lifetimes. Arena release alone does not guarantee erasure.

### Signing, hashing and passwords

- Generate an Ed25519 key with `SigningKey::generate(ctx)` or import a 32-byte seed with `SigningKey::fromSeed(ctx, seed)`. Distribute `key.publicKey(ctx)` through a trusted channel. `key.sign(ctx, data)` returns a detached signature. `SigningKey::verify(publicKey, data, signature)` returns a boolean.
- `sha512(ctx, data)` returns 64 bytes. `blake2b(ctx, data)` returns 32 bytes. `blake2b(ctx, data, key, length)` accepts a 16–64 byte key or an empty key and a 16–64 byte digest length. Use `secureEqual(a, b)` for comparing equal-length secret values and `verifyHmacSha256(key, data, tag)` for a full 32-byte HMAC.
- `Password::hash(ctx, passwordBytes)` returns a salted Argon2id record. Save the whole string. At login, call `Password::verify(record, suppliedBytes)`. It accepts this module's interactive work profile with 64 MiB of memory, two iterations and one lane. Both calls are synchronous. Limit concurrent work and keep password processing off latency-sensitive HTTP event loops.

For an Ed25519 signature and message in one packet, call `key.signedMessage(ctx, message)`. The signature occupies the first 64 bytes. `SigningKey::openSigned(ctx, publicKey, packet)` returns the message only after verification.

For Ed25519ph, create the SHA-512 digest first. Pass it to `key.signPrehashed(ctx, digest)` and verify with `SigningKey::verifyPrehashed(publicKey, digest, signature)`. A pure Ed25519 signature over those same digest bytes uses a different signing domain.

To check a specific Argon2 cost policy, use `Password::verifyProfile(record, passwordBytes, memoryKiB, passes, legacy)`. The matching `hashProfile` takes a context, password bytes and the same three policy arguments. Set `legacy` to true for Argon2i. For older scrypt records, use `ScryptRecord::verify(record, passwordBytes, logN, r, p)`. Select all cost values from trusted configuration. Verification rejects a record requesting other values. After successful verification, call `Password::needsRehash(record, memoryKiB, passes, legacy)` or `ScryptRecord::needsRehash(record, logN, r, p)` with the desired policy. If it returns true, generate a new record from the verified password and save it.

### Choosing an algorithm

The crypto algorithms are implemented in Landmark. Their only platform input is the existing source of OS randomness when generating keys, salts and nonces. These implementations have interoperability tests but have not undergone independent cryptographic or side-channel review. For secret inputs, treat execution time and scratch memory as sensitive. Avoid logging keys or turning passwords into immutable strings. `wipe` clears the chosen byte array through its aliases. Separate copies, registers and temporary values may still contain sensitive data. These arrays use ordinary Landmark arenas without page locking or guard pages.

| Import | API | Purpose |
| --- | --- | --- |
| `std:crypto/random` | `Random`, `deterministicBytes` | Draw values from the OS or reproduce a test stream from a seed. Repeating a seed repeats every byte. |
| `std:crypto/blake` | `Blake2b::start`, `Blake2b::personalized` | Incremental keyed or unkeyed BLAKE2b, optionally with 16-byte salt and personalization fields. |
| `std:crypto/bytes` | `LittleEndian`, `pad`, `unpad` | Fixed-width unsigned operations and ISO 7816-4 padding. Authenticate padded input before unpadding. |
| `std:crypto/digest` | `sha1`, `Sha1::start` | Compute a 20-byte SHA-1 digest for formats that require it, including UUIDv5. |
| `std:crypto/digest` | `sha256`, `hmacSha256`, `hmacSha512`, `hmacSha512256` | SHA-2 and message authentication. The last function truncates HMAC-SHA-512 to 32 bytes. |
| `std:crypto/keccak` | `sha3_256`, `sha3_512`, `shake128`, `shake256`, `turboShake128`, `turboShake256` | SHA-3 digests and variable-length outputs. TurboSHAKE takes a final domain byte from 1 through 127. |
| `std:crypto/kdf` | `hkdfSha256`, `hkdfSha512`, `deriveSubkey` | Extract and expand key material, or derive a 16–64 byte BLAKE2b subkey from a 32-byte key, a `uint` identifier and an eight-byte domain. |
| `std:crypto/siphash` | `sipHash24`, `sipHashX24` | Compute eight- or sixteen-byte hashes for short keys with a 16-byte seed. Hash maps use a fresh seed per table. |
| `std:crypto/kem` | `MlKem768`, `XWing` | Encapsulate a shared key to an authenticated recipient. |
| `std:crypto/mldsa` | `MlDsa44` | ML-DSA-44 signatures with an explicit application context. |
| `std:crypto/slhdsa` | `SlhDsaSha2128s` | Stateless hash-based signatures with an explicit context. |
| `std:crypto/ed25519` | `Ed25519Point`, `Scalar25519` | Encoded Edwards point operations and scalar arithmetic. Use `SigningKey` for signatures. |
| `std:crypto/ristretto` | `Ristretto255` | Decode and encode prime-order group elements or map 64 uniform bytes with `fromHash`. |
| `std:crypto/ipcrypt` | `ipEncrypt`, `ipDecrypt`, `ipPrefix` | Reversible transformations on 16-byte addresses. Prefix preservation reveals shared prefixes. These formats supply no integrity. |
| `std:crypto/curve25519` | `x25519Public`, `x25519` | Derive a public key or compute a shared value. Authenticate peer public keys before deriving session keys. |
| `std:crypto/box` | `SessionKeys::derive`, `publicBox`, `sealedBox`, `secretBox`, `secretBoxX` | Directional keys, authenticated public-key boxes, anonymous boxes and symmetric boxes. |
| `std:crypto/chacha` | `sealChaCha`, `openChaCha` | ChaCha20-Poly1305 with an 8-byte legacy nonce or a 12-byte IETF nonce, or XChaCha20-Poly1305 with a 24-byte nonce. |
| `std:crypto/aes` | `sealAes256Gcm`, `openAes256Gcm` | AES-256-GCM with a 32-byte key, 12-byte nonce and 16-byte tag. |
| `std:crypto/aegis` | `sealAegis`, `openAegis` | AEGIS-128L takes a 16-byte key and nonce. AEGIS-256 takes 32 bytes each. Both append 32-byte tags. |
| `std:crypto/argon` | `argon2id`, `argon2i` | Single-lane version 19 derivation with an explicit 16-byte salt, memory in KiB, passes and output length. |
| `std:crypto/scrypt` | `scrypt` | Derive bytes using password, salt, N, r, p and output length. N must be a power of two greater than one. |

For the lower-level authenticated encryption functions, pass `(ctx, key, nonce, message, associatedData)`. The result contains ciphertext and tag. Supply the nonce separately to the opener. Allocate each nonce exactly once per key, including across process restarts. Do not reuse a key across protocols. The stream XOR primitives in `std:crypto/chacha` and `std:crypto/salsa` provide no integrity by themselves. A Poly1305 key can authenticate only one message.

For a protocol that stores authentication tags separately, import `Detached` from `std:crypto/sodium`. Use `Detached::fromAead(ctx, packet, width)` for an appended tag, with width 16 for AES-GCM or ChaCha20-Poly1305 and 32 for AEGIS. Use `Detached::fromBox(ctx, packet)` for a prepended box tag. Each returns an option containing `ciphertext` and `tag`. Restore the wire representation with `aeadPacket(ctx, width)` or `boxPacket(ctx)` and authenticate it with the matching opener. Splitting and combining packets only changes the layout.

For multiple AES-GCM operations with one key, call `Aes256Gcm::fromKey(ctx, key)` once, then use `seal(ctx, nonce, message, associatedData)` and `open(ctx, nonce, packet, associatedData)`. All aliases share the expanded key and nonce requirements. Defer `destroy()` when creating the handle.

### Hashing a message in parts

`Sha2::start256(ctx)` and `Sha2::start512(ctx)` accept a stream of byte arrays. Feed chunks in order. The result equals the digest of their concatenation, so an application can hash a file without loading it all into memory.

```landmark
import "std:crypto/digest";
import "std:encoding/hex";

fn main() {
    let hash = Sha2::start256(__local);
    defer hash.destroy();
    hash.update("a".bytes(__local));
    hash.update("bc".bytes(__local));
    Console::printLine(encodeHex(__local, hash.finish(__local)));
}
```

For protocols that require SHA-1, `sha1(ctx, data)` hashes one array and `Sha1::start(ctx)` accepts multiple chunks. Use SHA-256 for new digest applications.

The same `update` and `finish` pattern works with `Blake2b::start(ctx, key, length)`, `Hmac::start256(ctx, key)`, `Hmac::start512(ctx, key)`, `Hmac::start512256(ctx, key)` and `Poly1305::start(ctx, oneTimeKey)`. Use `verify(tag)` in place of `finish` to check an HMAC or Poly1305 tag. Copies share state. Finishing through one handle invalidates all of them.

HKDF extraction is an HMAC over the input material with the salt as key. To extract in parts, start `Hmac::start256(ctx, salt)` or `Hmac::start512(ctx, salt)`, update with each part, and pass the result of `finish(ctx)` to `hkdfExpand` or `hkdfExpand512`. Erase the extracted key after expansion.

For SHA-3 use `Keccak::sha256(ctx)` or `Keccak::sha512(ctx)`. For an extendable output use `Keccak::shake128(ctx)`, `Keccak::shake256(ctx)`, `Keccak::turbo128(ctx, domain)` or `Keccak::turbo256(ctx, domain)`. Call `squeeze(ctx, count)` to read successive bytes after the last update. Once squeezing begins, further updates raise an error. Defer `destroy()` to clear the state.

### Encapsulating a shared key

An encapsulation creates a fresh shared secret for the sender and a ciphertext for the recipient. This example plays both roles in one process. In an application the recipient distributes an authenticated public key. The sender transmits only `packet.ciphertext`. The recipient keeps the private key local.

```landmark
import "std:crypto/kem";
import "std:crypto/sodium";

fn main() {
    let receiver = XWing::generate(__local);
    defer receiver.destroy();
    let publicKey = receiver.publicKey(__local);
    let packet = XWing::encapsulate(__local, publicKey);
    defer wipe(packet.shared);
    let received = receiver.decapsulate(__local, packet.ciphertext);
    defer wipe(received);
    if secureEqual(received, packet.shared) {
        Console::printLine("Shared keys match");
    }
}
```

`MlKem768` uses the same methods. Its public key is 1,184 bytes and its ciphertext is 1,088 bytes. `XWing` combines ML-KEM-768 and X25519, adding 32 bytes to each. Both produce 32 secret bytes. ML-KEM returns a replacement secret for an invalid ciphertext of the right length. A successful call alone cannot authenticate either party. Use a protocol that authenticates the handshake transcript and confirms possession of the derived keys.

### Signing with a context

`MlDsa44` and `SlhDsaSha2128s` support detached signatures with a context of up to 255 bytes. Choose a distinct context for each protocol and version. The verifier must supply exactly the same bytes.

```landmark
import "std:crypto/mldsa";

fn main() {
    let signer = MlDsa44::generate(__local);
    defer signer.destroy();
    let message = "receipt 42".bytes(__local);
    let domain = "receipts-v1".bytes(__local);
    let signature = signer.sign(__local, message, domain);
    if MlDsa44::verify(signer.publicKey(__local), message, domain, signature) {
        Console::printLine("Verified");
    }
}
```

ML-DSA-44 uses 1,312-byte public keys and 2,420-byte signatures. SLH-DSA-SHA2-128s uses 32-byte public keys and 7,856-byte signatures. Its key generation and signing are computationally expensive. Run them away from the listener loop. Use `generate`, `encapsulate` and `sign` for fresh randomness. Seeded and explicit-randomness entry points support interoperability tests and controlled key import.

### Public-key boxes

Use `publicBox` and `openPublicBox` for XSalsa20-Poly1305 with X25519. The corresponding `publicBoxX` and `openPublicBoxX` use XChaCha20. Both transmit a prepended 16-byte tag and require a separate unique 24-byte nonce. The sealed variants `sealedBox` and `sealedBoxX` manage their own nonce.

A sealed box contains a fresh ephemeral public key and an authenticated ciphertext. Anyone who knows the recipient's public key can send a box. It supplies no proof of sender identity.

```landmark
import "std:crypto/box";
import "std:crypto/curve25519";
import "std:crypto/random";
import "std:crypto/sodium";

fn main() {
    let privateKey = randomBytes(__local, 32);
    defer wipe(privateKey);
    let recipient = x25519Public(__local, privateKey);
    let packet = sealedBox(__local, recipient, "hello".bytes(__local));
    let result = openSealedBox(__local, privateKey, packet);
    if result.isSome() {
        Console::printLine(string::fromUtf8(__local, result.unwrap()).unwrap());
    }
}
```

For authenticated peers, `publicBox(ctx, senderSecret, recipientPublic, nonce, message)` and `openPublicBox(ctx, recipientSecret, senderPublic, nonce, packet)` use XSalsa20-Poly1305 with a separate 24-byte nonce. The nonce must be distinct across both directions of a key pair. With `SessionKeys::derive(ctx, ownSecret, peerPublic, server)`, the client passes `false` and the server passes `true`. On success the client's `transmit` key equals the server's `receive` key. Erase both arrays with `destroy()` when done.

### Ordered encrypted streams

Send the 24-byte header once. Frame each subsequent packet individually so the receiver knows its exact length. A packet adds 17 bytes. Reject a stream that ends before an authenticated `Final` record arrives. A failed authentication closes the receiver.

```landmark
import "std:crypto/secretstream";
import "std:crypto/random";
import "std:crypto/sodium";

fn main() {
    let key = randomBytes(__local, 32);
    defer wipe(key);
    let sender = SecretStream::sender(__local, key);
    defer sender.destroy();
    let receiver = SecretStream::receiver(__local, key, sender.header(__local));
    defer receiver.destroy();
    let ad = "report-v1".bytes(__local);
    let packet = sender.push(__local, "done".bytes(__local), ad, StreamTag::Final);
    let record = receiver.pull(__local, packet, ad).unwrap();
    Console::printLine(string::fromUtf8(__local, record.message).unwrap());
}
```

Use `Message` for ordinary chunks, `Push` for a logical boundary, `Rekey` to rotate keys after the current record and `Final` to close the sequence. Each endpoint processes one record at a time. Copies of a handle share the stream position.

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

The string argument is a temporary NUL-terminated copy valid only for the call. Embedded NULs trap. An `Array[byte]` argument passes a pointer and a length, so it can carry embedded zeroes. By default the C argument pair is `const uint8_t *, size_t`. When C fills an output array, use `#cMutable("output")` on the declaration to pass the named array as `uint8_t *, size_t`. C must stay within the supplied length. A scalar `Ref[T]` argument passes a `T*` and an empty reference passes `NULL`.

Unsafe code is responsible for native ownership, pointer validity, synchronization and release. C code must leave borrowed Landmark storage under Landmark's control. Each native resource uses the release operation specified by its C API. A nested closure needs its own unsafe scope to call a foreign function.

### Inline assembly

Use `asm` inside an `unsafe` block or an `unsafe fn`. A basic statement such as `asm("nop");` sends one literal template to the target assembler. Extended assembly uses the GNU order of template, outputs, inputs and clobbers. This example adds two to a register on ARM64 or x86-64 and uses ordinary arithmetic elsewhere.

```landmark
fn main() {
    let mut value = 40;
    unsafe {
        if comptime(Target::arch() == "aarch64") {
            asm("add %[v], %[v], %1" : [v] "+r"(value) : "r"(2));
        } else {
            if comptime(Target::arch() == "x86_64") {
                asm("addq %1, %0" : "+r"(value) : "r"(2) : "cc");
            } else {
                value += 2;
            }
        }
    }
    Console::printLine(value as string);
}
```

Outputs come first in the numbering. `%0` names the first output, `%1` the next operand and `%[v]` the operand labeled `[v]`. Use `%%` for a literal percent sign in an extended template. Double quotes and multiline backtick strings both work.

- `"=r"(result)` writes a register to mutable runtime storage. `"+r"(value)` also reads its previous value. Use `"=&r"` when an output is written before all inputs have been consumed.
- `"r"(expression)` supplies an input register. Use a scalar or pointer such as `Ref[T]`. A reference passes its pointer value. Its pointee must remain valid for the operation.
- List every other changed register and use `"cc"` for changed condition codes. Declare `"memory"` for memory effects outside the operands. The empty template `asm("" ::: "memory");` is a compiler memory barrier and emits no CPU fence.

Both `asm` and `asm volatile` emit volatile assembly. The target toolchain validates instructions, registers and machine constraints. Preserve the calling convention and stack pointer, and let control return to the following statement. Assembly cannot execute during `comptime` evaluation or in an isolated `parallel` job.

### Target-specific dependencies

Declare native inputs under `c` in the package's `config.json`. The following application compiles one C file on hosted builds and selects a different library for each supported platform.

```json
{
  "name": "media",
  "type": "app",
  "targets": [
    {
      "freestanding": false,
      "c": {
        "sources": ["src/adapter.c"],
        "includeDirs": ["src/include"]
      }
    },
    {
      "os": "macos",
      "arch": "aarch64",
      "c": {
        "libraryDirs": ["vendor/macos"],
        "libraries": [{ "kind": "static", "name": "codec" }]
      }
    },
    {
      "os": "linux",
      "freestanding": false,
      "c": {
        "libraries": [{ "kind": "dynamic", "path": "vendor/linux/libcodec.so.2" }, "m"]
      }
    }
  ]
}
```

Each entry needs at least one of `os`, `arch` or `freestanding`. All the specified conditions must match. The compiler starts with the package's unconditional lists, then appends every matching entry in order. Entries may also contain `dependencies` and `devDependencies` using the same declarations as the package root. For instance, two platforms can supply different versions of a package that exports the same imported module. A dependency name must be unique among the active declarations. Inactive paths and packages can be absent.

Run `lmc get` to lock the selected dependency graph. If switching targets changes that graph, regenerate the lock for the new target. Use `lmc get --freestanding=aarch64-linux` for a freestanding build. That target accepts Landmark dependencies and inline assembly, but cannot link hosted C inputs.

Each item in `c.libraries` has one of three forms.

| Entry | Link behavior |
| --- | --- |
| `"m"` | Pass `-lm` and use the toolchain's normal selection. |
| `{"kind":"static","name":"codec"}` | Search this package's `libraryDirs` in order, then ask the C compiler for `libcodec.a`. Use `dynamic` to request a shared library instead. |
| `{"kind":"dynamic","path":"vendor/libcodec.so.2"}` | Pass the exact file. Use `static` for an archive such as `vendor/libcodec.a`. |

Place libraries that supply symbols after the objects or archives that need them. Use a path for versioned names, macOS `.dylib` files or Windows import libraries. The root project can use absolute include directories, library directories and library files. Relative paths start at the owning package directory. Keep installed package inputs under `src`. On Unix, explicit local shared libraries add their directory to the executable's loader search path. Keep those libraries available at deployment and use trusted directories. Linking a library still requires a typed `unsafe foreign fn` declaration to call a C function.

### Native handles and shared libraries

Inside `unsafe`, `descriptor()` borrows a file or socket descriptor. Leave it open under the original object's control. `fromDescriptor` duplicates a descriptor you already own. The duplicate shares file offsets and OS status flags with the original. When using `EventLoop::poll(ctx, fd, interests)` on an external Unix descriptor, keep it open and exclusively available to the poll until the task finishes, including cancellation. Use `1` for reading, `2` for writing or `1 | 2` for either. Polling may enable nonblocking mode.

Import `std:io/library` to load a trusted native library with `DynamicLibrary::open(ctx, path)` in an unsafe block. `symbol(name)` borrows a raw address. Verify the symbol's ABI before passing that address to a foreign binding. Keep the library alive until all calls and callbacks finish. `close()` invalidates every alias and address from the library.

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
