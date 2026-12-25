<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--menu_scenes) | [Up](Home) | [Next](src--game--sys_80076000--mesh_load_level)

# mesh_edges

Source: `src/game/sys_80076000/mesh_edges.c`

## Data

None.

## Functions

### edgeLength

```c
static inline f32 edgeLength(f32 *a, f32 *b);
```

No docblock yet.

### edgeNormalizeScaled

```c
void edgeNormalizeScaled(f32 *from, f32 *to, f32 scale, f32 *out);
```

No docblock yet.

### meshEdgeVertices

```c
void meshEdgeVertices(s32 index, u16 *first, u16 *second);
```

No docblock yet.

### meshVertex

```c
static inline struct PolygonPoint *meshVertex(u16 *index);
```

No docblock yet.

### meshCornerEdgeVertices

```c
void meshCornerEdgeVertices(u16 corner, struct PolygonPoint **start, struct PolygonPoint **end);
```

No docblock yet.

### meshDisableKind

```c
void meshDisableKind(u8 kind);
```

No docblock yet.

### meshCellEnabled

```c
u8 meshCellEnabled(u16 cell);
```

No docblock yet.

### byteAnd

```c
s32 byteAnd(s32 arg0, s32 arg1);
```

No docblock yet.

---

## Related

- Uses: [abi](include--PR--abi), [horizontal_length](include--game--horizontal_length), [mapped_data](include--game--mapped_data), [sys_80076000](include--game--sys_80076000), [bt_navigation_mesh](include--shared--bt_navigation_mesh), [bt_span_1000_code_80091a60](include--shared--bt_span_1000_code_80091a60), [code_800e9538](include--span_1000--code_800e9538)
- Used By: none
- Related Blobs: none
