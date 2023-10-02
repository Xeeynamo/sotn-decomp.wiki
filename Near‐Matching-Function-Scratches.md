When decompiling a function, it is often the case that the function will reach a state that is extremely close to matching, but has a very small difference from the target. In these cases, people will often seek help from other users in order to rely on their alternative perspectives.

In other cases, a function is a mystery to everyone, and nobody is able to get it to match. In those cases, a scratch will often be set aside and forgotten. In the interest of revisiting these, this page serves as a collected, categorized central hub for near-matching scratches, in the hopes that either individual scratches will be solved by someone else, or that by collecting these near-matches we can notice patterns between them to match them all as a set. The categories here are meant to be descriptive but loose.

Broadly speaking, for a scratch to be added to this page, the difference which separates the compiled code from the target code should be clear and directly describable in one or two sentences. The scratch should be placed in a heading which generally describes the nature of the mismatch, and the mismatch should be written alongside the scratch, so that anyone browsing it will immediately know where to look to see the issue.

# Register Mismatches

* `dra/func_80119F70`: https://decomp.me/scratch/jc0Dm - Shuffling of s4, s5, s6 from ASM 60-154

* `dra/func_80115394`: https://decomp.me/scratch/H5NVj - Swapping of registers around line 580 (handling of the array1 variable is very unusual and probably wrong)

* `nz0/EntityNumericDamage`: https://decomp.me/scratch/PMg4y - Shuffle of v1, t2, a1 from ASM 24c-3e4

# Incorrect Instructions

* `dra/func_8010E570`: https://decomp.me/scratch/zO7Fk - If statement at C line 29 is handled wrong

* `dra/func_800F7F64`: https://decomp.me/scratch/GpR80 - Address of string is loaded with lw instead of addiu

# Reordered Instructions

* `w_010/func_ptr_80170004`: https://decomp.me/scratch/VY68q - Loading of a0 argument for function shouldn't be in delay slot. Mismatch at asm 34 and f8.