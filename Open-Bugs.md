## Memory Exhausted

Some binaries crash with Memory Exhausted. GDB revealed that the NEON instructions might be the problem, they seem to load the wrong value for SIZE_MAX into the float registers.

### Possible fix

Changing the compile flags to use softfpu or an older FPU set.