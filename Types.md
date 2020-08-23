**Note:**
- 🔒 = read-only value, trying to set this will throw an error.
- Type? = this value can be nil.
- Methods must always have themselves passed as the first argument, i.e. `player:update()` and not `player.update()`

# Server
Represents the server; only one instance in the global variable `server`.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Server"
`TPS` | int | 🔒 How many ticks are in 1 second according to in-game timers (60).
`port` | int | 🔒
`name` | string | Name shown on the server list, max length of 31.
`password` | string | Empty string for no password, otherwise people will need to type this to join.
`type` | int | Gamemode number.
`loadedLevel` | string | 🔒 Name of the currently loaded map.
`levelToLoad` | string |
`isLevelLoaded` | bool |
`gravity` | float |
`defaultGravity` | float | 🔒
`state` | int | Game state enum. Always networked.
`time` | int | Time remaining in ticks (see TPS). Always networked.
`sunTime` | int | Time of day in ticks, where noon is 2592000 (12\*60\*60\*TPS). Always networked.
`version` | string | 🔒 Game build, ex. "36a"
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| | `reset` | | Resets the game with reason `RESET_REASON_LUACALL`.
| | `setConsoleTitle` | string title | Sets the title displayed on the terminal the server is running on.

# Connection
Represents an active client network connection.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Connection"
`port` | int | 
`timeoutTime` | int | How many ticks the connection hasn't responded, will be deleted after 30 seconds.
`address` | string | 🔒 IPv4 address ("x.x.x.x")
`adminVisible` | bool | Whether this connection is sent admin only events (admin messages).

# Account
Represents a persistent player account stored on the server.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Account"
`subRosaID` | int | Unique account index given by the master server, shouldn't be used.
`phoneNumber` | int | Unique public ID tied to the account, ex. 2560001
`money` | int | 
`corporateRating` | int | 
`criminalRating` | int | 
`banTime` | int | Remaining ban time in minutes.
`index` | int | 🔒 The index of the array in memory this is (0-255).
`name` | string | 🔒 Last known player name.
`steamID` | string | 🔒 SteamID64

# Vector
Represents a 3D point in the level.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Vector"
`x` | float |
`y` | float |
`z` | float |
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| | `add` | **Vector** other | Adds other to self.
| | `mult` | float scalar | Multiplies self by scalar.
| | `set` | **Vector** other | Replaces values with those in other.
| Vector | `clone` | | Creates a copy of self.
| float | `dist` | **Vector** other | Distance between self and other.
| float | `distSquare` | **Vector** other | Distance between self and other, squared. Much faster as it doesn't square-root the value.
## Operators
Operator | Details
--- | ---
**Vector** + **Vector** | Returns a new vector, the sum of two vectors.
**Vector** - **Vector** | Returns a new vector, the difference of two vectors.
**Vector** * number | Returns a new vector multiplied by a scalar value.
**Vector** * **RotMatrix** | Returns a new vector rotated around a 3x3 rotation matrix.
**Vector** / number | Returns a new vector divided by a scalar value.
-**Vector** | Returns a new vector with all parts negated.

# RotMatrix
Represents the rotation of an object as a 3x3 matrix.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "RotMatrix"
`x1` | float |
`y1` | float |
`z1` | float |
`x2` | float |
`y2` | float |
`z2` | float |
`x3` | float |
`y3` | float |
`z3` | float |
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| | `set` | **RotMatrix** other | Replaces values with those in other.
| **RotMatrix** | `clone` | | Creates a copy of self.

# Player
Represents a connected player, who may or may not be spawned in.
## Members
- 💾 = To network changed value to clients, the `update` method needs to be called.
- 💲 = To network changed value to clients, the `updateFinance` method needs to be called.

Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Player"
`subRosaID` | int | *See Account.subRosaID*
`phoneNumber` | int | 💲 *See Account.phoneNumber*
`money` | int | 💲
`corporateRating` | int |
`criminalRating` | int |
`team` | int | 💾
`teamSwitchTimer` | int | Ticks remaining until they can switch teams again.
`stocks` | int | 💲 The amount of shares they own in their company.
`menuTab` | int | What tab in the menu they're currently in.
`gender` | int | 💾 0 = female, 1 = male.
`skinColor` | int | 💾 Starts at 0.
`hairColor` | int | 💾
`hair` | int | 💾
`eyeColor` | int | 💾
`model` | int | 💾 0 = casual, 1 = suit.
`head` | int | 💾
`suitColor` | int | 💾
`tieColor` | int | 💾 0 = no tie, 1 = the first color.
`necklace` | int | 💾
`index` | int | 🔒 The index of the array in memory this is (0-255).
`isActive` | bool | 💾 Whether or not this exists, only change if you know what you're doing.
`name` | string | 💾 Nickname of this player.
`isAdmin` | bool |
`isReady` | bool |
`isBot` | bool | 💾
`human` | **Human**? | 💾 The human they currently control.
`connection` | **Connection**? | 🔒 Their network connection.
`account` | **Account** | Their account.
`botDestination` | **Vector**? | The location this bot will walk towards.
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| | `update` | | Fires a network event containing basic info.
| | `updateFinance` | | Fires a network event containing financial info.
| | `remove` | | Safely removes self and fires a network event.
| | `sendMessage` | string message | Creates a red chat message only this player receives.

