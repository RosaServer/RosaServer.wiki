# Globals
Documentation on all RosaServer globals and types is maintained here:

https://github.com/RosaServer/RosaServerCore/blob/master/.meta/template/globals.lua
https://github.com/RosaServer/RosaServerCore/blob/master/.meta/template/types.lua

The Lua state has access to every standard 5.1 library, and [all extensions from moonjit](https://github.com/moonjit/moonjit/blob/master/doc/extensions.md).

# Types
Documentation on the members and methods of every type is maintained here:

https://github.com/RosaServer/RosaServerCore/blob/master/.meta/template/types.lua

**Note:**
- 🔒 = read-only value, trying to set this will throw an error.
- Type? = this value can be nil.
- Methods must always have themselves passed as the first argument, i.e. `player:update()` and not `player.update()`

## Vector Operators
Operator | Details
--- | ---
**Vector** + **Vector** | Returns a new vector, the sum of two vectors.
**Vector** - **Vector** | Returns a new vector, the difference of two vectors.
**Vector** * number | Returns a new vector multiplied by a scalar value.
**Vector** * **RotMatrix** | Returns a new vector rotated around a 3x3 rotation matrix.
**Vector** / number | Returns a new vector divided by a scalar value.
-**Vector** | Returns a new vector with all parts negated.

# Sounds
See `event.sound` and the `EventSound` hook.

Decimal | Description
--- | ---
8 | Car engine
10 | Tire drift
11-18 | Ricochet
19-20 | Car crash
21-22 | Bullet hit body
23-24 | Bullet hit metal
25 | Glass break
27 | Phone ring
28-37 | Phone buttons (0-9)
38 | Phone busy signal
39 | Magazine load
40 | Bullet shell bounce
41 | Gear shift
42 | Helicopter
43-46 | Train (different variations)
47 | Factory whistle
48 | Explosion
49 | Computer dialup
50 | Computer drive