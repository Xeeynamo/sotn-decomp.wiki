## Function return values

If you have an issue like this with `jsr @r1` vs `jsr @r0`, your function prototype generally needs to return `void` to get `r1`, and non-void to get `r0`.

```
void DestroyEntity(Entity*);

  10:    mov.l   50 ,r1           
  12:    jsr     @r1
```

```
s32 DestroyEntity(Entity*);

r 10:    mov.l   50 ,r0         
r 12:    jsr     @r0

```

## Ghidra output patterns:

Struct pointer dereference:
```
*(undefined *)(param_1 + 0x11) = 10;
```
```
param_1->unk11 = 10;
```