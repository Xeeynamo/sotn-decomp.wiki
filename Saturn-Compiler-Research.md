Possible correlations between SDK changelog and git history

https://github.com/gcc-mirror/gcc/commit/20fef67b3a838159549878ac4436e748d4f446dc

```
    o Unrecognized insn produced when "#pragma interrupt" used
      (gcc/10230) (gcc/config/sh/sh.c)
```

```
commit 20fef67b3a838159549878ac4436e748d4f446dc
Author: Jim Wilson <wilson@gcc.gnu.org>
Date:   Mon Jul 8 15:33:09 1996 -0700

    (calc_live_regs): For pragma_interrupt case...
    
    (calc_live_regs): For pragma_interrupt case, exclude call
    clobbered regs that are fixed, explicitly add MACH_REG and MACL_REG.
    
    From-SVN: r12415

```

https://github.com/gcc-mirror/gcc/commit/4787bce0e940cb9b732878dbe7784e475ddab158

```
    o GCC misses relaxation opportunity.
      (gcc/10079) (gcc/config/sh/sh.c)
```
```
commit 4787bce0e940cb9b732878dbe7784e475ddab158
Author: Jim Wilson <wilson@gcc.gnu.org>
Date:   Fri Oct 4 12:56:02 1996 -0700

    (sfunc_uses_reg): New function.
    
    (noncall_uses_reg, machine_dependent_reorg, final_prescan_insn
):
    Handle special functions like function calls for purposes of r
elaxing.
    (noncall_uses_reg): Added some missing cases of registers
    being used in non-call instructions.
    
    From-SVN: r12901
```