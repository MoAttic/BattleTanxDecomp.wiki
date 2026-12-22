<!-- cakeunbake:generated, do not edit by hand -->

[Prev](src--game--sys_80076000--game_timers_init) | [Up](Home) | [Next](src--game--sys_80076000--hud_level_results)

# history_queue

Source: `src/game/sys_80076000/history_queue.c`

## Data

None.

## Functions

### historyInit

```c
void historyInit(void);
```

No docblock yet.

### historyDistanceLimit

```c
float historyDistanceLimit(void);
```

No docblock yet.

### historyInitBuffer

```c
InlineBuffer *historyInitBuffer(InlineBuffer *buffer);
```

No docblock yet.

### historyAt

```c
u16 historyAt(U16HistoryQueue *ring, u16 index);
```

No docblock yet.

### historyPeekLast

```c
u16 historyPeekLast(U16HistoryQueue *queue);
```

No docblock yet.

### historyCheckBlocked

```c
void historyCheckBlocked(U16HistoryQueue *queue);
```

No docblock yet.

---

## Related

- Uses: [sys_80076000](include--game--sys_80076000), [code_800dda08](include--span_1000--code_800dda08)
- Used By: none
- Related Blobs: none
