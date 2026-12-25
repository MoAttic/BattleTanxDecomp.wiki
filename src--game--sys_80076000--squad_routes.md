<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--spatial_grid) | [Up](Home) | [Next](src--game--sys_80076000--string_length)

# squad_routes

Source: `src/game/sys_80076000/squad_routes.c`

## Data

### struct Record800A4610A

```c
struct Record800A4610A
```

No docblock yet.

### struct Record800A4610B

```c
struct Record800A4610B
```

No docblock yet.

### struct Record800A4610C

```c
struct Record800A4610C
```

No docblock yet.

## Functions

### callbackWordFlagGet

```c
u8 callbackWordFlagGet(CallbackWord *arg0);
```

No docblock yet.

### playerCameraSetUnitOffset

```c
void playerCameraSetUnitOffset(PlayerRecord *player, s32 unused, CombatUnit *unit);
```

No docblock yet.

### callbackControlSetFF

```c
void callbackControlSetFF(s32 arg0);
```

No docblock yet.

### squadSetModesFromVisibility

```c
void *squadSetModesFromVisibility(s16 *arg0, s32 arg1);
```

No docblock yet.

### makeUnitActive

```c
static inline CombatUnit *makeUnitActive(Unknown800A4500 *squad, CombatUnit *unit, s16 *slot);
```

No docblock yet.

### squadFindActiveUnit

```c
CombatUnit *squadFindActiveUnit(Unknown800A4500 *squad);
```

No docblock yet.

### unitRouteSelectNextA

```c
s32 unitRouteSelectNextA(s16 *arg0);
```

No docblock yet.

### unitRouteSelectNextB

```c
s32 unitRouteSelectNextB(s16 *arg0);
```

No docblock yet.

### unitResolveTargetRoute

```c
s32 unitResolveTargetRoute(void *arg0);
```

No docblock yet.

### playerAddPoint

```c
void playerAddPoint(s32 arg0, f32 *arg1, s32 arg2, s32 arg3);
```

No docblock yet.

### effectSpawnStationsForPlayers

```c
void effectSpawnStationsForPlayers(void);
```

No docblock yet.

---

## Related

- Uses: [mapped_data](include--game--mapped_data), [sys_80076000](include--game--sys_80076000), [bt_callback_control](include--shared--bt_callback_control), [bt_callback_state](include--shared--bt_callback_state), [bt_navigation_mesh](include--shared--bt_navigation_mesh), [bt_player](include--shared--bt_player), [bt_records](include--shared--bt_records), [bt_span_1000_code_8007a470](include--shared--bt_span_1000_code_8007a470), [bt_unit](include--shared--bt_unit), [code_80097038](include--span_1000--code_80097038), [code_800a27d0](include--span_1000--code_800a27d0), [code_800e9538](include--span_1000--code_800e9538)
- Used By: none
- Related Blobs: none
