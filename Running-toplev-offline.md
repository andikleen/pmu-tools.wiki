When you cannot run toplev on the target system, it is possible to it separately from perf:

On target system (only needed once):

    cat /proc/cpuinfo > cpuinfo
    find /sys > topology

Copy cpuinfo and topology to system running toplev.

On toplev system:

    export CPUINFO=cpuinfo
    export TOPOLOGY=topology

Run toplev --print with the intended options.

Copy the perf stat command line to the target system and add after perf stat "-o file.csv"

Measure workload on target system using this command line, generating file.csv

Copy file.csv back to toplev system.

Run toplev --import file.csv ... other options earlier specified.


