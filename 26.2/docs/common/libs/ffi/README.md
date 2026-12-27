---
description: Foreign Function Interface - call C libraries from Lua
icon: code
---

# FFI

The FFI (Foreign Function Interface) library allows calling C functions from Lua, working with C data structures, and loading native libraries.

```lua
local ffi = require("ffi")
```

## Registered Types

The following types are available in the type registry:

Basic types include `void`, `bool`, `char`, `short`, `int`, `long`, `long long`, unsigned integers, `float`, `double`, `size_t`, `ptr` and `uintptr_t`. Fixed-width types include `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t` and `uint64_t`.

Use `int64_t` for exactly eight bytes. C `long` follows the platform and occupies four bytes on Windows. Lua numbers can lose precision for large 64-bit integers.

---

## Functions

### `ffi.cdef(def)`

Declare structs, unions, type aliases and function prototypes in dependency order.

**String syntax** (recommended for structs and functions):

```lua
-- A nested struct must already be declared
ffi.cdef([[
    struct Point { int x; int y; };
    struct Entity { int id; float health; char name[32]; bool is_alive; };
]])

-- Function signatures (for use with loaded libraries)
ffi.cdef([[
    void* malloc(size_t size);
    void free(void* ptr);
]])
```

Both `struct Point` and `Point` refer to the named struct. Anonymous typedefs such as `typedef struct { float x, y; } Vec2;` also work. Fields may include previously defined structs and fixed-length arrays. The layout includes native padding between fields and at the end of the struct.

**Table syntax** (for structs with packed/union options):

```lua
-- Note: `name` goes INSIDE the config table, first arg is nil
ffi.cdef(nil, {
    name = "MyStruct",
    layout = {
        {"x", "int"},
        {"y", "int"}
    },
    packed = false,
    union = false
})
```

---

### `ffi.load(name)`

Load a native shared library.

**Parameters:**
* `name` (string) — library name (e.g., `"c"`, `"mylib"`).

**Returns:** library object whose methods are called by name.

```lua
ffi.cdef("int myFunction(int value);")
local mylib = ffi.load("mylib")
local result = mylib.myFunction(42)
```

### Calling C functions

Declare the exact C prototype before calling a symbol on a loaded library or `ffi.C`. A mismatched native declaration can crash the game. Calls without a declaration retain the legacy behavior of passing cdata as addresses and treating results as pointers.

| C declaration | Lua behavior |
|---|---|
| `Point p` | Pass matching cdata by value. Changes in C affect only the copy. |
| `Point *p` | Pass cdata by address. Writes in C change the original. Use `nil` for NULL. |
| `const char *s` | A Lua string supplies a temporary UTF-8 string for this call. |
| `Point` return | Receive an independent cdata value. Pointer fields still reference the original targets. |
| `Point *` return | Receive a pointer or `nil`. Use `ffi.cast("Point", ptr)` to read the fields. |
| `void` return | Receive `nil`. |

Keep the owner of any referenced memory alive while C or Lua uses its address. Use a persistent buffer if C retains a string.

Fixed prototypes require the exact argument count, including zero for `(void)`. A trailing `...` allows extra arguments within JVM and native ABI limits. Extra Lua integers and booleans become C `int`, fractional numbers become `double`, and strings, `nil` and pointer cdata become pointers. Struct cdata passes by value. Use `ffi.cast("ptr", p)` to pass its address in the variadic part. Use a fixed-signature C wrapper if the inferred types differ from those expected by the function.

See [the C and Lua examples](examples.md) for a call mixing multiple structs and scalar arguments.

---

### `ffi.new(type, count)`

Allocate memory for a C type.

**Parameters:**
* `type` (string) — registered type name.
* `count` (number, optional) — array element count.

**Returns:** cdata object

```lua
-- Single struct
local point = ffi.new("Point")
point.x = 10
point.y = 20

-- Zero-based indexing also works for inline arrays and primitive buffers.
local base = ffi.new("Point", 3)
base[0].x = 1
base[1] = point
print(base[1].y) -- 20
```

---

### `ffi.cast(type, ptr)`

Cast a pointer to a different type.

**Parameters:**
* `type` (string) — must be one of the registered types (basic types or struct types). Only `"ptr"` is available as a generic pointer type. Do **NOT** use `"int*"`, `"char*"`, `"Point*"` — these are not in the registry.
* `ptr` (cdata) — pointer to cast.

**Returns:** cdata object

```lua
-- Cast to generic pointer (always works)
local genericPtr = ffi.cast("ptr", myStruct)

-- Cast back (also works)
local backToStruct = ffi.cast("Point", genericPtr)
```


