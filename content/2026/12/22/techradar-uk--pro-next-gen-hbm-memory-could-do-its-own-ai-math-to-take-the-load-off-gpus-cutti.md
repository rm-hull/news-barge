---
title: AI memory makers want HBM to handle basic calculations by 2030
source_url: https://www.techradar.com/pro/next-gen-hbm-memory-could-do-its-own-ai-math-to-take-the-load-off-gpus-cutting-power-draw-and-heat-ahead-of-a-possible-2030-launch
source_site: TechRadar UK
source_slug: techradar-uk
description: Putting simple AI math directly inside high-bandwidth memory could slash
  GPU power draw — and even extend drone and electric car range
image: https://cdn.mos.cms.futurecdn.net/qEYc2gRYcGJqvrizgBWCnZ-1920-80.png
published: '2026-12-22T00:00:00Z'
scraped_at: '2026-12-22T06:37:27Z'
categories:
- Technology & Software
people: []
locations: []
organisations:
- GPU
- HBM
- SK Hynix
- Samsung
- TechRadar Pro
- Via Chosun
---

![HBM Memory](https://cdn.mos.cms.futurecdn.net/qEYc2gRYcGJqvrizgBWCnZ-1920-80.png)

* **SK Hynix wants memory chips to perform calculations currently handled by GPUs**
* **Future HBM could reduce GPU workloads through built-in computing capabilities**
* **SK Hynix is considering 2030 for its next-generation memory technology**

SK Hynix is exploring a new memory architecture that could allow future High Bandwidth Memory (HBM) products to perform certain AI calculations independently.

The proposed design would add computing capabilities to the base die, allowing memory to handle simpler operations while GPUs concentrate on demanding workloads.

The company is reportedly considering commercialization around 2030, although several technical and software challenges remain unresolved.

## SK Hynix wants memory chips to handle some AI calculations

The proposal centers on changing how memory and graphics processors divide computational responsibilities during AI inference.

Rather than sending every operation to a GPU, the system would allow HBM to execute selected mathematical instructions near where information resides.

One operation under consideration is multiply-accumulate (MAC), which combines multiplication and addition and appears frequently in AI inference workloads.

These repetitive calculations could potentially run within dedicated processing units incorporated into the memory package's bottom layer.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

SK Hynix currently uses stacked DRAM dies above a base die that manages communication between memory and the processor.

Under the proposed architecture, that foundation would gain additional logic capable of executing selected calculations without transferring everything to the GPU.

An industry source described the existing arrangement as a warehouse supplying a distant manufacturing facility.

“The problem is that transporting data between the warehouse and the factory consumes a significant amount of time and power,” the source said.

The proposed arrangement would allow memory to complete simpler operations locally before forwarding more demanding calculations to the graphics processor.

This division of responsibilities could reduce unnecessary communication between components while allowing GPUs to spend more time executing computationally intensive instructions.

Power consumption is one of the main reasons behind the proposed architectural change, particularly across large AI computing installations.

Moving information between memory and processors requires substantial energy, making unnecessary transfers an important efficiency problem.

## Power consumption, processing speed, and heat are major considerations

Reducing communication requirements could improve processing efficiency because the GPU would receive completed results instead of repeatedly retrieving information.

An Electronic Design Automation industry official explained that performing calculations within memory could eliminate several intermediate transfers.

“Previously, every time a calculation was performed, we had to go through the process of reading data from memory, processing it, and saving it again...if processing is done within memory, we only need to read the result." the official said.

The proposed arrangement could also benefit electric vehicles and drones, where lower electricity consumption could help preserve available battery capacity.

However, the actual benefits would depend on how much processing memory could handle and the additional energy required by its computing circuitry.

Temperature management represents another important consideration because accumulated heat can affect DRAM performance and operational stability.

SK Hynix believes relocating selected low-power calculations to the base die could reduce thermal concentration beneath the stacked memory components.

The company has separately introduced iHBM, an approach incorporating cooling structures into the memory package to address thermal challenges.

Combining improved cooling with additional computing capabilities could therefore become relevant as memory packages accommodate increasingly demanding AI workloads.

Nevertheless, software compatibility remains a significant obstacle because compilers must identify which calculations memory can execute independently.

System software must also coordinate these operations, while the absence of common standards could require customized implementations for individual customers.

Samsung previously explored processing-in-memory technology through its HBM-PIM initiative in 2021, although the approach never achieved widespread commercial adoption.

SK Hynix is therefore examining a technically promising direction whose commercial success will depend heavily on software support and practical implementation costs.

Via Chosun (originally in Korean)
