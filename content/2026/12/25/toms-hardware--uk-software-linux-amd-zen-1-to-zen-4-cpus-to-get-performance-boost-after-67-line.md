---
title: AMD Zen 1 to Zen 4 CPUs to get performance boost after 67 lines of Linux code
  deleted — certain memory operations up to 8% faster with no new code added
source_url: https://www.tomshardware.com/uk/software/linux/amd-zen-1-to-zen-4-cpus-to-get-performance-boost-after-67-lines-of-linux-code-deleted-certain-memory-operations-up-to-8-percent-faster-with-no-new-code-added
source_site: Tom's Hardware
source_slug: toms-hardware
description: Linux 7.5 is set to benefit from a patch that makes certain memory management
  operations up to 8% faster on AMD Zen CPUs.
image: https://cdn.mos.cms.futurecdn.net/NEtVwmnEYYbsRdAy4b6GBh-1999-80.jpg
published: '2026-12-25T00:00:00Z'
scraped_at: '2026-12-25T18:42:43Z'
categories:
- Technology & Software
- Hardware
people:
- Kiryl Shutsemau
- Mark Tyson
locations: []
organisations:
- AMD
- Google
- Meta
- Phoronix
- Shutsemau
- Tom's Hardware
---

![AMD Ryzen 5 5500F](https://cdn.mos.cms.futurecdn.net/NEtVwmnEYYbsRdAy4b6GBh-1920-80.jpg)

Linux 7.5 is set to benefit from a patch that makes certain memory management operations up to 8% faster. Meta engineer Kiryl Shutsemau’s patch dubbed x86/mm: Remove the zapped-entry checks works its memory magic on AMD processors based on Zen 1, 2, 3, and 4 architectures. Curiously nothing is added in the patch it simply removes 67 lines of code containing redundant checks that incur additional overhead when AMD's SafeRET mitigation is enabled.

Removing the code sped up some memory management operations because the code was wastefully performing checks when removing memory mappings. “The warning is a VM\_WARN\_ON\_ONCE(), so without CONFIG\_DEBUG\_VM the functions are empty, but the calls remain. With the SRSO "Safe RET" mitigation the return of every such call mispredicts” says Shutsemau. In other words, in non-debug configurations these checks would be empty, so the overhead was entirely unnecessary for user systems.

Shutsemau tested the patch in a KVM guest on a Zen 4 system with SafeRET enabled, and observed the following: 8% faster MADV\_DONTNEED on shared memory, 6% faster operations on anonymous memory, 5% faster munmap(), but no improvement was seen on transparent huge pages (THP). To be clear these will not be representative of CPU or RAM performance improvements, and real-world impacts remain to be seen, as Phoronix’s report notes.

AMD’s Inception vulnerability caused a stir, but its official mitigation patch for Linux even more so, with enthusiasts measuring up to a 54% performance penalty in the worst-case benchmarking scenario (MariaDB) with the fix applied. The new patch from Shutsemau doesn’t remove this security mitigation, it just eliminates branch mispredictions that quickly become expensive when processing large amounts of memory. Thus systems already running with mitigations off won't see these improvements. The patch has been merged into the Linux 7.5 development tree.



*Download the Tom's Hardware app for up-to-the-minute updates on* * iOS* * and* * Android**. Also add us as a* * Favorite on Google* * to see more of our content in Discover and to get our latest news, analysis, & reviews in your feeds.*

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

![Mark Tyson](https://cdn.mos.cms.futurecdn.net/56vqMYLDaKRHPhHZgbADFR-140-80.jpg)

Mark Tyson is a news editor at Tom's Hardware. He enjoys covering the full breadth of PC tech; from business and semiconductor design to products approaching the edge of reason.
