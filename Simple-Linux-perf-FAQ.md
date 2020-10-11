# Common issues with Linux perf (independent of pmu-tools)

[debian-fail](#debian-fail)
[ubuntu-fail](#ubuntu-fail)
## perf does not work after kernel update on Debian/Ubuntu
Debian and Debian derived distributions use a very broken setup where a shell wrapper looks for a perf binary tied to the specific kernel. Each shipped kernel has a special linux-tools package that contains the perf binary for this kernel. This works as long as only official kernel packages are used (which tend to pull in linux-tools updates), but breaks as soon as the kernel is updated.

(I think they added it because some ancient perf version had a backwards compatibility bug, which was fixed but instead of backporting the fix they added this broken setup, which now breaks kernel updates all the time. Unfortunately all the derivatives inherited this brain damage too)

The wrapper isn't needed at all. The perf tool is generally forward and backwards compatible with different kernel versions. I recommend either building a new perf tool out of the kernel tree with "make -C tools/perf" [note this typically requires installing some extra packages, otherwise the resulting perf will not support ELF symbols or interactive browsing, see the make output] and replacing /usr/bin/perf with that. Or alternatively you can copy the newest perf out of /usr/lib/linux-tools/<newest kernel version>/perf over /usr/bin/perf.

[missing-minus-a](#minus-a)
## I run "perf stat -e events sleep 1" but get too low numbers? 
Add -a. Perf defaults to only measuring the specified process, so you only measured "sleep"

[tmp-symbols](#jit)
## I see "perf-....map" or [JIT] tid-... in perf report output
perf requires a special agent to resolve symbols in JITed code, such as in Java or JavaScript or similar VMs, code. For OpenJDK the perf source contains an suitable agent. In general the agent needs to be enabled in the JIT with suitable options, which then enables the JIT to write special symbol tables for perf to tmp.
