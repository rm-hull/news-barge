---
title: Open-source project splits one GeForce RTX 3090 between four virtual machines
  without Nvidia’s vGPU license — developer’s tests show near-passthrough CUDA speed,
  but a third less OpenGL performance
source_url: https://www.tomshardware.com/uk/pc-components/gpus/open-source-project-splits-one-geforce-rtx-3090-between-four-virtual-machines-without-nvidias-vgpu-license-developers-tests-show-near-passthrough-cuda-speed-but-a-third-less-opengl-performance
source_site: Tom's Hardware
source_slug: toms-hardware
description: Open-IOV-RS, a Rust fork of Open-IOV, lets four VMs share one GeForce
  RTX 3090 with stock Nvidia drivers and no vGPU license.
image: https://cdn.mos.cms.futurecdn.net/N4HUsvjeB6XV6VhCmxmd9M-2560-80.jpg
published: '2026-12-14T00:00:00Z'
scraped_at: '2026-12-14T13:58:17Z'
categories:
- Technology & Software
- Hardware
- Video Gaming
people:
- Arthur Rasmusson
- Hubbard
- Shane Downing
- Tom
locations:
- Rust
organisations:
- CUDA
- GPU
- GSP
- GeForce
- Get Tom's Hardware
- GitHub
- Google News
- Hubbard’s Rust
- Luke Hubbard
- Nvidia
- OpenGL
- RTX
- Rasmusson
- Shane Downing
- Tom’s Hardware
- Unigine Heaven
- VM
---