---

### `ffi.sizeof(type)`

Get the size of a C type in bytes.

**Parameters:**
* `type` (string, ctype, or cdata).

**Returns:** number

```lua
print(ffi.sizeof("int"))     -- 4
print(ffi.sizeof("Point"))   -- 8 after the declaration above
print(ffi.sizeof("ptr"))     -- 8 (on 64-bit)
```

---

### `ffi.string(ptr, len)`

Convert C memory to a Lua string.

**Parameters:**
* `ptr` (cdata) — pointer or buffer.
* `len` (number, optional) — explicit length (omit for null-terminated).

**Returns:** string

```lua
-- Null-terminated string
local buf = ffi.new("char", 64)
ffi.copy(buf, "Hello from C!")
print(ffi.string(buf))     -- "Hello from C!"

-- Explicit length
print(ffi.string(buf, 5))  -- "Hello"

-- String from struct field
local ent = ffi.new("Entity")
ffi.copy(ent.name, "PlayerOne")
print(ffi.string(ent.name))  -- "PlayerOne"
```

---

### `ffi.copy(dest, src, len)`

Copy memory between cdata objects, or from a Lua string to cdata.

**Parameters:**
* `dest` (cdata) — destination.
* `src` (cdata or string) — source.
* `len` (number, optional) — bytes to copy (defaults to source string length for strings, 1024 for cdata).

```lua
-- Struct copy
local src = ffi.new("Point"); src.x = 42; src.y = 99
local dst = ffi.new("Point")
ffi.copy(dst, src, ffi.sizeof("Point"))

-- String into buffer
local buf = ffi.new("char", 16)
ffi.copy(buf, "TEST_DATA")
```

---

### `ffi.fill(dest, len, value)`

Fill memory with a byte value.

**Parameters:**
* `dest` (cdata) — destination.
* `len` (number) — bytes to fill.
* `value` (number, optional) — byte value (0–255, default 0).

```lua
local buf = ffi.new("char", 16)
ffi.fill(buf, 16, 0x41)  -- fill with 'A'
print(ffi.string(buf, 10))
```

---

### `ffi.callback(prototype, callback, extraTypes)`

Create a C-callable callback from a Lua function.

**Parameters:**
* `prototype` (string) — C function signature (e.g., `"int(int, ptr)"`).
* `callback` (function) — Lua function to wrap.
* `extraTypes` (string array) — required for a prototype ending in `...`. Omit for fixed prototypes.

**Returns:** cdata (callback pointer), passable to native functions.

```lua
local cb = ffi.callback("void(int, ptr)", function(eventId, namePtr)
    local name = ffi.string(namePtr)
    print("Event:", eventId, name)
end)

-- Pass to native library:
-- mylib.register_event_handler(cb)
```

Declare parameters in the order expected by C. Use `int(void)` or `int()` for zero parameters. The argument count is limited by the JVM and native ABI. A Lua handler may use `function(...)` to receive all declared values.

* Declare struct types with `ffi.cdef` first. A struct passed by value becomes independent cdata that Lua can keep. A pointer arrives as cdata or `nil` for NULL. Use `ffi.cast("Point", ptr)` to access a pointed-to struct while it is valid.
* The first Lua result becomes the C return value. Return matching cdata for a struct, a number or boolean for a scalar, and a live pointer or `nil` for a pointer. A `void` callback ignores results.
* Keep the callback cdata reachable until the library has stopped calling it. Unregister persistent callbacks before unloading the script. Keep the owner of any returned pointer alive for as long as C uses it.
* A Lua error or incompatible result is logged. C receives zero, false, NULL or a zero-filled struct according to the return type.

