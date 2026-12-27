# Examples

## Passing and returning structs by value

Export these functions from a shared library named `geometry`.

```c
#include <stdarg.h>

typedef struct { float x, y; } Point;
typedef struct { Point center; double radius; int id; } Circle;

Circle circle(Point a, Point b, float dx, float dy, double radius, int id) {
    Point center = { (a.x + b.x) / 2 + dx, (a.y + b.y) / 2 + dy };
    Circle result = { center, radius, id };
    return result;
}

Point sum_points(int n, ...) {
    Point p = { 0, 0 };
    va_list args;
    va_start(args, n);
    for (int i = 0; i < n; ++i) {
        Point next = va_arg(args, Point);
        p.x += next.x;
        p.y += next.y;
    }
    va_end(args);
    return p;
}
```

```lua
local ffi = require("ffi")
ffi.cdef[[
    typedef struct { float x, y; } Point;
    typedef struct { Point center; double radius; int id; } Circle;
    Circle circle(Point a, Point b, float dx, float dy, double radius, int id);
    Point sum_points(int n, ...);
]]
local lib = ffi.load("geometry")
local a, b = ffi.new("Point"), ffi.new("Point")
a.x, a.y = 2, 4
b.x, b.y = 6, 8
local c = lib.circle(a, b, 1, 2, 3.5, 42)
assert(c.center.x == 5 and c.center.y == 8)
assert(c.radius == 3.5 and c.id == 42)
local sum = lib.sum_points(3, a, b, c.center)
assert(sum.x == 13 and sum.y == 20)
```

The first argument of `sum_points` tells C how many values to read. Lua cannot verify that count against the variadic arguments.

## Working with structures

```cpp
#include <iostream>
#include <cstring>

struct Player {
    int id;
    float health;
    char name[32];
};

extern "C" {
    // Функция заполняет структуру данными
    void init_player(Player* p, int id, float hp, const char* name) {
        if (!p) return;
        p->id = id;
        p->health = hp;
        
        strncpy(p->name, name, 31);
        p->name[31] = '\0';
    }

    void print_player(Player* p) {
        if (p) {
            std::cout << "[C++] Player: " << p->name << " | ID: " << p->id << " | HP: " << p->health << std::endl;
        }
    }
}

```

```lua
local ffi = require("ffi")

ffi.cdef([[
    struct Player
    {
        int id;
        float health;
        char name[32];
    };
    void init_player(Player *p, int id, float hp, const char *name);
    void print_player(Player *p);
]])

local my_lib = ffi.load("test.dll")

local player = ffi.new("Player")

my_lib.init_player(player, 777, 100.0, "NekiPlay_User")

ffi.copy(player.name, "New_Nickname")

local name_from_c = ffi.string(player.name)
print("[Lua] Имя игрока из памяти: " .. name_from_c)

my_lib.print_player(player)

player.health = 50.5
print(string.format("[Lua] ID: %d, HP: %.1f", player.id, player.health))

```

## Passing and returning structs in a callback

Export `apply_points` from the `geometry` library. The C function calls Lua with five arguments and returns the resulting point.

```c
typedef struct { float x, y; } Point;
typedef Point (*Transform)(Point, Point, float, float, int);

Point apply_points(Transform fn, Point a, Point b) {
    return fn(a, b, 2.0f, 3.0f, 7);
}
```

```lua
local ffi = require("ffi")
ffi.cdef[[
    typedef struct { float x, y; } Point;
    Point apply_points(ptr fn, Point a, Point b);
]]
local lib = ffi.load("geometry")
local transform = ffi.callback("Point(Point, Point, float, float, int)",
    function(a, b, sx, sy, id)
        assert(id == 7)
        a.x = (a.x + b.x) * sx
        a.y = (a.y + b.y) * sy
        return a
    end)

local a, b = ffi.new("Point"), ffi.new("Point")
a.x, a.y = 1, 2
b.x, b.y = 3, 4
local result = lib.apply_points(transform, a, b)
assert(result.x == 8 and result.y == 18)
assert(a.x == 1 and a.y == 2)
```

## Variadic callback with structs

On x86-64, export `scale_sum` from `geometry`. This callback always receives two points and a scale after the named parameter.

```c
typedef struct { float x, y; } Point;
typedef Point (*Reducer)(int count, ...);

Point scale_sum(Reducer fn, Point a, Point b) {
    return fn(2, a, b, 0.5f);
}
```

