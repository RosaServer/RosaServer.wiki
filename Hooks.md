For hooks to run, `hook.run` must be an implemented function. This function will be called with the hook name and any other arguments. If said function returns true, the default engine functionality behind it will be overridden, with a few exceptions below.

# Types

**Note:**
- 🟠 = the default functionality behind the hook cannot be overridden. Usually called after something happens rather than before.
- Type? = this argument can be nil.

Name | Arguments | Details
--- | --- | ---
`LevelCreate` |
`PostLevelCreate` | | 🟠
`PlayerChat` | **Player** player, string message
`PlayerCreate` |
`PostPlayerCreate` | **Player** player | 🟠 The player does not yet have a nickname, ID, etc. set at this point.
`PlayerDelete` | **Player** player
`PostPlayerDelete` | **Player** player | 🟠
`HumanCreate` | **Vector** position, **RotMatrix** rotation, **Player** player
`PostHumanCreate` | **Human** human | 🟠
`HumanDelete` | **Human** human
`PostHumanDelete` | **Human** human | 🟠
`ItemLink` | **Item** item, **Item**? childItem, **Human**? parentHuman, int slot
`PostItemLink` | **Item** item, **Item**? childItem, **Human**? parentHuman, int slot, bool worked | 🟠
`ItemCreate` | int type, **Vector** position, **RotMatrix** rotation
`PostItemCreate` | **Item** item | 🟠
`VehicleCreate` | int type, **Vector** position, **RotMatrix** rotation, int color
`PostVehicleCreate` | **Vehicle** vehicle | 🟠
`GrenadeExplode` | **Item** grenade
`PostGrenadeExplode` | **Item** grenade | 🟠
`EventMessage` | int speakerType, string message, int speakerID, int volumeLevel
`PostEventMessage` | int speakerType, string message, int speakerID, int volumeLevel | 🟠
`EventUpdateItem` | **Item** item
`PostEventUpdateItem` | **Item** item | 🟠
`EventUpdatePlayer` | **Player** player
`PostEventUpdatePlayer` | **Item** item | 🟠
`EventUpdatePlayerFinance` | **Player** player
`PostEventUpdatePlayerFinance` | **Item** item | 🟠
`EventUpdateVehicle` | **Vehicle** vehicle, int updateType, int partID, **Vector** pos, **Vector** normal
`PostEventUpdateVehicle` | **Vehicle** vehicle, int updateType, int partID, **Vector** pos, **Vector** normal | 🟠
`EventUpdateDoor` | int team, bool isOpen
`PostEventUpdateDoor` | int team, bool isOpen | 🟠
`EventSound` | int type, **Vector** position, float volume, float pitch
`PostEventSound` | int type, **Vector** position, float volume, float pitch | 🟠
`EventBulletHit` | int hitType, **Vector** position, **Vector** normal
`PostEventBulletHit` | int hitType, **Vector** position, **Vector** normal | 🟠
`ResetGame` | int reason
`PostResetGame` | int reason | 🟠
`PlayerAI` | **Player** bot | Does AI logic on a bot every tick.
`PostPlayerAI` | **Player** bot | 🟠
`InPacket` | | Receives all packets and responds to pings with server info.
`PostInPacket` | | 🟠
`PhysicsRigidBodies` | | Rigid body physics simulation.
`PostPhysicsRigidBodies` | | 🟠
`PhysicsVehicles` | | Vehicle specific physics.
`PostPhysicsVehicles` | | 🟠
`PhysicsItems` | | Item specific physics.
`PostPhysicsItems` | | 🟠
`PhysicsHumans` | | Human specific physics.
`PostPhysicsHumans` | | 🟠
`Logic` | | Called every tick, handles logic. Gamemode logic functions will not run if overridden.
`PostLogic` | | 🟠
`LogicRace` |
`PostLogicRace` | | 🟠
`LogicRound` |
`PostLogicRound` | | 🟠
`LogicWorld` |
`PostLogicWorld` | | 🟠
`LogicTerminator` |
`PostLogicTerminator` | | 🟠
`LogicCoop` |
`PostLogicCoop` | | 🟠
`LogicVersus` |
`PostLogicVersus` | | 🟠
`SendPacket` | | Builds and sends packets to all connections.
`PostSendPacket` | | 🟠
`PhysicsBullets` | | Logic and physics for all bullets.
`PostPhysicsBullets` | | 🟠
`HTTPResponse` | string identifier, table? response | 🟠 See [http](./Global#http).