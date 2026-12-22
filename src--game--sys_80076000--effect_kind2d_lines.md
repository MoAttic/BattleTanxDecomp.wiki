<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--effect_kind2b_spawn) | [Up](Home) | [Next](src--game--sys_80076000--effect_overlay_quad)

# effect_kind2d_lines

Source: `src/game/sys_80076000/effect_kind2d_lines.c`

## Data

### struct EffectKind1C

```c
struct EffectKind1C
```

No docblock yet.

## Functions

### effectSpawnKind2D

```c
s32 effectSpawnKind2D(EffectKind2DParams *params);
```

No docblock yet.

### effectUpdateKind2DFrames

```c
void effectUpdateKind2DFrames(EffectKind2D *effect);
```

No docblock yet.

### quadCornersKind2D

```c
void quadCornersKind2D(EffectKind2D *quad, f32 *center, f32 corners[4][3]);
```

No docblock yet.

### effectKind2DDrawLineTextured

```c
void effectKind2DDrawLineTextured(Unknown8010D388 *line, f32 *pos);
```

No docblock yet.

### effectKind2DDrawLine

```c
void effectKind2DDrawLine(Unknown8010D388 *line);
```

No docblock yet.

### effectSpawnKind1C

```c
s32 effectSpawnKind1C(void *owner, s32 packed, f32 x, f32 z, u16 angle, u8 value);
```

No docblock yet.

### effectKind1CUpdate

```c
void effectKind1CUpdate(void *arg0, s32 *arg1);
```

No docblock yet.

---

## Related

- Uses: [mapped_data](include--game--mapped_data), [sys_80076000](include--game--sys_80076000), [vehicle_data](include--game--vehicle_data), [bt_records](include--shared--bt_records), [bt_span_1000_code_8008b1f0](include--shared--bt_span_1000_code_8008b1f0), [code_8008f4ec](include--span_1000--code_8008f4ec), [code_800e9538](include--span_1000--code_800e9538)
- Used By: none
- Related Blobs: none
