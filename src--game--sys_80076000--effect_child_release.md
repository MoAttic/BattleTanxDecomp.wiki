<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--effect_barrage) | [Up](Home) | [Next](src--game--sys_80076000--effect_contact)

# effect_child_release

Source: `src/game/sys_80076000/effect_child_release.c`

## Data

### struct EffectChildNode

```c
struct EffectChildNode
```

No docblock yet.

## Functions

### values80125D40Clear

```c
void values80125D40Clear(void);
```

No docblock yet.

### effectKind04Spawn

```c
void effectKind04Spawn(void *arg0, f32 arg1, f32 arg2, s32 arg3, s32 arg4);
```

Spawn the trail child of an effect and chain it into the child list.

Behavior:

- Allocate a 0x2C byte child record, store the origin, the negated deltas and the lifetime in it, spawn the kind 2B effect that follows it, append the record to the child list and release the oldest record when more than ten are live.

### effectReleaseChild

```c
int effectReleaseChild(EffectKind04 *arg0, s32 *arg1);
```

No docblock yet.

### noopStub80093F34

```c
void noopStub80093F34(void);
```

No docblock yet.

### effectKind04ReleaseByOwner

```c
void effectKind04ReleaseByOwner(void *arg0);
```

No docblock yet.

---

## Related

- Uses: [mapped_data](include--game--mapped_data), [sys_80076000](include--game--sys_80076000), [bt_span_1000_code_8008b1f0](include--shared--bt_span_1000_code_8008b1f0), [bt_span_1000_code_80091a60](include--shared--bt_span_1000_code_80091a60), [code_8008f4ec](include--span_1000--code_8008f4ec), [code_800a6864](include--span_1000--code_800a6864), [code_800e9538](include--span_1000--code_800e9538)
- Used By: none
- Related Blobs: none