![Nvidia GeForce RTX 3090 Founders Edition graphics card at an angle on a black background](https://cdn.mos.cms.futurecdn.net/N4HUsvjeB6XV6VhCmxmd9M-1920-80.jpg)

Developer Luke Hubbard, using Open-IOV-RS, an open-source Linux kernel module he built largely in Rust, has gotten four virtual machines (VMs) to run simultaneously on just one Nvidia GeForce RTX 3090. The new module runs each VM with an unmodified Nvidia driver inside, and, in this case, gives each VM a fixed 4GB slice of the card’s 24GB VRAM with each running different GPU work. In his own tests against giving a VM the entire card, the usual option for GeForce cards since Nvidia’s vGPU software doesn’t support them, CUDA compute speed was comparable, but OpenGL saw a drop of about a third.

The trick comes from Arthur Rasmusson’s Open-IOV project, whose idea and proof of concept Hubbard built on. On RTX 20-series cards and newer, Nvidia’s driver won’t run most of the GPU housekeeping itself, but rather offloads it to a small processor on the card, the GPU System Processor (GSP). With Open-IOV, each VM gets its own emulated GSP on the host, the real PC that holds the card, so the driver inside the VM sends its usual messages and the module answers them, while the actual graphics and compute work is checked, mapped into that VM’s slice of video memory, and run as-is on the real card.

![Four virtual machines running on one GeForce RTX 3090 at once: a CUDA ray tracer, WebGL in Chrome, a Vulkan and OpenGL demo, and a CUDA fractal](https://cdn.mos.cms.futurecdn.net/hgwzeGdxQZ35sJmDow3Rcd-1200-80.png)

Rasmusson’s summary of this is brief: “Emulate the interface. Pass through the work. Never patch anyone.” The last part means nothing gets modified. This covers Nvidia’s driver, whether in the VM or on the host, the card’s firmware, and the hypervisor hosting the VM. It doesn’t use Nvidia’s vGPU software at all, in fact, which needs a paid license and a supported workstation or data-center card, and doesn’t come with any Nvidia code, although the host still loads the GSP firmware that comes with the regular driver.

Earlier routes, like the 2021 vgpu\_unlock hack, tricked the vGPU software into accepting GeForce cards by spoofing a supported card’s ID, while the recent nvdriver project replaces Nvidia’s Linux kernel driver. This is a different and potentially more accessible method, and the latest community workaround for a limit Nvidia sets on GeForce cards, after the half-speed AI throttle hack in October.

Many hacks have trade-offs, such as with reliability or performance. Hubbard tackled this directly, comparing VM slices against the whole card, with PCIe passthrough. Compute and memory came out even, with effectively no cost, but overhead increased on smaller operations: an OpenGL test that fires off tons of tiny draws ran around a third slower, and allocating, using and freeing a 64MB block of video memory took over four times as long. The OpenGL hit appears to be a small, fixed delay of about 18 microseconds per frame, which looks large only because the test runs at nearly 30,000 FPS; at typical game frame rates, it would be a tiny fraction of each frame. Check the table for full results, which come from a single VM running against the whole card.

|  |  |  |  |
| --- | --- | --- | --- |
| Open-IOV-RS vs. full-GPU passthrough on an RTX 3090 |  |  |  |
| Test (one VM) | Passthrough | Open-IOV-RS | Relative |
| Memory bandwidth | 837.7 GB/s | 842.2 GB/s | 100.5% |
| FP32 compute | 26.12 TFLOPS | 25.98 TFLOPS | 99.5% |
| FP16 Tensor compute | 137.72 TFLOPS | 139.04 TFLOPS | 101.0% |
| PCIe, host to GPU | 26.16 GB/s | 25.56 GB/s | 97.7% |
| PCIe, GPU to host | 26.29 GB/s | 26.36 GB/s | 100.2% |
| 64MB alloc, use and free | 0.85 ms | 3.94 ms | 4.6x longer |
| OpenGL tiny draws | 28,966 FPS | 19,050 FPS | 65.8% |

In a four-VM demo, though, each could run work at the same time with zero faults, and Hubbard tested from 4–16 VMs.

In both Rasmusson’s and Hubbard’s projects, the host always runs Linux, as it requires a Linux kernel module. When Rasmusson’s project first surfaced last week, the guest VMs could only run Linux, but Hubbard’s Rust version could run Windows Server 2022 inside VMs, using Nvidia’s standard Windows driver. Windows and Linux VMs can also live side by side in that project. However, Rasmusson released Open-IOV 1.0 on Dec. 11, and his VMs can now run Windows 10, also using the regular signed Windows driver.

Get Tom's Hardware's best news and in-depth reviews, straight to your inbox.

He showed this with the natural showcase game: Crysis Remastered, on medium settings, on an RTX 2080 Super Max-Q laptop GPU. He also ran Unigine Heaven, which ran at 60–77 FPS in Direct3D 11. He displayed both through Looking Glass, a tool that shows a VM’s screen on the host. He has also shown it working on an Nvidia DGX Spark mini PC, and has since ported Hubbard’s RTX 3090 and 5090 support into his own module, but has neither card in his lab to test it on.

Hubbard’s Rust version has widened at the same time, which, in our view, shows how quickly this type of development is moving. The project now lets in 231 Nvidia device IDs as experimental, covering most RTX 20- to RTX 50-series and GTX 16-series cards plus some workstation and data-center models, although only four GPUs, counting the DGX Spark, have been tested on real hardware. RTX 5050 and 5060 cards, older pre-Turing cards, and data-center compute GPUs such as the A100 and H100 are not supported.

He also underlines the experimental part, as the kernel code takes full control of the GPU, and it “can crash the host or lose data.” It also shouldn’t be trusted to keep guests you don’t trust apart, a security concern. Security checks so far, in fact, were AI-assisted, with no independent human audit. The Rust version advertises formal verification — mathematical proof that code does what its spec says — but that leaves out the hardware layer and the kernel module, most of the code. If you want to run it, you’ll need Linux host kernel 6.13 or newer, specific Nvidia driver versions in the VMs, and fixed video memory slices, on top of other inherent limitations.

As it stands, nobody has independently reproduced Hubbard’s benchmarks yet. Hubbard is now asking RTX 20-to-50-series owners to test their cards and report findings on GitHub, and Rasmusson wants RTX 3090 and 5090 owners to test his port.



Follow Tom’s Hardware on Google News, or add us as a preferred source, to get our latest news, analysis, & reviews in your feeds.

![Shane Downing](https://cdn.mos.cms.futurecdn.net/Zosi9VrDytS9FkgJiHvc69-140-80.png)

Shane Downing is a Contributing Writer for Tom’s Hardware, covering consumer storage, PC hardware, and AI.
