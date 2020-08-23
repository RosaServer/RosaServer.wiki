The lua state has access to every standard 5.1 library, including [LuaJIT's ffi and jit](http://luajit.org/extensions.html).

`server` gives access to the one instance of the **Server** type.

# Global Functions

## 🌎flagStateForReset
Calling this will completely recreate the Lua state at the start of the next logic tick, and call lua/main.lua again.

## 🌎Vector
- **Vector**(), returns new **Vector**
- **Vector**(float x, float y, float z), returns new **Vector**

## 🌎RotMatrix
- **RotMatrix**(float x1, float y1, float z1, float x2, float y2, float z2, float x3, float y3, float z3), returns new **RotMatrix**

# 🌎http
## http.get
- **http.get**(string host, int port, string path, table headers, string identifier)

Sends an HTTP GET request asynchronously.
```lua
http.get('www.google.com', 80, '/', {}, 'myRequest')
```

The response is sent to the `HTTPResponse` hook. If the request timed out, the `response` table is nil.
```lua
response.status = int
response.body = string
response.headers = table
```

## http.post
- **http.post**(string host, int port, string path, table headers, string body, string contentType, string identifier)

Sends an HTTP POST request asynchronously.
```lua
http.post('www.google.com', 80, '/', {}, '{"foo":"bar"}', 'application/json', 'myRequest')
```

# 🌎event
## event.sound
- **event.sound**(int soundType, **Vector** pos, float volume, float pitch)
- **event.sound**(int soundType, **Vector** pos)
## event.explosion
- **event.explosion**(**Vector** pos)
## event.bulletHit
- **event.bulletHit**(int hitType, **Vector** pos, **Vector** normal)

hitType:
- 0 = bullet hole
- 1 = body hit
- 2 = car hit
- 3 = blood drip

# 🌎physics
## physics.lineIntersectLevel
- **physics.lineIntersectLevel**(**Vector** posA, **Vector** posB), returns table

Used to cast a ray in the level and find where it hits.

table:
- table.hit (bool): Whether the line hit anything. If false, everything below will be nil.
- table.pos (**Vector**): The position where the ray hit.
- table.normal (**Vector**): The normal where the ray hit.
- table.fraction (float): How far down the line the intersection is (0-1).

## physics.lineIntersectHuman
- **physics.lineIntersectHuman**(**Human** human, **Vector** posA, **Vector** posB), returns table

Casts a ray on a single human.

table:
- Same as lineIntersectLevel
- table.bone (int): The bone on the human the line intersects.

## physics.lineIntersectVehicle
- **physics.lineIntersectVehicle**(**Vehicle** vehicle, **Vector** posA, **Vector** posB), returns table

Casts a ray on a single vehicle.

## physics.lineIntersectTriangle
- **physics.lineIntersectTriangle**(**Vector** outPos, **Vector** normal, **Vector** posA, **Vector** posB, **Vector** triA, **Vector** triB, **Vector** triC), returns float or nil

```lua
local pos = Vector()
local fraction = physics.lineIntersectTriangle(
	pos,
	-- normal
	Vector(0, 1, 0),
	-- positions
	Vector(0, 10, 0),
	Vector(0, 0, 0),
	-- vertices
	Vector(-5, 5, -5),
	Vector(5, 5, -5),
	Vector(-5, 5, 5)
)

if fraction then
	print(fraction, pos)
	--> 0.5	Vector(0, 5, 0)
end
```

## physics.garbageCollectBullets
Removes all bullets that have no time remaining.

# 🌎chat
## chat.announce
- **chat.announce**(string message)

Says something in the chat box, max length of 63.

## chat.tellAdmins
- **chat.tellAdmins**(string message)

Says something that only admins can see. More specifically, all players whose connection has `adminVisible` set to true.

## chat.addRaw
- **chat.addRaw**(int speakerType, string message, int speakerID, int volumeLevel)

# 🌎accounts
## accounts.save
Saves the accounts to `server.srk`

## accounts.getAll
- Returns table of **Account** objects

## accounts.getCount
- Returns int, how many accounts there are

## accounts.getByPhone
- **accounts.getByPhone**(int phoneID), returns **Account** or nil

Used to find the account with a specific phoneID, if any.

## accounts[]
- **accounts**[int index], returns **Account**

# 🌎players
## players.getAll
- Returns table of **Player** objects

Used to get an array of all players, including bots.

## players.getCount
- Returns int, how many players there are

## players.getByPhone
- **players.getByPhone**(int phoneID), returns **Player** or nil

## players.getNonBots
- Returns table

## players[]
- **players**[int index], returns **Player**

## players.createBot
- **players.createBot**(), returns **Player** or nil

Used to create an AI player, can fail if the player limit is somehow reached.

# 🌎humans
## humans.getAll
- Returns table of **Human** objects

## humans.getCount
- Returns int, how many humans there are

## humans[]
- **humans**[int index], returns **Human**

## humans.create
- **humans.create**(**Vector** position, **RotMatrix** rotation, **Player** player), returns **Human** or nil

Creates a human in a family friendly way, can fail if the human limit is somehow reached.

# 🌎itemTypes
## itemTypes.getAll
- Returns table of **ItemType** objects

## itemTypes.getCount
- Returns int, how many item types there are

## itemTypes[]
- **itemTypes**[int index], returns **ItemType**

# 🌎items
## items.getAll
- Returns table of **Item** objects

## items.getCount
- Returns int, how many items there are

## items[]
- **items**[int index], returns **Item**

## items.create
- **items.create**(int type, **Vector** position, **RotMatrix** rotation), returns **Item** or nil
- **items.create**(int type, **Vector** position, **Vector** velocity, **RotMatrix** rotation), returns **Item** or nil

## items.createRope
- **items.createRope**(**Vector** position, **RotMatrix** rotation), returns **Item** or nil

# 🌎vehicles
## vehicles.getAll
- Returns table of **Vehicle** objects

## vehicles.getCount
- Returns int, how many vehicles there are

## vehicles[]
- **vehicles**[int index], returns **Vehicle**

## vehicles.create
- **vehicles.create**(int type, **Vector** position, **RotMatrix** rotation, int color), returns **Vehicle** or nil
- **vehicles.create**(int type, **Vector** position, **Vector** velocity, **RotMatrix** rotation, int color), returns **Vehicle** or nil

# 🌎bullets
## bullets.getAll
- Returns table of **Bullet** objects

## bullets.getCount
- Returns int, how many bullets there are

# 🌎rigidBodies
## rigidBodies.getAll
- Returns table of **RigidBody** objects

## rigidBodies.getCount
- Returns int, how many rigid bodies there are

## rigidBodies[]
- **rigidBodies**[int index], returns **RigidBody**

# 🌎bonds
## bonds.getAll
- Returns table of **Bond** objects

## bonds.getCount
- Returns int, how many bonds there are

## bonds[]
- **bonds**[int index], returns **Bond**

# 🌎os
Extension of the already existing `os` table.
## os.listDirectory
- **os.listDirectory**(string path), returns table

Used to easily list contents of a directory in the file system.
```lua
listDirectory('data')
{
  {
    isDirectory = false,
    name = "asphalt2.png",
    stem = "asphalt2",
    extension = ".png"
  }
  ...
}
```