See [the callback example](examples.md#passing-and-returning-structs-in-a-callback) for a callback that returns a struct.

#### Variadic C callbacks on x86-64

For `...`, pass a dense list of the extra argument types when creating the callback. Use `{}` if C supplies only the named parameters. The FFI applies the C default promotions to the extra arguments. A `float` travels as a `double`, and booleans and 8-bit and 16-bit integers travel as `int`. Lua receives booleans as booleans.

```lua
local cb = ffi.callback("double(int, ...)", function(count, x, y)
    return (x + y) / count
end, {"float", "double"})
```

Every call to this pointer must match the same list. C does not transmit a type list or an argument count with `...`. An incorrect declaration can crash the process. If the count or types change between calls, use a C wrapper that reads `va_list` and passes a count and buffer to a fixed callback.

See [a variadic callback with structs](examples.md#variadic-callback-with-structs) and [a C wrapper for changing argument counts](examples.md#changing-the-argument-count-between-calls).

---

### `ffi.gc(cdata, finalizer)`

Set a garbage collection finalizer for a cdata object.

**Parameters:**
* `cdata` (cdata) — object to finalize.
* `finalizer` (function or nil) — called when GC collects the object. Pass `nil` to remove finalizer.

```lua
local managed = ffi.new("Point")
managed.x = 777
ffi.gc(managed, function(ptr)
    print("Cleaning up Point(", ptr.x, ptr.y, ")")
end)
```

---

### `ffi.typeof(type)`

Get a ctype descriptor object.

**Parameters:**
* `type` (string or cdata).

**Returns:** ctype with fields: `name`, `size`, `alignment`.

```lua
local t = ffi.typeof("int")
print(t.name, t.size, t.alignment)  -- "int", 4, 4
```

---

### `ffi.metatype(type, metatable)`

Attach a Lua metatable to all objects of a given ctype.

**Parameters:**
* `type` (string or ctype) — the ctype name.
* `metatable` (table) — Lua metatable (supports `__tostring` etc.).

**Returns:** string (type name)

```lua
local mt = {
    __tostring = function(self)
        return string.format("Point(%d, %d)", self.x, self.y)
    end
}
ffi.metatype("Point", mt)

local p = ffi.new("Point"); p.x = 5; p.y = 15
print(tostring(p))  -- "Point(5, 15)"
```

---

### `ffi.os`

Platform identifier string.

**Returns:** `"Windows"`, `"Linux"`, `"OSX"`, or `"BSD"`

```lua
print(ffi.os)  -- e.g., "Linux"
```

---

### `ffi.C`

Look up symbols in the current process. Available symbols depend on the platform.

```lua
ffi.cdef("void *malloc(size_t size); void free(void *ptr);")
local alloc = ffi.C.malloc(1024)
-- ... use alloc ...
ffi.C.free(alloc)
```

---

## Complete Examples

### Working with Structures

```lua
local ffi = require("ffi")

-- Define named structs
ffi.cdef([[
    struct Point { int x; int y; };
    struct Entity { int id; float health; char name[32]; bool is_alive; };
]])

-- Create and access structs
local p = ffi.new("Point")
p.x = 10; p.y = 20
print("Point:", p.x, p.y)

-- Struct arrays via pointer arithmetic
local arr = ffi.new("Point", 3)
arr.x = 1; arr.y = 2
(arr + 1).x = 3; (arr + 1).y = 4
(arr + 2).x = 5; (arr + 2).y = 6
print("Element 2:", (arr + 2).x, (arr + 2).y)

-- Struct copy
local dst = ffi.new("Point")
ffi.copy(dst, arr, ffi.sizeof("Point"))

-- String fields
local ent = ffi.new("Entity")
ffi.copy(ent.name, "PlayerOne")
print("Name:", ffi.string(ent.name))
```

### Working with Callbacks

```lua
local ffi = require("ffi")
local lib = ffi.load("test.dll")

local function eventHandler(id, namePtr)
    local name = ffi.string(namePtr)
    print("Event:", id, name)
    return 0
end

local cb = ffi.callback("int(int, ptr)", eventHandler)
-- Pass 'cb' to a native function expecting a callback
```

### Working with Memory

```lua
local ffi = require("ffi")

-- Allocate and fill
local buf = ffi.new("char", 64)
ffi.copy(buf, "Hello FFI!")
ffi.fill(buf + 10, 6, 0x41)  -- fill bytes 10-16 with 'A'

-- Read as string
local text = ffi.string(buf)

-- Generic pointer casting (use "ptr", not "char*"!)
local ptr = ffi.cast("ptr", buf)
```

### Metatypes for Custom Behavior

```lua
local ffi = require("ffi")

ffi.cdef([[ struct Vec2 { float x; float y; }; ]])

ffi.metatype("Vec2", {
    __add = function(a, b)
        return ffi.new("Vec2")  -- custom addition
    end,
    __tostring = function(self)
        return string.format("(%.1f, %.1f)", self.x, self.y)
    end
})

local v = ffi.new("Vec2"); v.x = 1.5; v.y = 2.5
print(tostring(v))  -- "(1.5, 2.5)"
```

## Known Limitations

* Pass packed structs and records containing them by pointer.
* The declaration parser accepts a subset of C. Enum definitions, bitfields, inline nested definitions and function pointer typedefs require simpler declarations or a C wrapper.
* Variadic callbacks require x86-64 and a known sequence of extra argument types.
