## Memory Exhausted

Some binaries crash with Memory Exhausted. GDB revealed that the NEON instructions might be the problem, they seem to load the wrong value for SIZE_MAX into the float registers.

The exact cause is this:

`./lib/stdint.h:539:20: note: expanded from macro 'SIZE_MAX'`
`# define SIZE_MAX  _STDINT_MAX (0, 64, 0ul)`
                   `^~~~~~~~~~~~~~~~~~~~~~~~`
`./lib/stdint.h:131:21: note: expanded from macro '_STDINT_MAX'`
     `((((zero) + 1) << ((bits) ? (bits) - 1 - (signed) : 0)) - 1) * 2 + 1)`

Need to investigate architecture problems (64 vs 32).

### Possible fix

Changing the compile flags to use softfpu or an older FPU set.

## Stat Segfault