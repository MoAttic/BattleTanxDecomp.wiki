<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--unit_drive_steering) | [Up](Home) | [Next](src--game--sys_80076000--unit_heading_errors)

# unit_heading

Source: `src/game/sys_80076000/unit_heading.c`

## Data

None.

## Functions

### unitIsIdleLongEnough

```c
s32 unitIsIdleLongEnough(CombatUnit *unit);
```

No docblock yet.

### unitGetTeam

```c
u8 unitGetTeam(CombatUnit *unit);
```

No docblock yet.

### unitHeadingFromVelocity

```c
u16 unitHeadingFromVelocity(Unknown8009FC0C *unit);
```

No docblock yet.

### vectorHeadingFromXZ

```c
u16 vectorHeadingFromXZ(Unknown8009FCD0 *vec);
```

No docblock yet.

### unitHeadingFromMotionVector

```c
u16 unitHeadingFromMotionVector(CombatUnit *unit, Kinematics *motion);
```

No docblock yet.

### unitUpdateSpatialBox

```c
s32 unitUpdateSpatialBox(Unknown800A75EC *entity, s32 a, s32 b, u16 angle);
```

No docblock yet.

### entityFindReachablePoint

```c
s32 entityFindReachablePoint(Unknown800A75EC *entity);
```

No docblock yet.

### unitQueryNearbyByKind

```c
s32 unitQueryNearbyByKind(CombatUnit *unit);
```

No docblock yet.

### markerSlotsClear

```c
void markerSlotsClear(void);
```

No docblock yet.

### unitGetRecord

```c
void *unitGetRecord(s32 index);
```

No docblock yet.

---

## Related

- Uses: [mapped_data](include--game--mapped_data), [sys_80076000](include--game--sys_80076000), [vehicle_data](include--game--vehicle_data), [bt_player](include--shared--bt_player), [bt_records](include--shared--bt_records), [bt_span_1000_code_8007a470](include--shared--bt_span_1000_code_8007a470), [bt_unit](include--shared--bt_unit), [code_8008f4ec](include--span_1000--code_8008f4ec), [code_800e9538](include--span_1000--code_800e9538)
- Used By: none
- Related Blobs: none