# Human
Represents a human, including dead bodies.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Human"
`stamina` | int |
`maxStamina` | int |
`vehicleSeat` | int | Seat index of the vehicle they're in.
`despawnTime` | int | Ticks remaining until removal if dead.
`movementState` | int | 0 = normal, 1 = in midair, 2 = sliding, rest unknown.
`zoomLevel` | int | 0 = run, 1 = walk, 2 = aim.
`damage` | int | Level of screen blackness, 0-60.
`pos` | **Vector** |
`viewYaw` | float | Radians.
`viewPitch` | float | Radians.
`strafeInput` | float | Left to right movement input, -1 to 1.
`walkInput` | float | Backward to forward movement input, -1 to 1.
`inputFlags` | int | Bitflag of current buttons being pressed.
`lastInputFlags` | int | Input flags from the last tick.
`health` | int | Dynamic health, 0-100.
`bloodLevel` | int | How much blood they have, 0-100. <50 and they will collapse.
`chestHP` | int | Dynamic chest health, 0-100.
`headHP` | int |
`leftArmHP` | int |
`rightArmHP` | int |
`leftLegHP` | int |
`rightLegHP` | int |
`gender` | int | *See Player.gender*, not networked
`head` | int | *See Player.head*, not networked
`skinColor` | int | *See Player.skinColor*, not networked
`hairColor` | int | *See Player.hairColor*, not networked
`hair` | int | *See Player.hair*, not networked
`eyeColor` | int | *See Player.eyeColor*, not networked
`index` | int | 🔒 The index of the array in memory this is (0-255).
`isActive` | bool | Whether or not this exists, only change if you know what you're doing.
`isAlive` | bool |
`isImmortal` | bool | Whether they are immune to bullet and physics damage.
`isOnGround` | bool | 🔒
`isStanding` | bool | 🔒
`isBleeding` | bool |
`player` | **Player**? | 🔒 The player controlling this human.
`vehicle` | **Vehicle**? | The vehicle they're inside.
`rightHandItem` | **Item**? | 🔒
`leftHandItem` | **Item**? | 🔒
`rightHandGrab` | **Human**? | 🔒
`leftHandGrab` | **Human**? | 🔒
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| | `remove` | | Safely removes self and fires a network event.
| | `teleport` | **Vector** pos | Safely teleports to this location.
| | `speak` | string message, int volumeLevel | Makes them say something. 0 = whisper, 1 = normal, 2 = yell.
| | `arm` | int weaponType, int magazineCount | Arms them with a gun and mags.
| **Bone** | `getBone` | int index | Gets their bone at index 0-15.
| **RigidBody** | `getRigidBody` | int index | Gets their rigid body at index 0-15.
| | `setVelocity` | **Vector** velocity |
| | `addVelocity` | **Vector** velocity |
| bool | `mountItem` | **Item** childItem, int slot | Mounts an item to an inventory slot, returns whether it was successful.
| | `applyDamage` | int bone, int damage | Applies a certain number of damage points to a specific bone.

# ItemType
Represents a kind of item that exists.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "ItemType"
`price` | int | How much money is taken when bought. Not networked.
`mass` | float | In kilograms, kind of.
`fireRate` | int | How many ticks between two shots.
`bulletType` | int |
`bulletVelocity` | float |
`bulletSpread` | float |
`numHands` | int |
`rightHandPos` | **Vector** |
`leftHandPos` | **Vector** |
`boundsCenter` | **Vector** |
`index` | int | 🔒 The index of the array in memory this is.
`name` | string | Not networked.
`isGun` | bool |

