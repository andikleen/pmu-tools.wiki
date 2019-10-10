# Virtualization support in pmu-tools

Using pmu-tools in guests.

* All tools require the PMU to be exposed. This depends on the VM configuration.
* toplev on KVM requires the host kernel to satisfy the same perf driver requirements as the guest kernel.
* The guest should expose the same CPU family/model as the host has. If not and you know the model number of the host this can be overridden with EVENTMAP=... / FORCECPU=... 
* PEBS monitoring will not work in the guest
* Some nodes relying on OFFCORE_RESPONSE/OCR will not in the guest.
* Uncore monitoring will not work in the guest
* ucevent does not work in guests (but may on the host)