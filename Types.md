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