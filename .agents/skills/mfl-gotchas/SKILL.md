---
name: mfl-gotchas
description: "Every MFL gotcha, pitfall, caveat, and 'why doesn't this compile' moment discovered through real-world usage building machin-pomo and machin-serve. Read this BEFORE writing any MFL code."
---

# MFL Gotchas & Pitfalls

Compiled from real-world usage building [machin-pomo](https://github.com/javimosch/machin-pomo) and [machin-serve](https://github.com/javimosch/machin-serve), plus studying the [spec](https://github.com/javimosch/machin/blob/main/SPEC.md).

## 🚨 Critical (will crash or silently break)

### 1. `read_file` on a directory = SEGFAULT

```mfl
// WRONG — crashes with SIGSEGV
body := read_file("./mydir")  // mydir is a directory, not a file

// RIGHT — check with list_dir first
entries := list_dir("./mydir")
if len(entries) > 0 {
    // It's a directory — serve index.html instead
    body := read_file("./mydir/index.html")
} else {
    body := read_file("./mydir")  // safe: not a dir
}
```

This is the #1 runtime crash. `list_dir` returns non-empty for directories, empty for files and non-existent paths. Use it as a directory check before calling `read_file`.

### 2. Named return shadowing with `:=`

```mfl
func fmt_time(secs) (s) {
    m := secs / 60
    // WRONG — shadows the named return 's' with a local int!
    s := secs % 60
    return pad2(m) + ":" + pad2(s)  // compile error: type mismatch

    // RIGHT — use a different name for the local
    sec := secs % 60
    return pad2(m) + ":" + pad2(sec)
}
```

`:=` always creates a new local variable, even if a named return with the same name exists. Use `=` to assign to the named return, or use a different name for locals.

### 3. No string slice syntax

```mfl
s := "hello world"
// WRONG — doesn't compile
part := s[0:5]

// RIGHT — use substr builtin
part := substr(s, 0, 5)  // "hello"

// To get the last character:
last := charat(s, len(s)-1)  // "d"

// To remove trailing char:
trimmed := substr(s, 0, len(s)-1)
```

### 4. `byte_at` works on `bytes`, NOT `string`

```mfl
s := "hello"
// WRONG — type mismatch: string vs bytes
b := byte_at(s, 0)

// RIGHT — use charat or convert to bytes
c := charat(s, 0)     // "h" (string)
b := byte_at(bytes(s), 0)  // 104 (int, ASCII value)
```

### 5. No `!` logical NOT operator

```mfl
// WRONG — doesn't compile
if !ok { ... }

// RIGHT — use == false
if ok == false { ... }
```

### 6. Multi-return builtins REQUIRE multi-assign

```mfl
// WRONG — compile error: multi-assign only
body := http_get("https://example.com/")

// RIGHT
status, body, err := http_get("https://example.com/")

// Also applies to json_get
// WRONG
val := json_get(data, ".name")

// RIGHT
val, err := json_get(data, ".name")
```

### 7. `contains` is a builtin — don't name functions after it

You cannot define a function named `contains`, `len`, `str`, `flush`, `keys`, `print`, `println`, `exit`, `sleep`, or any other builtin name:

```mfl
func contains(xs, x) (b) { ... }  // COMPILE ERROR
```

### 7b. Package-global initializers: globals + calls OK since #690

Global `var` initializers compile in a synthetic `$globals` context:

```mfl
var n = 3
var m = n + 1                 // OK — references earlier globals
var xs = make([]int, n, m*2)  // OK — non-constant make sizes work
var d = dbl(n)                // OK — calls + builtins work too (fixed in #690)
var b = str(n) + "!"
```

- Pre-#690 the Go compiler panicked (`isBoxed` nil-deref) on ANY ident inside
  a global init, and the selfhost compiler segfaulted on calls there
  (`g_insts[-1]` lookup — it never saved the globals' call-instance records).
  Both fixed in #690; on compilers older than the fix, keep init expressions
  literal or assign inside `main()` instead.
- Still unsupported in global inits (rejected cleanly, not a crash): funclit
  literals (`var f = func...` — encode/typecheck rejects it) and anything
  needing statement context (multi-assign, loops). Compute those in `main()`.

## ⚠️ Common mistakes

### 8. `http_get` vs `https_get`

| Function | Returns | Use case |
|----------|---------|----------|
| `http_get(url)` | `(status, body, err)` | Full control, error handling |
| `https_get(url)` | `body` (string) | Simple GET, "" on error |
| `https_post(url, body)` | `body` (string) | Simple POST |

`http_get` works with both http:// and https:// URLs.

### 9. `regex_groups` indexing

```mfl
m := regex_groups(str, "GET ([^ ]+) HTTP")
// Index 0: full match  ("GET /index.html HTTP")
// Index 1+: captures  ("/index.html")
// So the capture group is at m[1], not m[0]
path := "/"
if len(m) > 1 { path = m[1] }
```

### 10. Structs are value types

```mfl
type Point struct { x int  y int }

func move(p) {
    p.x = p.x + 1  // modifies the COPY, not the caller's Point
}

func main() {
    pt := Point{x: 1, y: 2}
    move(pt)
    println(str(pt.x))  // 1 — unchanged!
}
```

For mutable state, use a map:

```mfl
type State struct {
    m  map[string]int   // shared mutable state
}
```

Or return the modified struct:

```mfl
func move(p) (out) {
    out = p
    out.x = out.x + 1
}
```

### 11. stdout buffering with pipes

```mfl
// When piped, stdout is fully buffered — output won't appear
// until the buffer fills or the program exits

// ALWAYS call flush() after writes when output matters:
print(some_output)
flush()
```

### 12. Map comma-ok doesn't exist

```mfl
m := make(map[string]int)
m["k"] = 42

// WRONG — doesn't compile
v, ok := m["k"]

// RIGHT — use has() to test presence
if has(m, "k") {
    v := m["k"]
}
```

### 13. Lambda functions can't have named returns

```mfl
// WRONG — doesn't parse
adder := func(x) (s) { s = x + 1 }

// RIGHT — use return expression
adder := func(x) { return x + 1 }
```

### 14. `parse_int` returns 0 on failure (no error)

```mfl
n := parse_int("not-a-number")
println(str(n))  // 0

// No way to distinguish 0 from parse failure
```

Validate inputs before parsing!

### 15. Comma-ok receive from closed channel

```mfl
ch := make(chan int)
close(ch)

// A closed channel immediately fires its receive case
// with ok==false — detect it!
v, ok := <-ch
if ok == false {
    // channel is closed — stop selecting on it
}
```

### 16. cstruct types cannot be MFL struct fields

A `cstruct` declared in an `extern` block (`Model`, `Color`, `Sound`, `Shader`, …) can be a
local variable, a function parameter, a return value, or stored in a slice (`[]Model`), but
it **cannot** be a field of an MFL `type` struct:

```mfl
type Planet struct {
    model Model      // COMPILE ERROR
    orbit float
}
```

**Why:** The C typedef for the cstruct (`mfl_Model`) isn't ready when the MFL type's C
typedef (`mfl_Planet`) is generated.

**Workaround:** parallel slices indexed together:

```mfl
type Body struct { orbit float  speed float  angle float }
bodies := []Body{}
models := []Model{}              // separate slice for opaque handles
```

### 17. Non-empty `[]struct` literals need `append`

Scalar slices can be literal: `[]int{1, 2, 3}`. But struct slices cannot:

```mfl
// WRONG
bodies := []Body{b1, b2, b3}

// RIGHT — append each element
bodies := []Body{}
bodies = append(bodies, b1)
bodies = append(bodies, b2)
bodies = append(bodies, b3)
```

(Empty `[]Body{}` is fine.)

### 15b. ⚡ String concatenation in a loop is O(n²) — use `join()`

```mfl
// WRONG — O(n²): each `out = out + frag` copies the entire accumulated string
out := "["
for i := 0; i < n; i = i + 1 {
    if i > 0 { out = out + "," }
    out = out + json_str(items[i])   // copies all of `out` every iteration
}
out = out + "]"

// RIGHT — O(n): build a []string, join once at the end
parts := []string{}
for i := 0; i < n; i = i + 1 {
    parts = append(parts, json_str(items[i]))
}
out := "[" + join(parts, ",") + "]"
```

This is the **#1 performance trap** in MFL. Strings are immutable; `a + b`
allocates a new string and copies both. In a loop of N iterations where each
fragment is ~F bytes, the total copy work is O(N²·F). For N=3500, F=100 this
is ~30 seconds; the `join()` version is **1 millisecond** (30000× faster).

**Rule:** any loop that accumulates a string with `out = out + ...` must use
the array+`join()` pattern instead. This applies to JSON rendering, CSV
building, log formatting — anything that grows a string in a loop.

Discovered building [sc-machin](https://github.com/javimosch/supercli/tree/master/supercli-machin-cli):
`plugins explore --tags cli,utility` hung for 30+ seconds rendering 3496 JSON
entries; switching all renderers to `join()` brought it to 0.47s end-to-end.

### 15c. 🚨 `parse()` with missing string fields → NULL → segfault on `len()`

```mfl
type Inner struct {
    name string
    description string   // often missing in the JSON
}
type Outer struct { items []Inner }

raw := "{\"items\":[{\"name\":\"a\"},{\"name\":\"b\"}]}"
o := parse(raw, Outer{})

// WRONG — crashes with SIGSEGV: it.description is NULL (not ""), and
// len(NULL) calls strlen(NULL)
for i := 0; i < len(o.items); i = i + 1 {
    write(2, "desc_len=" + str(len(o.items[i].description)) + "\n")  // 💥
}

// RIGHT (pre-fix machin) — guard with a nil/empty check via concatenation
// (mfl_cat normalizes NULL to "" via mfl_s(), so "" + s is safe even if s is NULL)
for i := 0; i < len(o.items); i = i + 1 {
    desc := "" + o.items[i].description   // forces NULL → ""
    write(2, "desc_len=" + str(len(desc)) + "\n")
}
```

**Root cause:** `parse()` zero-initializes structs with `{0}`, so missing
string fields become `NULL` (a `char*` null pointer), not `""`. The string
`+` operator (`mfl_cat`) and comparisons (`mfl_strcmp`) already normalize
NULL→`""` via `mfl_s()`, but `len()` called `strlen(s)` directly — and
`strlen(NULL)` is undefined behavior (segfault on most platforms).

**Fixed in machin** (codegen.go): `len()` on strings now routes through
`mfl_s()`, so `len(NULL_string) == 0`. `mfl_charat` was also hardened to
use `mfl_strlen_cached` (which has the same NULL guard). If you're on a
machin build **before this fix**, use the `"" + s` workaround above for
any string field that might be absent from the parsed JSON.

Discovered building [sc-machin](https://github.com/javimosch/supercli/tree/master/supercli-machin-cli):
`tools/list` over 852 MCP tools segfaulted at tool #766 (`beads.issue.create`)
because its args had no `description` field in the lockfile JSON. The crash
appeared in the MCP server's first live test — the dogfooding beat paid off.

## 🔧 Build & toolchain

### 16. Workflow: .src → .mfl → binary

Always write loose `.src` files, encode to `.mfl`, then build:

```bash
machin encode app.src > app.mfl
machin build app.mfl -o app
```

Do NOT try to write `.mfl` directly — the canonical form is hard to edit.

### 17. Build with --safe during development

```bash
machin build app.mfl --safe -o app
```

Catches out-of-bounds slice access, division by zero, and integer overflow at runtime.

### 18. Get the full picture in one call

```bash
machin guide --text
```

Prints every keyword, builtin with signature, idiom, and gotcha — version-exact, guaranteed to match the implementation.

### Vendored C libraries: `CFLAGS`/`LDFLAGS` are ignored (found 0.142.1, machin#713)

`machin build` does **not** read `CFLAGS`/`LDFLAGS`, and has no flag for include/lib paths. Measured with prebuilt raylib 5.0 in a non-system dir:

| how paths are given | result |
|---|---|
| nothing / `CFLAGS=-I… LDFLAGS=-L…` | `fatal error: raylib.h: No such file or directory` |
| `CPATH=<inc> LIBRARY_PATH=<lib>` (gcc's own vars) | builds, but links `libraylib.so` **dynamically** |
| `sed` the encoded source: `header "raylib.h"` → `cflags "-I… -L…" header "raylib.h"`, `link "raylib"` → `link ":libraylib.a"` | builds **static** — the only way to choose static |

Use the `sed` recipe (see any game `build.sh`) when the binary must be self-contained; `CPATH`/`LIBRARY_PATH` is fine for a quick local build.

### `machin encode` of a library file fails without a `main` (found 0.142.1, machin#711)

`machin encode lib.src` → `error: typecheck: no main function defined (and no exported functions)`. `encode` typechecks the whole program, so canonicalizing one module alone is impossible; concatenate every module (plus any framework file) and encode the lot.

## 💡 Performance tips

### 19. Memory: per-goroutine arena

- Each goroutine gets its own arena — memory is freed on return
- Wrap hot allocation loops in `arena { ... }` to keep peak memory flat
- Scalars (int, float, bool) are not heap-allocated
- **Channels are the exception: nothing frees them automatically** (~160 bytes
  each, machin#740), not `close`, `arena { }` or goroutine return. In long-running
  loops, call `chan_free(ch)` (0.145.0+; self-hosted compiler from 0.146.2). It
  also discards queued messages. Nothing else may still use the channel (freeing
  after you received its final send is fine).
- From 0.146.2 `chan_free` panics on some misuse, but don't rely on it: a double
  free is missed if a new channel reused the address (the new one gets freed,
  and you may then see a bogus deadlock report), a goroutine waiting in `select`
  is not detected, and any later use is a use-after-free, even with `--safe`
- Before 0.145.0, finished goroutines also leaked a little memory each
  (fixed, machin#726)

### Speed: what to expect, and where it is not the compiler (2026-12-10, machin 0.151.0)

- Compute kernels are about level with hand-written C (`gcc -O3` ~11% ahead on
  recursive `fib`, ties on mandelbrot, sieve, integer sum). Rewriting MFL in C
  or assembly is rarely the win. Numbers: machin `bench/native-speed`.
- For slow **servers** look at the I/O model first: see mfl-networking, "machweb
  connection model".

### 20. Channel sends deep-copy values

Values sent over a channel are COPIED (strings fast, slices/maps/structs via JSON). Good for safety across goroutine boundaries, but be aware of the overhead for large data.

### 21. String comparison with `>=`/`<=` has unexpected behavior

Comparisons like `"1" >= "0"` return `false` even though `'1'` (ASCII 49) > `'0'` (ASCII 48). The `>=` and `<=` operators on string values may not follow ASCII byte order consistently.

Use byte comparison instead for reliable ASCII ordering:

```mfl
c := charat(s, 0)
b := byte_at(bytes(c), 0)  // get byte value
if b >= 48 && b <= 57 {     // '0'=48, '9'=57 — ASCII digit check
    // it's a digit
}
```

This applies when you need to check character ranges like digits (`0-9`) or letters (`a-z`, `A-Z`).

### 22. Memory ops: alloc/poke_u8/peek_i32 pattern for binary data

To read a typed value from a binary file at a specific byte offset:

1. Read the file with `read_file_bytes` (NUL-safe, unlike `read_file`)
2. Allocate a buffer with `alloc(n)`
3. Copy bytes into the buffer with a `poke_u8` loop
4. Read typed values with `peek_i32(ptr, offset)` or `peek_f32(ptr, offset)`
5. Free with `free(ptr)` when done

```mfl
data := read_file_bytes("firmware.bin")
buf := alloc(len(data))
i := 0
while i < len(data) {
    poke_u8(buf, i, byte_at(data, i))
    i = i + 1
}
v := peek_i32(buf, 0x10)  // read int32 at offset 0x10
f := peek_f32(buf, 0x14)  // read float32 at offset 0x14
free(buf)
```

`peek_i32` returns a signed 64-bit int. For unsigned display, add 4294967296 if negative.
`peek_f32` returns a float — use `print(v)` directly, `str(v)` won't compile (str takes int).
`poke_u8` writes individual bytes; `poke_i32`/`poke_f32` write typed values at offsets.

### 23. Binary patching via hex string manipulation

MFL strings can't contain NUL bytes (both `read_file` and `bytes_str` truncate at NUL). For patching binary files:

1. Read with `read_file_bytes` → bytes
2. Convert to hex string with `to_hex` → hex string (no NULs, all [0-9a-f])
3. Manipulate the hex string with `substr`/concat
4. Convert back with `from_hex` → patched bytes
5. Write to stdout with `write_bytes(1, result)` (user redirects to file)

```mfl
hex := to_hex(data)
// Patch 4 bytes at offset 0x10 with deadbeef
offset_chars := 0x10 * 2
result_hex := substr(hex, 0, offset_chars) + "deadbeef" + substr(hex, offset_chars + 8, len(hex))
result := from_hex(result_hex)
write_bytes(1, result)
```

`write_file` also truncates at NUL. For binary-safe output, always use `write_bytes(1, ...)` and redirect the program.

### 24. Web/goroutine gotchas (from machin-tinystats)

A cluster of compile errors from building a machweb + WebSocket server — all are "the syntax looks like Go but MFL is stricter":

| Wrong | Right | Why |
|---|---|---|
| `var hub Hub` | `var hub = Hub{}` | package `var` needs `= <expr>` initializer |
| `m := map[K]V{}` | `m := make(map[K]V)` | no composite map literals — always `make` |
| `go func(){...}()` | `func loop(){...}` then `go loop()` | `go` takes a named function **call**, not a closure literal |
| `int_str(42)` / `float_str(3.14)` | `str(42)` / `str(3.14)` | `str(int\|float\|bool\|string)` is the only formatter |
| `index_of(s, "n")` | `contains(s,"n")` + `split(s,"n")` | no `index_of`/`strpos` — use `contains`+`split` |
| `sleep_ms(5000)` | `sleep(5000)` | the pause builtin is `sleep(int)` in ms |
| `serve(p, handler)` | `serve(p, func(req){return handler(req)})` | bare fn name isn't a first-class value — wrap in closure. The error is `typecheck: main$0: undefined variable "handler"` (it names a *function* as a missing variable); applies to any callback position (`sort_by` comparators too), not just `serve` — machin#710 |
| `not_found("msg")` | `not_found()` | takes 0 args (hardcoded "not found"); build `response(...)` for custom body |
| `if ok == 0` (chan recv) | `if !ok` | comma-ok of `<-ch` / `m[k]` returns `(value, bool)` |

The `go`-takes-a-call rule is the biggest surprise: if a goroutine needs captured state, pass it through a channel or a struct field the named function reads — there are no closure-literal goroutines.

### 25. machweb handler globals dangle — serial accept loop for stateful servers

`serve`/`serve_router` run every handler as `go machweb_handle(conn, ...)` — each
request gets its own value-arena, freed at handler return. Any **computed**
string or slice you store in a global from inside a handler points into freed
arena pages: the NEXT request reads garbage or segfaults (intermittent,
route-dependent — the worst kind).

Two traps inside the trap:

- **`copy()` does not relocate strings.** The docs say so plainly — strings are
  immutable so they "come back as they are." `copy(s)` on an arena string is a
  no-op for lifetime purposes. It only detaches slices/maps/struct headers.
- **`append` to a global slice reallocates its backing in the handler's arena**
  — even `copy()` of the elements doesn't save the backing array.

What survives a request arena teardown: scalars, string/array **literals**
created at init, `env()`/`args()` values, malloc-backed maps/channels, and disk.

Workaround that keeps everything simple (used in mtlm-rpg/emberdeep): don't use
`serve` at all — a serial accept loop on the main goroutine means the main
arena never resets and globals behave normally:

```mfl
server := listen(port)
for {
    conn := accept(server)
    req := parse_request_bytes(read_request_bytes(conn))
    req.remote = peer_addr(conn)
    res := dispatch(router, req)   // machweb's own helpers work fine here
    write(conn, "HTTP/1.1 " + res.status + "\r\nContent-Type: " + res.ctype +
          "\r\nContent-Length: " + str(len(res.body)) + "\r\nConnection: close\r\n\r\n" + res.body)
    close(conn)
}
```

Trade: no concurrency (right for a game/single-actor tool), and the main arena
leaks a few KB per request — acceptable for sessions; for a real long-lived
service, keep cross-request state in malloc-backed maps or on disk instead.

Related self-inflicted segv: recursive alias lookups that can recurse on their
own output (`item_named("rusty sword")` containing "sword" → calls itself
forever → stack overflow → silent `Segmentation fault`). Alias expansions must
be non-recursive, or guard `needle != fullname`.

## `http_request` has no socket timeout — a wedged read hangs the process forever

Observed in tonada-edge: a daemon polling an HTTPS endpoint every ~10s ran fine
for ~10 minutes, then one `http_request` stalled mid-TLS-read (`wchan=wait_woken`)
and the process never recovered — no error, no timeout, silent death by pause.
Two sibling daemons on the same host kept running, so it is a per-connection
edge, not a systematic failure.

Mitigations until the runtime grows a timeout: run pollers under a supervisor
(systemd `Restart=always`, or a watchdog that kills and respawns on heartbeat
staleness), or spawn the request on a goroutine and bound the wait yourself.

## `bool` and `num` are different types — no implicit conversion, ever

Observed in defil/renderer/machin (raylib GUI). Two failure shapes, same root cause:

1. **An extern that returns C `bool` can't be compared to `0`:** `if IsWindowFullscreen() == 0` fails typecheck with `bool vs num`. Write `if IsWindowFullscreen()` / `== false` (see also: no `!` operator — entry 5).

2. **A parameter's type is inferred from its call sites — the first caller wins.** `hud_btn(x, y, w, h, label, lit, dis)` inferred `lit` as `num` because early call sites passed `paused` (a num); later passing `vfire == 2` (a bool) failed with `type mismatch for 'lit' in "hud_btn": num vs bool`. Pick ONE convention per parameter and convert at the call site:

```mfl
func b2n(b) (v) { if b { v = 1 } else { v = 0 } }
hud_btn(x, y, w, h, "FIRE", b2n(vfire == 2), 0)
```

Consequences: design small helpers so flag params are always `num` (0/1) or always `bool` — mixing them across call sites is a compile-time failure, not a warning.

## Request-scoped strings die with the request — never store them in globals

Observed in machin-anvil (anvil-serve). A metrics registry stored label strings
built inside a request handler (`"anvil_lane_requests_total{expert=\"" + expert + "\"}"`)
in a global `[]string`. The next requests recycled the request arena, so the
stored keys silently corrupted into other request bytes (`81.0\nAccept: */*…`),
and the compose-at-read path segfaulted on a wild length.

Fix pattern: store NUMBERS only in globals; keep a bounded index (lane/ep index)
per request, and compose label strings at read time from startup-stable names
(`env`-parsed lists, literals). Anything allocated inside an HTTP request
handler must be treated as freed when the handler returns.

## `:=` is function-scoped — a same-name/different-type redeclaration is a type error, not shadowing

Observed in machin-game-demo-nanite. `:=` binds for the WHOLE function body,
not the enclosing block. Reusing a name in a nested scope with a different
type fails typecheck even though it "looks" block-local:

```mfl
func f() {
    c := g_cl[i]          // c : Cluster
    ...
    while ... {
        c := gt[t]        // WRONG — c was already bound as Cluster fn-wide
        ...
    }
}
```

Rename the inner binding (`ra`/`rb`/`rc`) or reuse `c = ...` only when the
type matches. Same class of bug as gotcha #2 (named-return shadowing) but the
general rule: one name = one type per function, first `:=` wins.

## Type errors now name function + expression + file:line (fixed via #676)

Historically (pre-#676), inference failures inside a deeply-called function
could surface as a bare `type mismatch: int vs struct` with **no file/line**,
and `machin encode` wouldn't say which `.src` file a function came from —
forcing stub-and-re-encode bisection.

Fixed: constraints carry their enclosing function, so errors now read

```
type mismatch in "nt_simplify_group": num vs string — from c + k — at build.src:42
```

- `in "fn"` — the function that generated the constraint (anonymous slots
  like builtin args/returns have no variable name, so the fn is the anchor)
- `— from <expr>` — the expression that produced the conflicting type
- `— at file:line` — decl-level position, correct per-file in multi-file
  `encode`/`check` compositions; absent for packed `.mfl` input

`machin check --json` reports the same info in structured `decl`/`line`
fields. If you still see a bare mismatch, it's from a global initializer
(`var x = ...` runs outside any function) — the `— from` clause still
points at the expression.

## `poke_*`/`peek_*` stores are aliasing barriers — snapshot hot globals into locals

Native builds compile with `-O2 -fno-strict-aliasing -fwrapv` (required for
the raw-memory builtins' type-punning). Consequence: a `poke_i32`/`poke_u8`
store inside a hot loop may alias *anything*, so the C compiler must reload
every global — slice headers' `.data` pointers, camera/basis scalars — after
each store. In a per-pixel rasterizer loop that meant ~25 global loads per
pixel instead of register-resident values.

Fix at the MFL level: copy read-only globals to **locals** at function top.
A local's address never escapes, so points-to analysis still proves the
`poke_*` store can't touch it even without strict aliasing:

```mfl
func nt_raster_tri(i0,i1,i2) {
    l_zb := g_zbuf      // slice header copy — same data, stack-local header
    l_fb := g_fb
    l_cx := cam_x       // scalar snapshots
    ...
    // pixel loop uses l_zb[idx], l_cx, ... — globals untouched inside
}
```

Measured on the nanite demo (448x252 software rasterizer): ~8ms → ~7ms main
pass (~12%), fps 58 → 60 cap. Write-mostly counters can stay global. The same
applies to any `peek_*` in a read loop.

Related: `machin build` hardcodes `-O2` — there is **no CFLAGS/opt-level
override** (only `CC`). `-O3 -march=native` measured ~10-20% faster on the
same generated C. Gap worth an upstream knob (`MACHIN_CFLAGS` or `--opt`).

## `machin optimize` works but only on small functions

`machin optimize <file.mfl>` proposes + oracle-proves rewrites. On the
nanite demo it proved exactly one: `nt_pack` mul→shift (cost 13→7, -46%).
Every complex function (rasterizer, DAG builder) reports "inconclusive —
not certifiable" — the equivalence oracle can't handle them. Useful for
leaf helpers; don't expect it to touch hot loops.

## AoS vs SoA is codegen-neutral — `[]Vert` won't beat parallel arrays

Micro-benchmark on the nanite demo's vertex data (100k elements, 60×100k
iterations, `-O2 -fno-strict-aliasing`): parallel `[]float` arrays vs a
`[]Vert` cstruct slice with `.x/.y/.z` field access through the index —
**within noise of each other** (~20-22ms both ways, identical accumulators).
GCC emits equivalent loads either way; field access through `vs[j].x`
compiles fine in both compilers. So the parallel-array pattern
(`g_px/g_py/g_pz/...`) isn't a perf liability — a `[]Vert` refactor is a
cleanliness choice, not a speed one. Don't refactor hot data for perf
reasons alone.

## Selfhost compiler: #678 FIXED (was: make-slice + friends parse gaps)

`selfhost/mfl-cgen` previously failed `(parse-error)` on `make([]T, n)`
and `(check-error)` on the nanite demo. Fixed on branch
`selfhost-makeslice-678` (machin repo): `parse_make` gained a `[` branch
emitting `K_MAKESLICE` (s = "[]T", a = len, b = cap|-1), threaded through
checkgen (`type_slot` → slice slot, len/cap paired to int), the capture
scan, alias analysis, and cgen (`mfl_make_slice(len, cap, sizeof(ect))`).

The same dogfood pass closed three more selfhost gaps:
- **`<-` ambiguity** (parser.go issue #208): `x < -1` tightens to `x<-1`
in canonical .mfl; the lexer emits one `<-` token. Selfhost now ports
`parse_binary_from`'s reinterpret-as-`<`-plus-unary-`-` rule AND
`parse_expr_for_stmt` (send statements / select send cases keep the `<-`).
Without the for-stmt variant, `ch <- v` gets eaten as `ch < -v` — a real
regression caught by verify-cgen's chan cases.
- **Float exponents**: `1e-30` lexed as `1` + ident. `_` digit separators
stay deferred on purpose — `parse_int`/`parse_float` don't strip them,
so lexing `1_000` would silently produce 1 (a loud parse-error is better).
- **sort/sort_by builtins**: were entirely absent from `gen_builtin`.
Ported checker cases + `mfl_sort_copy` emission + per-elem-type
`mfl_ltby_N` closure bridges (spliced before globals, matching the
reference's sortFns position).

Verified end-to-end: `mfl-cgen --full nanite.mfl` → gcc → working demo
binary. Gates green: verify-cgen 415/0 (+4 new regression cases h14-h17),
verify-parse, verify-fixpoint (byte-identical self-compile), verify-check
{,2,3}, verify-closures. Known remaining selfhost divergence: funclit C
names (`mfl_$lambda_N` vs Go's `mfl_lambda_N`) — pre-existing, cosmetic.

## `--target windows` deps must be UCRT, not msvcrt (zig is UCRT-only)

`zig cc -target x86_64-windows-gnu` links against **UCRT** (its bundled
mingw-w64 ships `ucrt_*.obj`). Any prebuilt mingw library you point
`MACHIN_WIN_OPENSSL`/`MACHIN_WIN_SODIUM` at MUST be built for UCRT —
msys2's **ucrt64** environment (`mingw-w64-ucrt-x86_64-*` packages), NOT
the default `mingw64` environment (`mingw-w64-x86_64-*`).

The failure mode is nasty: msvcrt-built `.a` files compile fine but fail
at link with `undefined symbol: __declspec(dllimport) _vsnprintf` — the
objects carry dllimport attributes for msvcrt.dll that zig's UCRT libc
can't satisfy. Verified 2026-11: ucrt64 OpenSSL 3.6.5 + libsodium 1.0.22
static archives link clean and the resulting .exe runs correctly on real
Windows. Gotcha within the gotcha: msys2 packages ship BOTH
`libfoo.dll.a` (import lib) and `libfoo.a` (static) — for a self-contained
.exe keep only the static `.a` in the `lib/` dir you point at, or the
binary gains DLL dependencies that won't exist on the target machine.

## Boolean verification helpers must propagate failure

A helper that returns `false` without printing can produce a silent, successful
process exit if its caller ignores the result. This happened in pixel-town-world:
a collision-test search assumed every city had a dry building near the center;
a wet city violated that fixture assumption and the helper returned early.

```mfl
if verify_scene() == false { println("FAIL: scene verification"); exit(1) }
println("PASS: scene verification")
```

Do not infer a compiler dead-call bug from absent output. The earlier claim that
`unused := effect()` drops side effects was disproved on machin 0.142.0 using
both direct `run` and `encode | run`: an effect that prints and increments a
global executes even when its return binding is unused. Check early returns,
fixture coverage, stdout and exit status before filing an optimizer issue.

## From a deterministic software-rendered engine (machin-engine, games/planet; machin 0.153, 2026-12-30)

Found building a CPU-only planet renderer (~15k lines MFL, multi-threaded, Windows desktop app, frames verified by hash across machines). Each item cost real time.

### A struct kept outside `arena {}` whose slices were built inside it points at freed memory
A long-running HTTP server keeps game state in a struct declared outside the request loop. Int fields survive; **slice fields become garbage after the first request** (huge numbers, flicker). A CLI test of the same code never fails because it uses no `arena`. Package `var`s are promoted to the main arena on assignment, so round-trip each slice field through a global before the block ends:
```mfl
var g_en = []int{}
arena {
    cs = step(cs, ...)
    g_en = cs.en     // copies into the main arena
    cs.en = g_en     // the struct now points at the promoted copy
}
```
Test it: hash the full state in the CLI and return the same hash in a response header from the server (`X-Hash`); a test that replays the same inputs through both fails at once when the four lines are removed.

### Release builds wrap on integer overflow and read past slices silently: run `--safe` (also `--target windows --safe`) before trusting new code
Two bugs the Linux release build hid, caught by `machin build --safe` (and by a Windows release exe dying with an access violation, 0xC0000005):
- `slot := (key * 2654435761) & 65535` with a 47-bit `key` overflows int64 (`panic: integer overflow (*)`). Reduce first: `(key % 1000003) * 40503`.
- A refactor left `while e < st + SPN() * SPN()` where the run length was a parameter: the loop read beyond the end of a slice (`index out of range [2071068] with length 2071068`). Release builds just return garbage.
Rule: every new program gets a `--safe` run in its test script.

### Do not pass a struct by value to `go fn(...)`; pass numbers, channels and share through globals
`go draw_worker(cam, w, h, ...)` with `cam` a struct of floats arrived garbled in the worker (the image came out black with only the stars). Ints/floats/channels are fine. Put the struct in a global `[]float` (write it with `cam_store`, rebuild it with `cam_load` inside the worker). Element writes to a global slice from different goroutines at disjoint indices are fine and are how to parallelise fills; do not `append` from workers.

### `append` growth and re-created slices leave garbage in the main arena: preallocate fixed pools
Warning seen: `goroutine arena passed 1024 MB with no arena { } block active`. Cause: caches that grew by `append` (each doubling leaves the old array behind) and were "reset" by assigning a new `[]float{}` (every reset re-grew them). Fix: `make([]float, n)` once (also `make([]int, n)`; 5M elements is instant), keep counters, reuse slots with least-recently-used eviction, never reallocate. Bonus: the 700 ms frame stalls that looked like "cache misses" were whole-cache resets; pools removed them.

### Time phases with `mono_ns()`, flush logs with `join` on a goroutine
- `mono_ns()` (monotonic ns) works on Linux and the Windows target; `now_ms()` is too coarse for a 16 ms frame. Keep per-phase ns in a global `[]int`, write one CSV row per frame, and look at percentiles and the worst frames (a 20-line python script is enough). Include a *wall time between frames* column: stalls outside your timed phases (a log flush, the OS) only show up there.
- Building the CSV with `out = out + row + "\n"` in a loop is O(n²): at 5,000 rows it froze the app for a quarter of a second every 600 frames and the "spike" was the tracer itself. Use `join(rows, "\n")` and run the write from `go trace_flush_bg(...)` guarded by a flag. (The sleep builtin is `sleep(ms)`, not `sleep_ms`.)

### Parallel rendering that gives the same pixels for any thread count
Private depth/id buffers per thread, then merge keeping the nearest depth and, on a tie, the lowest splat index; make every comparison `z < zb || (z == zb && id < ib)` in the draw too, so the result is independent of order and thread count. Reserve cache slots serially (stable indices), fill them in parallel (each brick is a pure function of its key). Verify with a test that hashes the frame at 1, 2, 4 and 8 threads.

### `append` on a package variable inside a loop leaks the whole slice every time: 10 MB a frame, 11 GB in minutes (machin-engine, 2026-12-30)
`g_runs = append(g_runs, x)` in code that runs once per frame (run lists, pending lists, trace rows). Every assignment to a package variable copies the slice into the main arena, which is only reclaimed when the main goroutine exits, and the copy is O(n): with a few thousand entries per frame that was ~9.4 MB per frame and a server that grew to 11 GB, swapped the host and was killed. The CLI never showed it because a run ends; `MFL_ARENA_WARN_MB` warned (`goroutine arena passed 1024 MB`) and was ignored.
Fix: allocate once (`make([]int, N)`), keep a counter in a one-element global (`var n = []int{0}`), write by index (`a[n[0]] = x; n[0] = n[0] + 1`), reset by zeroing the counter; replace `sort()` (returns a new slice) with an in-place sort on the same arrays; put per-request string building in an `arena { }` block (element writes to global slices are fine inside it). Find the culprit by looping each stage of the frame separately and printing VmRSS from `/proc/self/status` (`read_file("/proc/self/status")`), and keep a test that fails if 400 frames grow the resident size by more than a few MB. Run servers under `systemd-run --scope -p MemoryMax=3G -p MemorySwapMax=0`.
