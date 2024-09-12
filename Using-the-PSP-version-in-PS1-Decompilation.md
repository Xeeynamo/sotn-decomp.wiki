This guide assumes you can compile PSP and get this as a pre-requisite.

```
build/pspeu/tt_000.bin: OK
build/pspeu/wrp.bin: OK
```

We are going to use the n03 EntityStrongWarg function as an example. We will need to extract the PSP overlay then find the function.

Use this script https://gist.github.com/sozud/4c1a2f0e98c1d5d6ea09d073affd168a

Run `python3 psp-make-config.py no3`

This will produce a config file in `./config`.

Split it `splat split ./config/splat.pspeu.stno3.yaml`

How we have asm in `asm/pspeu/st/no3_psp` and we need to find EntityStrongWarg.

Basically try to find something unique about the function and grep for that in the asm. Is there a call to PlaySfx with a unique ID? Is there an unusual constant?

In the asm, remove macro.inc. Paste any jump tables into the asm for importing.

Don't try to use m2c for PSP, just paste the PS1 scratch in and start from there.

After pasting your PS1 scratch in, you will likely have lots of mismatches with primitive addresses. This is because the Primitive struct is slightly different on PS1 and PSP. Add a 4-byte member to the structure after the "next" member, and this will shift the addresses to match. This can be "u32 dummy;" for example.
