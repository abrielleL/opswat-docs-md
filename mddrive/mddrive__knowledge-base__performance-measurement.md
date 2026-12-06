<!-- source: https://www.opswat.com/docs/mddrive/knowledge-base/performance-measurement -->

# Performance Metrics

View as Markdown Ask ChatGPT about this page Ask Claude about this page Connect your AI tool Disclaimer

OPSWAT can't guarantee the same performance in your environment: it depends on the data size and the target device's hardware.

This page shows how hardware relates to throughput (files, GB or MB per minute).

## [Test Info](/docs/mddrive/knowledge-base/performance-measurement#test-info)

- Dell Latitude 7430

  - BIOS: 1.19.2 (type: UEFI)
  - Processor: 12th Gen Intel® Core™ i7-1270P (16 CPUs), ~2.2GHz
  - RAM: 32 GB
  - Hard Drive (BitLocker): SKHynix_HFS001TEJ9X115N
- Test Data:

  - Total files: **66,979** files
  - Total size: **8376.32** MB
- Drive version: 4.0.1 and 4.0.2, Tier: **ADVANCED**
- Settings: **DEFAULT**

Results below are from Drive 4.0.1 and 4.0.2.

- From v4.4.12, the Drive sends as many files at once to the engines as the machine has physical CPU cores (no upper limit).
- Machines with 10 physical cores or fewer scan at the same pace as before.

### [Test Results 1: USB 64GB](/docs/mddrive/knowledge-base/performance-measurement#test-results-1-usb-64gb)

Scan time and throughput per scan type on the 64 GB USB MetaDefender Drive

### [Test Results 2: NVMe 1TB, Rev2](/docs/mddrive/knowledge-base/performance-measurement#test-results-2-nvme-1tb-rev2)

Scan time and throughput per scan type on the 1 TB NVMe MetaDefender Drive (Rev2)
