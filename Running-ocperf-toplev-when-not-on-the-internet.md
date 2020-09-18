# Running ocperf/toplev when not on the internet

ocperf, and in extension toplev and other tools relying on it, do not contain own CPU event lists but download them on demand from [01.org](http://download.01.org/perfmon/). This is normally fine, and gives you more uptodate lists, but can be a problem when the test system is not connected to the internet.

- Usually it's enough to download once.

- In many corporate environment it is enough to set up the internet proxy correctly:

        export https_proxy=https://proxyname...

- When the system cannot connect at all, you can download the event lists on another system.
On the target system run:

        printf "GenuineIntel-6-%X\n" $(awk '/model\s+:/ { print $3 ; exit } ' /proc/cpuinfo )

Then run event_download.py GenuineIntel-... with the resulting string on a system connected to the
internet and copy ~/.cache/pmu-events to the target system.

- Alternatively you can also download all available event lists with event_download.py -a and then again copy ~/.cache/pmu-events to the target system.

- When you run the tool as a different user you can copy ~/.cache/pmu-events to the home directory
of the new user. For example to run with sudo you would need to copy it to root's home directory (normally /root).

- Alternatively it is also possible to point the event maps manually to the right files.

        export EVENTMAP=/path/to/GenuineIntel...-core.json 
        export OFFCORE=... 
        export UNCORE=...

The last two settings are optional. Alternatively the names can be set to a CPU identifier (GenuineIntel-FAM-MODEL), this overrides the current CPU.

Another way is to explicitly set up the cache directory. The events are stored in a pmu-events directory relative to it.

        export XDG_CACHE_DIR=~/.cache

