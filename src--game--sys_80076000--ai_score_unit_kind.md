<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--ai_score_unit_check) | [Up](Home) | [Next](src--game--sys_80076000--ai_score_visibility)

# ai_score_unit_kind

Source: `src/game/sys_80076000/ai_score_unit_kind.c`

## Data

None.

## Functions

### aiScoreUnitKindIs1

```c
f32 aiScoreUnitKindIs1(struct ResetState *context);
```

No docblock yet.

### aiScoreUnitPathDistance

```c
f32 aiScoreUnitPathDistance(struct ResetState *context);
```

Score a unit by its path distance in the current unit state.

Behavior:

- For the move states 6 and 7 measure the approximate distance to the target point and return the path score, for state 5 return the score constant when the unit leader belongs to a team and for other states return 0.

### aiScoreInvertContext9318

```c
float aiScoreInvertContext9318(void *context);
```

No docblock yet.

### aiScorePairingWeight

```c
f32 aiScorePairingWeight(void *arg0);
```

No docblock yet.

### aiScorePairingWeightInverse

```c
f32 aiScorePairingWeightInverse(void *arg0);
```

No docblock yet.

---

## Related

- Uses: [ai_commands](include--game--ai_commands), [mapped_data](include--game--mapped_data), [sys_80076000](include--game--sys_80076000), [bt_unit](include--shared--bt_unit), [code_800e21e4](include--span_1000--code_800e21e4), [code_800e9538](include--span_1000--code_800e9538)
- Used By: none
- Related Blobs: none
