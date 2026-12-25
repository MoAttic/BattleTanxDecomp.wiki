<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--pickup_effect) | [Up](Home) | [Next](src--game--sys_80076000--player_index_tables)

# player_camera

Source: `src/game/sys_80076000/player_camera.c`

## Data

None.

## Functions

### playerOrderShuffle

```c
void playerOrderShuffle(void);
```

No docblock yet.

### playerInitCameraView

```c
void playerInitCameraView(void *arg0, void *arg1);
```

No docblock yet.

### playerCameraAttachToUnit

```c
void playerCameraAttachToUnit(PlayerRecord *player);
```

No docblock yet.

### playerUpdateCameraControl

```c
s32 playerUpdateCameraControl(s16 *arg0);
```

No docblock yet.

### playerGetCamera

```c
AttachedCamera *playerGetCamera(PlayerRecord *player);
```

No docblock yet.

### angleFromTableSigned

```c
unsigned short angleFromTableSigned(A *a);
```

No docblock yet.

### playerGetValue0F4

```c
s32 playerGetValue0F4(PlayerRecord *player);
```

No docblock yet.

### callbackWordValueGet

```c
s32 callbackWordValueGet(s32 arg0);
```

No docblock yet.

---

## Related

- Uses: [sys_80076000](include--game--sys_80076000), [vehicle_data](include--game--vehicle_data), [bt_callback_state](include--shared--bt_callback_state), [bt_player](include--shared--bt_player), [bt_span_1000_code_8007a470](include--shared--bt_span_1000_code_8007a470), [bt_unit](include--shared--bt_unit), [code_80097038](include--span_1000--code_80097038), [code_800a27d0](include--span_1000--code_800a27d0)
- Used By: none
- Related Blobs: none