# Item
Represents an item in the world or someone's inventory.
## Members
- 💾 = To network changed value to clients, the `update` method needs to be called.

Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Item"
`type` | int | 💾
`despawnTime` | int | Ticks remaining until removal.
`parentSlot` | int | The slot this item occupies if it has a parent.
`parentHuman` | **Human**? | The human this item is mounted to, if any.
`parentItem` | **Item**? | The item this item is mounted to, if any.
`pos` | **Vector** |
`vel` | **Vector** | Velocity.
`rot` | **RotMatrix** | Rotation.
`bullets` | int | How many bullets are inside this item.
`computerCurrentLine` | int |
`computerTopLine` | int | Which line is at the top of the screen.
`computerCursor` | int | The location of the cursor, -1 for no cursor.
`index` | int | 🔒 The index of the array in memory this is (0-1023).
`isActive` | bool | Whether or not this exists, only change if you know what you're doing.
`hasPhysics` | bool | Whether this item is currently physically simulated.
`physicsSettled` | bool | Whether this item is settled by gravity.
`physicsSettledTimer` | int | How many ticks the item has been settling. Once it's reached 60, it will be settled.
`rigidBody` | **RigidBody** | The rigid body representing the item's physics.
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| | `update` | | Fires a network event containing basic info.
| | `remove` | | Safely removes self and fires a network event.
| bool | `mountItem` | **Item** childItem, int slot | Mounts another item onto this item, returns whether it was successful. Ex. a magazine to this gun.
| bool | `unmount` | | Removes this item from any parent, back into the world. Returns whether it was successful.
| | `speak` | string message, int volumeLevel | Makes this item say something, whether or not it is a phone. 0 = whisper, 1 = normal, 2 = yell.
| | `explode` | | Explodes like a grenade, whether or not it is one. Does not alter or remove the item.
| | `setMemo` | string memo | Sets the text displayed on this item if it's a Memo or a Newspaper. Max 1023 characters.
| | `computerTransmitLine` | int line | Updates the color and text of a line and networks it.
| | `computerSetLine` | int line, string text | Sets the text displayed on a line. Max 63 characters.
| | `computerSetColor` | int line, int column, int color | Sets the color of a character on screen, where 0xF0 is a white background and white text. Uses the 16 CGA colors.

# Vehicle
Represents a car, train, or helicopter.
## Members
- 💾 = To network changed value to clients, the `updateType` method needs to be called.

Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Vehicle"
`type` | int | 💾
`controllableState` | int | 0 = cannot be controlled, 1 = car, 2 = helicopter.
`health` | int | 0-100
`color` | int | 💾 0 = black, 1 = red, 2 = blue, 3 = silver, 4 = white, 5 = gold.
`pos` | **Vector** |
`vel` | **Vector** | Velocity.
`rot` | **RotMatrix** | Rotation.
`gearX` | float | Left to right stick shift position, 0 to 2.
`gearY` | float | Forward to back stick shift position, -1 to 1.
`steerControl` | float | Left to right wheel position, -0.75 to 0.75.
`gasControl` | float | Brakes to full gas, -1 to 1.
`index` | int | 🔒 The index of the array in memory this is (0-511).
`isActive` | bool | Whether or not this exists, only change if you know what you're doing.
`lastDriver` | **Player**? | 🔒 The last person to drive the vehicle.
`rigidBody` | **RigidBody** | The rigid body representing the vehicle's physics.
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| | `updateType` | | Fires a network event containing basic info.
| | `updateDestruction` | int kind, int partID, **Vector** position, **Vector** normal | Fires a network event to make a part appear to break. Kind 0 = destroyed window, 1 = tire, 2 = body. This is also used for train doors.
| | `remove` | | Safely removes self and fires a network event.

# Bullet
Represents a bullet currently flying through the air.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Bullet"
`type` | int |
`time` | int | How many ticks this bullet has left until it despawns.
`lastPos` | **Vector** | Where the bullet was last tick.
`pos` | **Vector** |
`vel` | **Vector** | Velocity.
`player` | **Player**? | Who shot this bullet.

# Bone
Represents a bone of a Human.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Bone"
`pos` | **Vector** |
`pos2` | **Vector** |

# RigidBody
Represents a rigid body currently in use by the physics engine.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "RigidBody"
`type` | int | 0 = bone, 1 = car body, 2 = wheel, 3 = item.
`mass` | float | In kilograms, kind of.
`pos` | **Vector** |
`vel` | **Vector** | Velocity.
`rot` | **RotMatrix** | Rotation.
`index` | int | 🔒 The index of the array in memory this is (0-8191).
`isActive` | bool | Whether or not this exists, only change if you know what you're doing.
`isSettled` | bool | Whether this rigid body is settled by gravity.
## Methods
Returns | Name | Arguments | Details
--- | --- | --- | ---
| **Bond**? | `bondTo` | **RigidBody** otherBody, **Vector** thisLocalPos, **Vector** otherLocalPos | Creates a bond between this rigid body and another one at specific local coordinates.
| **Bond**? | `bondRotTo` | **RigidBody** otherBody | Links rotation between two bodies, doesn't seem to be very strong.
| **Bond**? | `bondToLevel` | **Vector** localPos, **Vector** globalPos | Creates a bond between this rigid body and a static point in space.

# Bond
Represents a bond between one or two rigid bodies.
## Members
Name | Type | Details
--- | --- | ---
`class` | string | 🔒 "Bond"
`type` | int |
`despawnTime` | int | How many ticks until removal, 65536 for never.
`globalPos` | **Vector** |
`localPos` | **Vector** |
`otherLocalPos` | **Vector** |
`index` | int | 🔒 The index of the array in memory this is (0-16383).
`isActive` | bool | Whether or not this exists, only change if you know what you're doing.
`body` | **RigidBody** | The bond's rigid body.
`otherBody` | **RigidBody** | The bond's second body, if there is one.