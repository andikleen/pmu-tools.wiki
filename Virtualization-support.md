# Virtualization support in pmu-tools

Using pmu-tools in guests.

* All tools require the PMU to be exposed. This depends on the VM configuration.
* toplev on KVM requires the host kernel to satisfy the same perf driver requirements as the guest kernel.
* PEBS monitoring will not work in the guest
* ucevent does not work in guests (but may on the host)