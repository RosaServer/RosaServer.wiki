# Enums
These values should be used instead of decimal values for readability and safety around backwards compatibility.

## RESET_REASON
See the [ResetGame](../Hooks) hook. Discerns why the game was reset.

Name | Decimal | Description
--- | --- | ---
RESET_REASON_BOOT | 0 | Called when the server first starts up.
RESET_REASON_ENGINECALL | 1 | Called by the engine, usually when the round/day resets in default game modes.
RESET_REASON_LUARESET | 2 | Called when the Lua state is manually reset.
RESET_REASON_LUACALL | 3 | Called by `server:reset()`.

## STATE
Name | Decimal | Description
--- | --- | ---
STATE_PREGAME | 1 | In round-based modes, the player list screen is shown in this state to those who aren't spawned in.
STATE_GAME | 2 | Game is ongoing. In round-based modes, players not spawned in will spectate. World players can spawn as they please.
STATE_RESTARTING | 3 | Used in round-based modes when the game is over and the player list is shown before reset.

## TYPE
See [server.type](../Types#members). Discerns which logic is used, and what UI players see.

Name | Decimal
--- | ---
TYPE_DRIVING | 1
TYPE_RACE | 2
TYPE_ROUND | 3
TYPE_WORLD | 4
TYPE_TERMINATOR | 5
TYPE_COOP | 6
TYPE_VERSUS | 7

# Sounds
See [event.sound](../Global#eventsound) and the [EventSound](../Hooks) hook.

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