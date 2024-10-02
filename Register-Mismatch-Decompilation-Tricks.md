# Register Mismatch Decompilation Tricks

This page contains some examples of some unintuitive or tricky compiler tricks that may be SotN specific to get registers to match.

## # GTE/LTE (PSP)

The developers of SotN tended to use `foo > bar` in if statements.  

That tends to get compiled to look as `foo >= bar+1`

This can cause the "wrong" registers to be used.  Take for example the asm

```
    slti    at,v1,0x29
    bnez    at,3d0
    nop  
```     

Directly, this translates to

`if (foo >= 0x29) {`

However, that will compile to

```
    slti    v1,v1,0x29
    bnez    v1,3d0
    nop
```

Which uses the register `v1` instead of `at`.

The "correct" translation is
`if (foo> 0x28)`