```lua
local ffi = require("ffi")
ffi.cdef[[
    typedef struct { float x, y; } Point;
    Point scale_sum(ptr fn, Point a, Point b);
]]
local lib = ffi.load("geometry")
local cb = ffi.callback("Point(int count, ...)", function(count, a, b, scale)
    assert(count == 2)
    a.x = (a.x + b.x) * scale
    a.y = (a.y + b.y) * scale
    return a
end, {"Point", "Point", "float"})

local a, b = ffi.new("Point"), ffi.new("Point")
a.x, a.y = 1, 2
b.x, b.y = 5, 8
local result = lib.scale_sum(cb, a, b)
assert(result.x == 3 and result.y == 5)
```

The list describes only the arguments after `count`. C promotes the scale to `double`. Each invocation of `cb` must use this same sequence.

## Changing the argument count between calls

When C controls the count at runtime, collect the arguments in C using `va_list`. This example uses a fixed Lua callback that accepts a count and a temporary array of points. The caller supplies the count, and all unnamed arguments must be points.

```c
#include <stdarg.h>
#include <stdlib.h>
typedef struct { float x, y; } Point;
typedef double (*Sum)(int, const Point *);

static double collect(Sum fn, int n, ...) {
    Point *points = calloc(n, sizeof(Point));
    if (!points) return 0;
    va_list args;
    va_start(args, n);
    for (int i = 0; i < n; ++i) points[i] = va_arg(args, Point);
    va_end(args);
    double result = fn(n, points);
    free(points);
    return result;
}

double run_sums(Sum fn) {
    Point a = {1, 2}, b = {3, 4};
    return collect(fn, 1, a) + collect(fn, 3, a, b, b);
}
```

```lua
local ffi = require("ffi")
ffi.cdef[[
    typedef struct { float x, y; } Point;
    double run_sums(ptr fn);
]]
local lib = ffi.load("geometry")
local cb = ffi.callback("double(int, const Point *)", function(n, ptr)
    local points = ffi.cast("Point", ptr)
    local sum = 0
    for i = 0, n - 1 do sum = sum + points[i].x end
    return sum
end)
assert(lib.run_sums(cb) == 8)
```

Only read the array inside the callback. The C wrapper frees it after each call.

## Callbacks

```cpp
#include <iostream>

typedef int (*MyCallback)(int, const char*);

extern "C" {
    void run_event_loop(int count, MyCallback callback) {
        std::cout << "[C++] Запуск цикла событий..." << std::endl;

        for (int i = 1; i <= count; ++i) {
            char buffer[32];
            snprintf(buffer, sizeof(buffer), "Событие №%d", i);

            // Вызываем колбэк из C++
            std::cout << "[C++] Вызываю колбэк с i=" << i << std::endl;
            int response = callback(i, buffer);

            std::cout << "[C++] Lua ответила: " << response << std::endl;
        }

        std::cout << "[C++] Цикл завершен." << std::endl;
    }
}
```

```lua
local ffi = require("ffi")

local lib = ffi.load("test.dll")

local function my_event_handler(event_id, event_name_ptr)
    local name = ffi.string(event_name_ptr)

    print(string.format("[Lua] Получено: ID=%d, Name='%s'", event_id, name))

    if event_id % 2 == 0 then
        return 1 -- "OK"
    else
        return 0 -- "Skip"
    end
end

local callback_ptr = ffi.callback("int(int, ptr)", my_event_handler)

print("[Lua] Начинаем работу с C++...")
lib.run_event_loop(3, callback_ptr)

print("[Lua] Программа завершена.")

```

## Callback with structure

```cpp
#include <iostream>
#include <cstring>

// Наша структура
struct Entity {
    int id;
    int level;
    float health;
};

typedef void (*EntityProcessor)(Entity*);

extern "C" {
    void process_entity_from_c(EntityProcessor callback) {
        if (!callback) return;

        Entity myEntity;
        myEntity.id = 42;
        myEntity.level = 10;
        myEntity.health = 100.0f;

        std::cout << "[C++] Передаю сущность (ID: " << myEntity.id << ") в Lua..." << std::endl;

        callback(&myEntity);
        
        std::cout << "[C++] После Lua: HP = " << myEntity.health << ", Level = " << myEntity.level << std::endl;
    }
}

```

```lua
local ffi = require("ffi")

ffi.cdef([[
    struct Entity {
        int id;
        int level;
        float health;
    }
]])

local lib = ffi.load("test.dll")

local function my_callback_logic(entity_ptr)
    local entity = ffi.cast("Entity", entity_ptr)

    print("[Lua Callback] Получена сущность:")
    print("    ID: " .. entity.id)
    print("    Level: " .. entity.level)
    print("    HP: " .. entity.health)

    entity.health = entity.health - 25.5
    entity.level = entity.level + 1

    print("[Lua Callback] Данные изменены.")
end

local callback = ffi.callback("void(ptr)", my_callback_logic)

lib.process_entity_from_c(callback)

print("[Lua] Завершено.")

```
